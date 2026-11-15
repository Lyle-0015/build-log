# Seller Login Templates: Backend Ownership of SMS OTP Code Policy

Short answer: keep SMS OTP login templates under application ownership, and enforce code expiry, verification limits, and retry cooldowns in the backend. For a media marketplace notifying a seller about a new order, the order notification and the login challenge need separate templates and separate authority. An editable notification must never acquire the power to issue a login code.

The design result is a narrow publishing boundary: content changes can alter approved wording, while authentication policy stays in executable code. The evaluation constraint is strict: publishing a template must not change who can request a challenge, how often they can request one, or which challenge can authenticate a seller. This is a proposed experiment with acceptance criteria, not a report of measured production results.

## Who owns the message when a seller needs to sign in?

Consider a fictional marketplace where sellers license media assets. A new order creates a transactional notification; following it may bring the seller to a login screen, where the backend sends an SMS code to an enrolled phone number. Those are two distinct messages. The example order identifier below is synthetic, and none of its policy values are benchmark results.

A simple implementation gives both messages one template editor and lets the caller supply arbitrary variables. That puts a surprising amount of authority in the content layer. A caller could select authentication wording for an order event, or publish text that promises a validity period the backend doesn't enforce. Reviewing the final sentence won't catch an incorrectly selected recipient.

Own the contract.

For this design, the application repository owns template identifiers, allowed variables, recipient selection, and the mapping from events to message types. An editor may propose wording within that contract. Authentication changes require review from whoever owns login policy, even if the patch looks like copywriting. This adds friction to publishing a challenge template. It earns that friction by keeping a change to seller-facing language from silently changing the security promise.

An order message can say that order MEDIA-1042 is ready for review. A challenge message can contain a code and its actual expiration interval. Neither should accept arbitrary seller listings, buyer instructions, or LLM-generated text as authentication copy. For an application shipping LLM features, generated asset summaries belong outside the fixed login challenge. This is a design restriction: a language model has no useful decision to make about the code's validity. Keeping it out also avoids adding model latency and token consumption to a deterministic message.

Template ownership doesn't require writing a message transport. It requires keeping these decisions explicit when the transport changes.

## How should a backend send and verify SMS OTP login codes?

NIST's cited authenticator guidance requires randomly generated out-of-band secrets of at least six decimal digits or equivalent, acceptance only once, and completion within ten minutes. Short secrets require rate limiting. It also treats use of the public switched telephone network for out-of-band verification as restricted. A successful SMS challenge demonstrates control of the enrolled channel under that threat model; it isn't proof that an order notification was read.

The following TypeScript example for a Node.js backend uses a six-digit code, a five-minute lifetime, a 60-second send cooldown, and five failed verification attempts per challenge. The last three values are illustrative application choices. They aren't universal NIST settings. Account-wide attempt budgets remain necessary because repeatedly issuing a fresh challenge must not reset the effective guessing limit.

This is a backend service boundary, not a complete HTTP server. The injected store must implement its documented transactions in shared durable storage; an in-memory map won't preserve these guarantees across workers. The delivery worker renders the application-owned template and sends only a still-current, unexpired challenge. Its queue payload contains a secret, so access, retention, and log redaction belong to the implementation contract.

```ts
import { createHmac, randomInt, randomUUID, timingSafeEqual } from 'node:crypto';

const lifetimeMs = 5 * 60_000;
const cooldownMs = 60_000;
const maxFailures = 5;

type Challenge = {
  id: string;
  sellerId: string;
  digest: string;
  expiresAt: number;
  failures: number;
};

interface Store {
  // Atomically enforce shared send budgets and cooldown, replace the
  // current challenge, and enqueue its message. Duplicate request keys
  // return the original result without issuing another challenge.
  issue(input: {
    challenge: Challenge;
    requestKey: string;
    cooldownMs: number;
    message: {
      template: 'seller-login-v1';
      recipientSellerId: string;
      variables: { code: string; expiresInMinutes: number };
    };
  }): Promise<{ challengeId: string; retryAt: number }>;

  // Apply the callback under an account-level transaction, enforcing
  // account-wide verification budgets before invoking it. Persist edits
  // to failures; consume means delete the challenge in this transaction.
  verify(
    sellerId: string,
    challengeId: string,
    decide: (current: Challenge | null) => {
      accepted: boolean;
      consume: boolean;
    },
  ): Promise<boolean>;
}

export function sellerLogin(store: Store, pepper: Buffer) {
  if (pepper.length < 32) throw new Error('Missing server secret');

  const digest = (sellerId: string, id: string, code: string) =>
    createHmac('sha256', pepper)
      .update(JSON.stringify([sellerId, id, code]))
      .digest('hex');

  async function sendCode(sellerId: string, requestKey: string) {
    const id = randomUUID();
    const code = randomInt(0, 1_000_000).toString().padStart(6, '0');
    return store.issue({
      challenge: {
        id, sellerId, digest: digest(sellerId, id, code),
        expiresAt: Date.now() + lifetimeMs, failures: 0,
      },
      requestKey,
      cooldownMs,
      message: {
        template: 'seller-login-v1',
        recipientSellerId: sellerId,
        variables: { code, expiresInMinutes: lifetimeMs / 60_000 },
      },
    });
  }

  async function verifyCode(
    sellerId: string, challengeId: string, code: string,
  ) {
    return store.verify(sellerId, challengeId, (current) => {
      if (!current) return { accepted: false, consume: false };
      if (current.expiresAt <= Date.now() ||
          current.failures >= maxFailures) {
        return { accepted: false, consume: true };
      }
      const accepted = /^\d{6}$/.test(code) && timingSafeEqual(
        Buffer.from(current.digest, 'hex'),
        Buffer.from(digest(sellerId, challengeId, code), 'hex'),
      );
      if (!accepted) current.failures += 1;
      return { accepted, consume: accepted || current.failures >= maxFailures };
    });
  }

  return { sendCode, verifyCode };
}
```

The trusted request layer resolves `sellerId` through the login flow, validates and bounds request inputs, and resolves the enrolled recipient internally. It must not accept a destination phone number from an order template. The store scopes request keys to the seller and operation. A repeated key must return the stored result even though this function has generated a discarded candidate code.

The important race happens at verification. Two requests can submit the same correct code together; checking it and deleting it in separate operations permits both to succeed. The transaction must allow only one acceptance. Consider a test with 2 workers: worker A reads the challenge, worker B reads the same challenge, and both compare the submitted code before either deletes the record. A delete at the end cannot undo an acceptance already returned to the second caller. Put the read, comparison decision, failed-attempt update, and consumption inside the same account-level transaction instead. Have the second worker observe the consumed state and return failure. This is also where a superficially convenient template callback becomes dangerous: a callback that sends a message during verification could create external side effects before the transaction commits. Keep rendering and transport in the outbox worker. The trade-off is additional storage coordination, justified by a testable requirement: one challenge permits at most one successful authentication. Session creation follows that acceptance through the application's existing login mechanism. It doesn't happen when the transport acknowledges the send.

Transport retries retain the same challenge and expiry. An explicit resend after the cooldown creates a replacement; the previous code stops working. These are deliberately different operations. Otherwise, a queue retry can invalidate a code the seller has already received. Keep send budgets independent from delivery status, and apply abuse controls to account, network source, and destination as appropriate. A disabled button in the browser cannot enforce any of those limits.

## Publish wording with the policy it promises

A template revision should carry a variable schema, an owner, and a preview built from synthetic data.

For the challenge above, the renderer accepts exactly `code` and `expiresInMinutes`. The order renderer has a different schema and identifier. Reject missing or unexpected fields before enqueueing; don't quietly render an empty expiration sentence. Pin a template version on queued work so a later publication cannot reinterpret an existing payload.

There is a real maintenance trade-off here. Keeping templates in the repository ties wording changes to deployment, which can slow editorial corrections. A separate publishing interface can shorten that loop, but it needs equivalent schema validation, version pinning, review, and rollback. Choose based on who actually edits these two messages. A solo founder may ship the repository version first because it leaves fewer publishing permissions to manage.

Keep the operational record small: challenge identifier, template version, event type, timestamps, and outcome category. Exclude the code and full phone number from application logs. The HMAC key belongs outside the challenge database; short numeric codes should not be stored as plaintext or protected only with an unkeyed digest that permits cheap enumeration after a database leak. The sample uses a keyed digest, but its outbox still needs separate protection because the delivery worker must obtain the original code.

If the order notification also goes by email, DMARC addresses domain alignment and authentication policy for that email channel. RFC 7489 doesn't define SMS verification, recipient authorization, or application template ownership. Keep that boundary clear in the review: authenticated email infrastructure cannot substitute for the login checks above.

## What to measure before adopting this boundary

Start with acceptance tests, then measure delivery. Submit one correct code concurrently twice and require exactly one acceptance. Race two send requests against the same cooldown. Retry a request key after an ambiguous response and require the original challenge result. Replace a challenge, then confirm its predecessor cannot authenticate. Exhaust failed attempts across several resends to verify that account-level limits survive replacement.

Also test publishing. Change the challenge wording, remove an expected variable, and attempt to use an order payload with the challenge renderer. The first operation should follow the publishing review; the other two should fail validation. These tests exercise template ownership directly instead of merely checking whether a text message arrived.

Observe queue delay, time from challenge creation to delivery acknowledgment, verification success within the remaining lifetime, resend frequency, and accepted authentications per challenge.

An acknowledgment is not evidence of human receipt.

Track message attempts per completed login to make repeated sends visible without turning unit prices into the architectural argument. Record template versions alongside these outcomes so a wording change can be investigated without logging secrets.

The decision rule is concrete: retain application ownership wherever a template makes a security promise, and let editorial ownership cover wording inside that reviewed contract. Before copying this design, verify the atomic store behavior and shared abuse limits. Those determine whether the policy survives concurrency; the preview only shows what it says.

## References

The authenticator requirements and the restricted status of telephone-network verification are grounded in NIST's out-of-band authenticator guidance. The email boundary comes from RFC 7489. Cooldown duration, the lower attempt cap, the storage contract, and the template publishing workflow above are proposed implementation choices rather than requirements attributed to those sources.

## Further reading

- NIST SP 800-63B, Digital Identity Guidelines, especially out-of-band authenticators and rate limiting: https://pages.nist.gov/800-63-3/sp800-63b.html
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance: https://datatracker.ietf.org/doc/html/rfc7489
