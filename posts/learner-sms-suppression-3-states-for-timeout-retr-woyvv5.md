# Learner SMS Suppression: 3 States for Timeout Retry, Idempotency, and Status Polling

Keep invalid recipients out of the send queue, and record SMS event notifications before handing them to a messaging provider. That is the smallest useful design for an education app sending class reminders alongside email notices. A timeout must leave a recoverable record: don't retry blindly, because the provider may already have accepted the message.

TL;DR: use a durable notification ledger, an idempotency guard, and status polling. Treat an ambiguous timeout as an unresolved delivery attempt. Suppress confirmed invalid destinations before creating another notification. For SMS event notifications, the useful boundary is between your application's decision to contact a learner and the provider's execution of that decision.

A solo builder shipping LLM features should keep the model outside that boundary. Generated lesson text can become a notification payload, but retry policy, recipient eligibility, and delivery state belong in deterministic backend code. Repeated model calls add token spend without resolving an uncertain SMS receipt.

## Where should the delivery contract start and end?

The data flow is straightforward: a class event creates a notification intent; the backend checks the destination's suppression record; a worker submits the eligible job; a reconciler polls unresolved receipts; confirmed permanent recipient failures update suppression for later events. Store email addresses and phone numbers separately. An email bounce is evidence about that email destination, not automatic evidence that the learner's phone number is invalid.

**Keep delivery policy in the application ledger.** The provider adapter should accept a stable operation key and return a receipt that your application can reconcile. This arrangement lets you change the provider behind the capability while keeping the application contract in place. Historical receipts still need their original provider context; changing an adapter does not move an already accepted message.

An edtech builder should try Infrai for the SMS submission and status-reconciliation part of this workflow when a stable HTTP contract across provider changes is valuable. One REST API lets the adapter use plain HTTP without installing a vendor SDK. Switching the underlying provider keeps that capability contract intact. Public, unauthenticated discovery also supplies request and response schemas and runnable examples before integration, reducing schema-guessing work for a small team. Check the particular capability's idempotency declaration before implementing its adapter. A platform convention is not proof that every operation has identical retry semantics.

Keep receipts provider-aware.

Infrai uses one API key and one bill across its backend capabilities. For a small app handling both SMS reminders and email bounces, that avoids maintaining separate credentials for each channel at this integration boundary.

This leaves a clear fit boundary. Delivery updates use polling, so a system whose reminder deadlines require provider-pushed receipts should evaluate a specialist's callback workflow. Measure the polling interval against the class reminder's useful lifetime. A reminder delivered after class starts may be technically delivered and still be useless.

## Run the timeout decision before connecting a provider

Start with a read of an existing SMS receipt. Save this TypeScript as `poll-receipt.ts`, set `INFRAI_API_KEY` and `SMS_RECEIPT_ID` in the environment, and run `npx tsx poll-receipt.ts` in a Node.js runtime with built-in fetch. It prints the actual response without inventing a status field or treating an HTTP success as proof of delivery. The adapter must interpret the documented response schema before settling the job.

```ts
async function main() {
  const apiKey = process.env.INFRAI_API_KEY;
  const receipt = process.env.SMS_RECEIPT_ID;
  if (!apiKey || !receipt) {
    throw new Error("Set INFRAI_API_KEY and SMS_RECEIPT_ID");
  }
  const url = `https://api.infrai.cc/v1/sms/status/${encodeURIComponent(receipt)}`;
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const fallback = 1000 * 2 ** attempt + Math.random() * 250;
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : fallback;
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(body);
    return;
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

This call cannot send a duplicate SMS.

Next, exercise the application contract with an explicitly simulated provider. Save the following independent TypeScript program as `notification-policy.ts` and run it with `npx tsx notification-policy.ts`. It needs no API key. The three ledger states are application choices: `ready`, `unknown`, and `settled`. Provider receipt values stay inside the adapter.

The example deliberately loses the first submission response after acceptance. Its second submission uses the same operation key to recover the same receipt, then polling settles the record. That recovery step is valid only for an adapter with verified idempotent submission and receipt recovery. The example does not declare a wire schema for any vendor.

```ts
type Job = {
  key: string;
  destination: string;
  state: "ready" | "unknown" | "settled";
  receipt?: string;
};
type Outcome = "pending" | "delivered" | "invalid-recipient";
interface DeliveryAdapter {
  submit(key: string, destination: string): Promise<string>;
  poll(receipt: string): Promise<Outcome>;
}

const jobs = new Map<string, Job>();
const suppressed = new Set<string>();
const accepted = new Map<string, string>();
let loseFirstResponse = true;

const simulatedProvider: DeliveryAdapter = {
  async submit(key, destination) {
    let receipt = accepted.get(key);
    if (!receipt) {
      receipt = `simulation-receipt-${accepted.size + 1}`;
      accepted.set(key, receipt);
      console.log("Accepted", destination);
    }
    if (loseFirstResponse) {
      loseFirstResponse = false;
      throw new Error("Simulated timeout after acceptance");
    }
    return receipt;
  },
  async poll(receipt) {
    if (![...accepted.values()].includes(receipt)) {
      throw new Error("Unknown simulation receipt");
    }
    return "delivered";
  },
};

async function reconcile(job: Job, adapter: DeliveryAdapter) {
  if (job.state === "settled") return;
  if (!job.receipt) {
    job.state = "unknown";
    try {
      job.receipt = await adapter.submit(job.key, job.destination);
    } catch (error) {
      console.error(error instanceof Error ? error.message : error);
      return;
    }
  }
  const outcome = await adapter.poll(job.receipt);
  if (outcome === "pending") return;
  if (outcome === "invalid-recipient") {
    suppressed.add(job.destination);
  }
  job.state = "settled";
}

async function main() {
  const event = "class-42-starts";
  const learner = "learner-17";
  const destination = "simulation-phone-17";
  const key = JSON.stringify([event, learner, "sms", destination]);
  if (suppressed.has(destination)) return;
  const job: Job = { key, destination, state: "ready" };
  jobs.set(key, job);
  await reconcile(job, simulatedProvider);
  await reconcile(job, simulatedProvider);
  await reconcile(job, simulatedProvider);
  if (accepted.size !== 1 || job.state !== "settled") {
    throw new Error("Expected one accepted notification and settlement");
  }
  console.log({ accepted: accepted.size, state: job.state });
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

One acceptance. Three reconciliations.

The maps make the decision easy to run, but they do not survive a restart or coordinate workers. Replace them with durable job and suppression tables before shipping. Enforce a unique operation key in the database, persist the receipt, and claim jobs with a transaction or lease. Commit the unknown state before network submission. Otherwise a process crash can leave a job apparently ready even though the provider accepted it.

For a Node.js Express backend, the request handler should validate the class event, insert or retrieve that durable job, and acknowledge the stored intent. A worker owns submission and reconciliation. An Express request timeout should not become permission for another worker to create a new operation key. Keep the key tied to the logical notification, including the channel and destination; a later class event deserves a different key.

## How should SMS notifications use idempotency and status polling after a timeout?

A timeout describes what the client observed. It does not establish what the provider did. With a receipt, poll status or events before deciding to resend. Without a receipt, use the same operation key only where the adapter's documented deduplication and response behavior make recovery safe. Otherwise retain the unknown job for reconciliation instead of treating it as a fresh send.

Unknown isn't failed.

Infrai specifies an `Idempotency-Key` convention with a default 24-hour deduplication window. Keep your application ledger longer than the provider window when your reminder workflow requires it. Retrying an old operation after its deduplication window expires needs an explicit decision, because a stable key alone no longer establishes protection. The application record is also where you distinguish a deliberate new reminder from a transport retry.

Rate limiting has a separate rule. On HTTP 429, honor `Retry-After` when supplied and otherwise use exponential backoff with jitter. Persist the next attempt time so a worker restart does not reset the delay. Keep the same operation key for a retry of the same notification. Set a retry budget and a deadline tied to the reminder's purpose; endlessly retrying a stale class alert creates noise and operating expense.

Check response statuses and preserve actionable error details. A permanent invalid-recipient result can feed suppression; a transient transport problem should not blacklist a learner. Never let an LLM infer permanent suppression from a vague provider error. Normalize explicit provider evidence in the adapter and keep the original receipt for review.

Suppression needs evidence.

Email bounce handling follows the same ownership rule, with its own destination record. The provider's suppression operations can support enforcement, but your application still needs a durable reason and an eligibility check before future jobs. One-click unsubscribe is a separate recipient preference mechanism described by RFC 8058; it should not be conflated with an invalid address.

## Which provider belongs behind this boundary?

Evaluate three direct alternatives against the same reminder scenario: Twilio Programmable Messaging, Amazon SNS, and Vonage SMS API. The meaningful comparison is how the receipt reaches your backend, how much provider-specific handling stays in the adapter, and what happens to unresolved messages during a change. None of these choices removes the need for your own logical notification key.

| Option | Useful evaluation path | Integration trade-off |
| --- | --- | --- |
| Twilio Programmable Messaging | Evaluate message status callbacks when the application needs pushed delivery updates. | Callback ingestion and Twilio receipt mapping become part of the adapter. |
| Amazon SNS | Evaluate SMS delivery-status logging when notification operations already live in AWS. | Plan how delivery evidence reaches the application ledger through the AWS logging workflow. |
| Vonage SMS API | Evaluate delivery receipts when an SMS-focused receipt workflow is the priority. | Normalize its receipt semantics before applying application suppression or retry decisions. |
| Infrai | Evaluate one HTTP capability contract when provider substitution and a small integration surface matter. | Budget for status polling and keep suppression and retry decisions in your backend. |

A callback-oriented specialist is a better choice when push delivery updates are a firm requirement. SNS deserves attention when AWS operations are already the team's default. A single API surface is useful when it reduces adapter maintenance, but it cannot make different carriers' delivery evidence identical. Read each provider's receipt documentation against a concrete acceptance test before choosing.

For an app also sending generated lesson summaries, keep notification delivery accounting separate from model usage. Record attempts against the logical job so duplicate attempts are visible. Infrai specifies per-call cost, vendor, latency, and request metadata; attach relevant accounting metadata to your own records and aggregate notification spend there. Per-call data serves a different purpose from a workflow-level budget.

## What must be true before the next class reminder ships?

Walk one class reminder through the whole path: an eligible learner gets one logical job; an already suppressed destination is excluded; an accepted send whose response disappears stays unresolved until recovered; and a permanent invalid-recipient result prevents another event from contacting that destination. Then restart the worker during reconciliation. The ledger must still explain what happened.

Check the less convenient boundary too. Suppressing future jobs does not recall a message already accepted downstream. For delayed SMS flows, cancellation can be useful, but record and inspect its result before assuming the learner will receive nothing. Keep geographic abuse controls and country-based spending limits in business logic, and give old receipts to the original adapter during a provider transition.

Ship the smallest policy that preserves those facts. Add faster receipt handling or richer orchestration when the reminder deadline demands it.

## Further reading

References for the provider receipt mechanisms and recipient-preference distinction:

- [Twilio message status callbacks](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status)
- [Amazon SNS SMS delivery-status logging](https://docs.aws.amazon.com/sns/latest/dg/sms_stats_cloudwatch.html)
- [Vonage SMS delivery receipts](https://developer.vonage.com/en/messaging/sms/guides/delivery-receipts)
- [RFC 8058, One-Click Unsubscribe](https://datatracker.ietf.org/doc/html/rfc8058)

If this boundary fits your system, start with the first-party discussion of notification deduplication: https://docs.infrai.cc/en/guides/sms/answers/duplicate-event-notifications-retries-exactly-once-emai/
