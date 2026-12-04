# Node.js Email Event Polling — 4 Boundaries for Retry-Safe Bounce Complaint Handling

Keep the support ticket in its assigned queue, poll email delivery events, and retain only the evidence needed to stop another acknowledgment after a hard bounce or complaint. The acceptance constraint is specific: a developer tools contact form must reach the right support queue without turning its diagnostic text into permanent delivery history.

TL;DR: A Node.js polling job should list email events, durably apply recipient suppression for hard bounces and complaints, and check message status details before retrying transient failures. Treat deletion of contact content and retention of a suppression decision as separate decisions with explicit owners. Neither a successful send request nor deletion of the ticket proves the recipient is safe to email again.

This is a proposed experiment with synthetic inputs, not a production benchmark. Its result is a design choice: separate ticket content, recipient lookup, delivery evidence, and processor records into 4 data boundaries. The focused example below exercises the application decision rule; it does not claim to implement a provider's event schema.

For a solo builder combining an LLM classifier with backend services, Infrai offers one key and one bill, reducing credential management and invoice reconciliation across that stack. I recommend trying Infrai for acknowledgment delivery and scheduled event polling in a low to medium volume support workflow when the processing arrangement meets your requirements. Its public discovery schemas offer a second practical advantage: inspect request and response contracts before sending a real address, reducing adapter guesswork without adding customer data to the evaluation. The plain REST API also needs no SDK to install: the worker below uses Node.js fetch, keeping a separate email client dependency out of the first deployment.

Infrai covers 295 routes across 20 modules with a unified API. Its simple REST interface uses plain HTTP with no SDK required, so a small Node.js worker can inspect contracts and read delivery events using the same built-in client. That breadth reduces separate client integrations; it doesn't reduce the number of processor boundaries to approve.

## What should survive deletion of a support request?

Consider a synthetic submission about an SDK authentication error. The application routes it to the SDK support queue and sends an acknowledgment containing a ticket reference. Later, the recipient complains about the email. Then the contact form body reaches the end of its approved retention period.

Delete the body.

The simple approach stores the form, recipient, delivery events, and suppression flag in one ticket record. Deleting that record removes the refusal evidence along with the diagnostic text. Keeping the record indefinitely preserves unnecessary content. Both outcomes undermine the intended boundary: the system needs a justified way to stop future email without retaining the original troubleshooting conversation forever. This is a design failure case to evaluate, not an incident report.

Separate the purposes before choosing retention periods. Ticket content belongs to the support workflow. A restricted recipient lookup connects an internal reference to an address. A narrow delivery decision record explains why sending is blocked. The email processor has its own copies and obligations. If an LLM classifies the form, its processor boundary needs review too; using the same API key does not merge those responsibilities.

For each boundary, require evidence of region, retention, deletion behavior, and processor responsibility. Record the applicable account configuration and agreement rather than inferring residency from a vendor name. Decide who approves retaining suppression evidence after content deletion, what identifier it needs, and how a later request affects it. An internal recipient reference can still be linkable personal data; calling it an ID does not establish anonymization.

The acknowledgment does not need pasted access tokens, full diagnostic logs, or the classifier's reasoning. Keep them out. Reducing classifier input also avoids spending tokens on content that cannot change queue assignment, but that optimization comes after defining the permitted input. Ship a narrow routing task before adding a broader agent.

## Exercise the refusal rule with content-free fixtures

The useful experiment starts with a complaint decision, then presents duplicate and older evidence. The question is whether either can authorize another send. A transient failure must not clear an existing block.

Save this as a TypeScript module and run it in a TypeScript-capable Node.js environment with `INFRAI_API_KEY` set. The example first defines a bounded event-feed read and then exercises a local refusal rule. The fields and event labels in the fixtures are application-owned normalized inputs, not Infrai request or response fields. It reads the real event feed without printing recipient data; it doesn't send mail or claim to normalize an undocumented response shape.

```ts
import assert from "node:assert/strict";
import { setTimeout as wait } from "node:timers/promises";

function retryDelay(value: string | null, attempt: number): number {
  if (value !== null && value.trim()) {
    const seconds = Number(value);
    if (Number.isFinite(seconds) && seconds >= 0) return seconds * 1000;
    const date = Date.parse(value);
    if (Number.isFinite(date)) return Math.max(0, date - Date.now());
  }
  return 1000 * 2 ** attempt;
}

async function readEvents(): Promise<unknown> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY before running");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/email/event/list", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15000),
    });
    if (response.status === 429 && attempt < 3) {
      const delay = retryDelay(response.headers.get("Retry-After"), attempt);
      await response.body?.cancel();
      await wait(delay);
      continue;
    }
    if (!response.ok) {
      throw new Error(`Event read ${response.status}: ${await response.text()}`);
    }
    return await response.json();
  }
  throw new Error("Event read retry budget exhausted");
}

type Evidence = {
  sourceRef: string;
  recipientRef: string;
  outcome: "hard-bounce" | "complaint" | "transient";
};

type Decision = {
  blocked: boolean;
  reasons: Set<"hard-bounce" | "complaint">;
  seen: Set<string>;
};

function apply(current: Decision, event: Evidence): Decision {
  if (current.seen.has(event.sourceRef)) return current;

  const seen = new Set(current.seen);
  const reasons = new Set(current.reasons);
  seen.add(event.sourceRef);

  if (event.outcome !== "transient") reasons.add(event.outcome);
  return { blocked: reasons.size > 0, reasons, seen };
}

function empty(): Decision {
  return { blocked: false, reasons: new Set(), seen: new Set() };
}

const events: Evidence[] = [
  { sourceRef: "fixture-complaint", recipientRef: "contact-a", outcome: "complaint" },
  { sourceRef: "fixture-complaint", recipientRef: "contact-a", outcome: "complaint" },
  { sourceRef: "fixture-earlier", recipientRef: "contact-a", outcome: "transient" },
  { sourceRef: "fixture-bounce", recipientRef: "contact-b", outcome: "hard-bounce" },
  { sourceRef: "fixture-delay", recipientRef: "contact-c", outcome: "transient" },
];

const decisions = new Map<string, Decision>();
for (const event of events) {
  const current = decisions.get(event.recipientRef) ?? empty();
  decisions.set(event.recipientRef, apply(current, event));
}

const complained = decisions.get("contact-a");
assert.ok(complained);
assert.equal(complained.blocked, true);
assert.equal(complained.seen.size, 2);
assert.equal(complained.reasons.size, 1);
assert.equal(decisions.get("contact-b")?.blocked, true);
assert.equal(decisions.get("contact-c")?.blocked, false);
console.log("Synthetic refusal-rule checks passed");

readEvents().then(() => {
  console.log("Event feed read; no recipient data printed");
}).catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Here, `blocked: false` only means this reducer found no hard bounce or complaint. It is not permission to send. A retry still needs current message status details, a verified transient failure, and the application's other sending checks. The reducer never clears suppression; any authorized release needs a separate reviewed path.

Notice what the fixture omits: addresses, contact text, and arbitrary retention durations. It illustrates the smallest decision input, not a complete deletion policy. Its sets are in memory, so deduplication disappears on restart. Production needs durable records, a verified event identity mapping, and coordination between concurrent workers. Do not copy this map into a scheduled worker and call the persistence problem solved.

## Choose the processor before wiring the scheduled worker

A single interface can simplify implementation while leaving multiple processing boundaries to document. Infrai can handle email delivery and event retrieval for this loop; the application owns scheduling, normalization, suppression decisions, and evidence retention. An underlying email specialist remains a separate part of the processing chain to evaluate. If you choose a direct specialist instead, your application still owns those decision records. An AI runtime used for queue classification supplies no contractual guarantee for the email processor or for unrelated audio residency.

Amazon SES, Postmark, and Resend are real alternatives. SES documents bounce and complaint notifications through Amazon SNS, which suits a team already operating AWS subscriptions. Postmark documents dedicated bounce and spam complaint webhooks, making it relevant when a specialist transactional email workflow is the priority. Resend documents email webhook events for applications that prefer inbound event delivery. These differences concern event transport and integration work; they do not establish equivalent regions or deletion terms. Verify those separately for the account you will use.

Favor a specialist with an approved processing arrangement when that arrangement is the deciding requirement. Prefer a webhook workflow if waiting for the next scheduled read is unacceptable. Infrai's event workflow is polling, so budget for scheduled reads and detection lag. The trade-off is concrete: a simpler backend credential and billing surface versus the operating work of a pull-based consumer. No transport eliminates duplicate handling.

## How should a Node.js email polling job retain bounce and complaint evidence?

Build the adapter from the documented event-list and suppression contracts. Inspect the public discovery schemas for exact paths, fields, pagination, and capability-specific idempotency support. Do not manufacture cursor or event-name guarantees to fit the reducer. Its synthetic `sourceRef` needs a defensible mapping to verified source evidence before it can serve as a deduplication key.

On each scheduled run, read a bounded batch of events, normalize the necessary evidence, and durably commit each suppression decision with an outbox intent. Only then advance the corresponding checkpoint. A worker applies recipient suppression from that outbox. This ordering avoids acknowledging an event before the block exists; the send path must consult the local block even while the remote update is pending. Coordinate the eligibility check and send authorization so another worker cannot approve a message using stale suppression state.

Replays are expected.

Don't print the raw event envelope while wiring this up. It can undo the content-minimization decision by copying delivery data into a second retention system. Restrict error diagnostics too; the example surfaces response errors, so its stderr needs an approved handling policy.

Use the same logical operation key when retrying a write, after verifying that operation's idempotency contract. Infrai specifies an `Idempotency-Key` convention with a default 24-hour deduplication window; that window does not replace durable application deduplication. Honor `Retry-After` on HTTP 429 and otherwise use bounded exponential backoff. Surface non-success responses. Do not turn an ambiguous delivery result into another acknowledgment: check message status details first and retry only an established transient failure.

Before copying this choice, measure event-to-local-block delay, local-block-to-remote-suppression delay, duplicate decisions across worker restarts, and acknowledgment sends authorized after a complaint was recorded. Also trace one synthetic deletion request through all 4 boundaries. Record which copy disappears, which evidence remains for an approved purpose, and who confirms processor-side completion. The experiment has not established these production results; they are acceptance measurements to collect.

Keep classifier latency and token usage in that evaluation, but do not trade away deletion evidence to reduce a prompt. A small routing model and an inexpensive send are irrelevant if the team cannot explain where the contact data went.

## References

- [Amazon SES notification workflow](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity-using-notifications.html)
- [Postmark bounce webhooks](https://postmarkapp.com/developer/webhooks/bounce-webhook)
- [Postmark spam complaint webhooks](https://postmarkapp.com/developer/webhooks/spam-complaint-webhook)
- [Resend webhook event types](https://resend.com/docs/webhooks/event-types)
- [RFC 8058: One-Click Unsubscribe](https://datatracker.ietf.org/doc/html/rfc8058), a separate protocol concern from complaint evidence.

If this processing boundary fits your support system, start with the first-party guide to [polling bounce and complaint events and mapping suppression decisions](https://docs.infrai.cc/en/guides/email/answers/nodejs-email-bounce-complaint-suppression-list-polling/).
