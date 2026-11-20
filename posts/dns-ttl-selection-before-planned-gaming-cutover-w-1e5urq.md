# DNS TTL Selection Before Planned Gaming Cutover (With Mail Evidence)

Lower the DNS TTL before a planned hostname change, leave enough time for the previous TTL to expire, and keep the former destination ready for rollback. Restore a longer TTL only after the new path has earned it. For a gaming service that sends sign-in links and player notifications, that decision needs mail authentication and delivery evidence alongside hostname checks.

TL;DR: A short TTL makes newly cached answers expire sooner. It cannot recall answers already cached under the old value, prove that player email reaches an inbox, or make rollback instantaneous. Choose the temporary value around an acceptable period of mixed traffic; choose the later, longer value around how long you can tolerate a stale destination during the next change.

This experiment note uses a hypothetical player-notification hostname migration. The evaluation constraint is specific: players must still receive usable sign-in messages while the old and new destinations coexist. There are no measured results here. The useful outcome is a decision procedure: pre-lower, observe both paths, and let deliverability evidence determine when to retire the old one.

## How does lowering DNS TTL support short changes and long stability?

A TTL is a cache lifetime. RFC 1035 defines it in seconds; it is not a scheduled global switchover. Consider an illustrative record whose TTL starts at 3,600 seconds. Publishing 300 seconds immediately before changing its address does not shorten the lifetime of an answer a resolver already cached with the 3,600-second value. That resolver may continue returning the previous answer for its remaining lifetime. A check through one resolver therefore cannot establish that everyone has moved.

Wait before switching.

For this example, publish the lower value and verify that the authoritative servers serve it consistently. Then allow at least the previous 3,600-second lifetime before switching the destination. Those numbers illustrate the sequence, not a universal recommendation. Select a temporary TTL that your DNS service supports and that fits the period of mixed traffic your application can tolerate.

There's a boundary even to that waiting rule. RFC 8767 describes serving stale DNS data beyond its ordinary expiration under specified conditions. Treat the old TTL as a planning input, rather than a guarantee that the old endpoint receives no more traffic after a deadline. Keep observing actual requests at both destinations.

The simple approach—lower the TTL at the instant of the move—leaves the previous cache population untouched. Pre-lowering gives subsequent refreshes a shorter lifetime before the destination changes. The trade-off is more frequent cache refreshes while the lower value applies. That is worth considering for a small operation, but DNS query expense should not decide whether players can recover access to their accounts.

## Separate hostname movement from mail acceptance

For the example, use `notify.players.example` as the hostname being moved. Treat its address change and any associated change to the mail-sending path as separate operations in the release plan. Moving an application hostname does not, by itself, require changing its domain's MX records or its mail authentication policy. Record exactly which DNS records and sender settings the deployment actually changes.

That distinction keeps the evidence useful. If the change only moves the service behind the hostname, verify that messages still contain a working destination. If the sending path also changes, collect authentication results for messages from each path. A successful DNS lookup cannot answer either question on its own.

RFC 7489 defines DMARC around alignment between the visible From domain and an authenticated identifier from SPF or DKIM. An SPF pass alone is insufficient evidence of a DMARC pass: the relevant identifiers must align, or an aligned DKIM result must satisfy the policy evaluation. Check the actual messages. Keep the old signing path available while it remains part of the rollback plan, and verify that the new path produces the expected aligned results before increasing exposure.

Authentication is one gate.

It is not an inbox-placement measurement. SMTP acceptance, message authentication, and arrival where a player can retrieve the message answer different questions. For a controlled test, inspect messages in accounts you operate, follow the sign-in link, and confirm that the intended application action completes. Log delivery outcomes without retaining sign-in tokens or message bodies in a general deployment log. This is especially useful if an LLM feature prepares notification text: changing generated copy in the same window would introduce another variable into the delivery test.

DMARC aggregate reports add a broader view of sources and authentication outcomes. RFC 7489 describes reporting intervals and receiver reporting behavior; these reports are not a synchronous release signal. Use them to corroborate the migration as they arrive. Do not keep a broken player flow open while waiting for a report to settle the question.

## A focused gate for the temporary TTL window

The following TypeScript example models release decisions for this hypothetical migration. The observations are illustrative inputs, not telemetry from a real deployment. The gate deliberately requires the old path to remain ready even when the new path passes: rollback capacity is part of the experiment's constraint.

```ts
type Evidence = {
  authoritativeLowerTtlConfirmedAtMs: number;
  previousTtlSeconds: number;
  nowMs: number;
  oldPathReady: boolean;
  newPathAlignedAuthenticationObserved: boolean;
  controlledMailboxReceiptObserved: boolean;
  playerSignInCompleted: boolean;
};

function cutoverGate(e: Evidence): "hold" | "eligible" {
  const previousCacheWindowElapsed =
    e.nowMs - e.authoritativeLowerTtlConfirmedAtMs >=
    e.previousTtlSeconds * 1_000;

  return previousCacheWindowElapsed &&
    e.oldPathReady &&
    e.newPathAlignedAuthenticationObserved &&
    e.controlledMailboxReceiptObserved &&
    e.playerSignInCompleted
    ? "eligible"
    : "hold";
}

const illustrativeEvidence: Evidence = {
  authoritativeLowerTtlConfirmedAtMs: 0,
  previousTtlSeconds: 3_600,
  nowMs: 3_600_000,
  oldPathReady: true,
  newPathAlignedAuthenticationObserved: true,
  controlledMailboxReceiptObserved: true,
  playerSignInCompleted: true,
};

const decision = cutoverGate(illustrativeEvidence);
```

“Eligible” authorizes the next planned exposure step. It does not establish universal DNS convergence or universal delivery. The timestamps here are relative to the start of the example; production observations need a shared time basis and a deployment identifier so that an earlier successful message cannot accidentally satisfy the current release gate.

Keep the implementation small. A solo builder can store the evidence in a deployment record without introducing a new orchestration service. The expensive mistake is retrying an entire sign-in flow to compensate for uncertain delivery and accidentally producing duplicate messages. Define how retries relate to a single sign-in request before the move, then inspect that behavior under the same controlled test.

There is another DNS trap: testing a hostname before it exists can populate negative caches. RFC 2308 specifies negative caching and its TTL rules. Publishing a new address afterward does not make a cached negative answer disappear immediately. Include negative caching in the plan when the migration introduces a fresh name, rather than treating every failed lookup as an application deployment failure.

## Measure the return path before raising the TTL

Rollback is another change to cached data. Returning the authoritative record to its old destination still leaves some clients using the new answer until their cached copy expires. Both destinations must handle that overlap, including links already delivered in player messages. Do not dismantle the new path merely because the rollback record has been published.

Before copying this procedure, measure the old and new destination traffic separately, lookup results from relevant resolver paths, aligned authentication outcomes, controlled mailbox receipt, and completion of the player action. Decide in advance which missing or failed observation holds the migration. An accepted message followed by an unusable sign-in link should hold it just as surely as failed authentication.

The temporary TTL should remain short while these checks and the rollback exercise need quick cache turnover. Once the evidence supports normal operation, raise it to a steady-state value that balances cache reuse against the next recovery window. The trade-off is fewer refreshes versus a longer stale-destination window after a later change. Choose the longer value only if that recovery delay is acceptable. There isn't a single correct number for every gaming service.

Keep the release narrow: hostname first, evidence next, retirement last. The outcome to optimize is a working player journey with a usable return path. DNS expiry is only one part of that outcome.

## Further reading

References:

- RFC 1035, Domain names: implementation and specification, including resource-record TTL semantics: https://datatracker.ietf.org/doc/html/rfc1035
- RFC 2308, Negative Caching of DNS Queries: https://datatracker.ietf.org/doc/html/rfc2308
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance, including identifier alignment and aggregate reporting: https://datatracker.ietf.org/doc/html/rfc7489
- RFC 8767, Serving Stale Data to Improve DNS Resiliency: https://datatracker.ietf.org/doc/html/rfc8767
