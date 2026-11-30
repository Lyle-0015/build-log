# TypeScript MX Reconciliation With Explicit Approval for Destructive DNS Zone Deletion

Point the edtech company's mail at the intended provider by reconciling individual MX records. Prevent accidental DNS zone deletion by keeping domain-wide operations out of routine cleanup. A leftover mail record is a reason to inspect one record, not permission to erase its zone.

TL;DR: To prevent accidental DNS zone deletion in an automated pipeline, default to record-level deletes. Require an explicit domain allowlist for destructive zone operations, compare the approved intent with the records observed before execution, and log that intent before making the call. Zone deletion removes everything under the domain, with no useful undo.

The useful abstraction is a stable application contract for DNS changes: the application submits the same reviewed intent while the provider adapter behind it can change. That keeps mail reconciliation independent of vendor-specific calls. It also gives a solo builder one place to enforce a destructive-operation guard instead of remembering to add it to each integration.

## How can an automated pipeline prevent accidental DNS zone deletion during mail cleanup?

Consider an illustrative company domain, academy.example. Its desired MX destination is mail.new-provider.example, while the reviewed published state still contains mail.old-provider.example. These are example names, not provider setup instructions. Obtain actual MX values from the selected mail provider. The reconciliation job has a narrow question to answer: does the published record set match the approved intent? A domain-wide delete answers a much larger question that the mail migration never asked.

Scope matters here.

Carry the desired MX state and reviewed record snapshot into a local plan, read the current published records immediately before execution, and reject the plan if those observations differ. Record cleanup should receive explicit record identifiers. A separate zone-retirement path requires an exact domain allowlist entry supplied for that execution. Both paths record intent before the provider call. Logging makes a successful destructive operation explainable; it doesn't restore deleted data.

This is a drift-detection decision. An obsolete MX entry can be a legitimate cleanup target. An unexplained difference between the reviewed records and the current records means the plan needs another review, even if the operation was approved earlier.

## A runnable preflight before destructive calls

Run this TypeScript program as guard.ts with a TypeScript runner such as tsx. Its records are fixtures, and its types belong to the application. They aren't vendor request fields. It reads the public discovery manifest and prints the record-deletion contract entry, then emits a locally checked intent. It performs no DNS mutation; a production adapter must supply actual observations and use the provider's documented schema. Set DNS_API_BASE_URL to your configured service's HTTPS API base ending in /v1 and supply the API key through the environment.

The example selects one reviewed MX record. It doesn't infer that a whole zone is disposable because the desired MX target changed. Publishing the new provider's required records needs its own reviewed step.

```ts
import { strict as assert } from "node:assert";

type MxRecord = { id: string; exchange: string; priority: number };
type Plan = {
  domain: string;
  scope: "records" | "zone";
  recordIds: string[];
  desired: { exchange: string; priority: number }[];
  reviewed: MxRecord[];
};

function snapshot(records: MxRecord[]): string {
  return JSON.stringify(
    records.map(({ id, exchange, priority }) => [id, exchange, priority])
      .sort((a, b) => JSON.stringify(a).localeCompare(JSON.stringify(b)))
  );
}

function preflight(plan: Plan, observed: MxRecord[], allowed: Set<string>) {
  if (snapshot(plan.reviewed) !== snapshot(observed)) {
    throw new Error("Published MX state changed; review a fresh plan.");
  }
  if (plan.scope === "zone" && !allowed.has(plan.domain)) {
    throw new Error("Zone deletion requires an explicit domain allowlist entry.");
  }
  if (plan.scope === "records") {
    if (plan.recordIds.length === 0) throw new Error("No records selected.");
    for (const id of plan.recordIds) {
      if (!observed.some(record => record.id === id)) {
        throw new Error(`Unrecognized record identifier: ${id}`);
      }
    }
  }
  return { event: "dns.delete.intent", ...plan, observed };
}

const reviewed: MxRecord[] = [
  { id: "mx-old", exchange: "mail.old-provider.example", priority: 10 }
];
const plan: Plan = {
  domain: "academy.example",
  scope: "records",
  recordIds: ["mx-old"],
  desired: [{ exchange: "mail.new-provider.example", priority: 10 }],
  reviewed
};
const observed = structuredClone(reviewed);
const allowed = new Set(
  (process.env.DNS_ZONE_DELETE_ALLOWLIST ?? "")
    .split(",").map(value => value.trim()).filter(Boolean)
);

assert.throws(() => preflight({ ...plan, scope: "zone" }, observed, new Set()));
assert.throws(() => preflight(plan, [], allowed));
const intent = preflight(plan, observed, allowed);

async function inspectContract(): Promise<void> {
  const baseURL = process.env.DNS_API_BASE_URL;
  const apiKey = process.env.INFRAI_API_KEY;
  if (!baseURL || !apiKey) throw new Error("Missing API base or API key.");
  const base = new URL(baseURL);
  if (base.protocol !== "https:" || base.pathname.replace(/\/$/, "") !== "/v1") {
    throw new Error("Use the configured HTTPS API base ending in /v1.");
  }
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(`${baseURL.replace(/\/$/, "")}/discovery`, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` }
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryAt = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds) ? seconds * 1000
        : Number.isFinite(retryAt) ? Math.max(0, retryAt - Date.now()) : 0;
      const delay = Math.max(1000 * 2 ** attempt, requested);
      await response.body?.cancel();
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${await response.text()}`);
    }
    const manifest = await response.json() as { capabilities?: unknown };
    if (!Array.isArray(manifest.capabilities)) {
      throw new Error("Discovery capabilities must be an array.");
    }
    const contract = manifest.capabilities.find((entry: unknown) =>
      typeof entry === "object" && entry !== null &&
      "path" in entry && entry.path === "/v1/dns/record/delete"
    );
    if (!contract) throw new Error("Record deletion contract not found.");
    process.stdout.write(JSON.stringify({ contract, intent }) + "\n");
    return;
  }
}

inspectContract().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

There are 2 refusal checks: unapproved zone deletion and a changed observation. Passing them demonstrates the local policy only. Discovery is read-only, so these retries cannot double-apply a write. The final JSON line pairs a discovered contract entry with the intent a production executor would persist before proceeding. Writing to stdout lets you inspect this example; production execution should wait for acknowledgement from a durable log destination. If acknowledgement fails, stop before deleting anything.

No delete is sent.

## What should the provider comparison decide?

Compare the boundary you'll own. Where will the application review operation scope, check drift, and record intent? A convenient API doesn't make those decisions for the company running the mail migration.

| Option | Integration boundary to evaluate | Fit and trade-off for this workflow |
| --- | --- | --- |
| Amazon Route 53 | Direct integration with the existing DNS host | Evaluate first if the zone already lives here. Keep approval and snapshot comparison in the application; provider integration alone doesn't express the mail migration's intent. |
| Cloudflare DNS | Direct integration with the existing DNS host | Evaluate first for an existing Cloudflare zone. Wrap the adapter in the same local guard and review record identity mapping before permitting cleanup. |
| Google Cloud DNS | Direct integration within an existing Google Cloud deployment | Evaluate when this matches current DNS ownership. Keep desired MX state independent of the adapter so migration logic stays reviewable. |
| A shared backend API | A capability contract in front of provider selection | Infrai offers one REST API with a consistent interface across backend capabilities; its public discovery exposes request and response schemas. This helps adapter implementation while the application retains allowlists and drift policy. |

The first three are real alternatives, not reasons to move a working zone. Their official documentation belongs in the implementation review because request shapes and deletion semantics are provider-specific. This comparison doesn't claim their APIs, approval controls, or retry behavior are interchangeable. Choose a direct integration when retaining the current DNS host keeps implementation smaller. Consider a shared contract when provider substitution is an actual requirement. In either case, adapter mapping deserves a review of its own: the application's record identifier must identify the same provider record that the reviewer approved, and changing adapters must not silently broaden a record cleanup into a domain retirement.

For a solo founder also shipping LLM features, the cost to watch here is maintenance: another adapter, another approval path, another place to overlook a destructive action. A shared local guard reduces that repetition. It cannot establish that a mail migration is correct, and it shouldn't hide the provider's actual behavior from the executor.

## The snapshot has a boundary

The example compares MX records only. That's appropriate for reviewing its narrow cleanup. It is insufficient evidence for approving zone retirement, because a zone operation removes everything under the domain. A real retirement review needs an inventory covering that larger scope and an explicit decision that the domain should be retired. Don't reuse the MX-only snapshot as a certificate that the zone is expendable.

A second boundary is time. Reading records before execution narrows the gap between review and action; it doesn't make a separate read and delete atomic. Another writer could change the zone after the read. The executor needs a provider-supported condition or coordination over competing writers if that race matters. This local preflight claims neither.

The allowlist has a similar limit. A permanent environment variable copied into every deployment is weak evidence of a human decision at execution time. Supply it through an approval step for the current run, keep it empty for ordinary reconciliation, and bind approval to the domain and reviewed plan in the execution record. The allowlist grants zone scope; the snapshot check answers whether reviewed state still matches observed state. Both questions matter.

Retries deserve a separate decision.

A timeout leaves the caller uncertain about whether a destructive request succeeded. Re-read state before choosing another action, and use documented idempotency support where available. Don't assume platform-wide conventions prove support for a particular DNS operation. Resolve that from the operation's contract.

## Close the mail migration deliberately

Before enabling cleanup, obtain the mail provider's required MX values and review them against the intended domain. Inspect published records, choose specific obsolete identifiers, and retain desired state alongside the reviewed snapshot. Keep the normal executor on record scope. If observations change, return to review rather than widening the deletion target.

Before separately approved zone retirement, require the exact domain in the current run's allowlist and inspect the broader inventory. Persist intent before the call, capture the outcome, and read published state afterward. That last observation is the evidence for whether the intended change was published. An accepted request alone isn't the reconciliation result.

Keep MX destination review distinct from DMARC policy review. RFC 7489 is background for the latter; it doesn't supply a mail provider's MX configuration or justify deleting a zone. Ship the small cleanup when its evidence is complete. Keep domain retirement explicit.

## Further reading

References for reviewing provider behavior and mail authentication:

- Amazon Route 53 Developer Guide: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html
- Cloudflare DNS documentation: https://developers.cloudflare.com/dns/
- Google Cloud DNS documentation: https://cloud.google.com/dns/docs
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance: https://datatracker.ietf.org/doc/html/rfc7489
