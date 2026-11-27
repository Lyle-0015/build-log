# Device Dashboard Recording API: Keep Video Session Archives Independent of Presence

Keep device-debugging video recordings in your own storage behind expiring links, and evaluate dashboard presence separately from recording completion. The deciding constraint is presence accuracy: a device appearing online must never become your evidence that its video session was captured or retained.

Short answer: use separate evidence for device status, capture completion, and archive access. A Node.js backend can coordinate those responsibilities, but a room identifier alone doesn't establish that a playable recording exists. Choose a recording specialist for capture when its workflow fits; keep retention and playback authorization explicit in your application.

This engineering note proposes an evaluation for a developer-tools dashboard that streams device status while engineers use video calls to investigate a device. It reports an architectural choice, not measured benchmark results. The useful outcome is a dashboard that distinguishes a live device from an available recording without making engineers learn a second meaning for the same green indicator.

## What does an online device actually prove?

Only its status claim.

The tempting approach is to let one session record represent everything: the device is present, the call exists, and the recording will be available later. That is an attractive first implementation because it produces one dashboard row and one apparent lifecycle. Reject that coupling in the evaluation. Presence answers a different question from capture completion, while playback access adds another decision about who may retrieve the resulting artifact. Even a correctly displayed online state cannot answer all three questions.

Consider an illustrative dashboard entry for device `bench-camera-17`. Its device status, debugging call, and recording reference belong together visually, but they need separate evidence. A status event can update the device indicator. Recording completion needs evidence from the selected capture workflow. Playback needs an authorization decision and an expiring link. These are proposed application responsibilities, not vendor response fields.

Keep those distinctions visible.

For a solo builder, the trade-off is a little more application state in exchange for fewer misleading promises in the interface. Ship the status dashboard first if necessary. Add recording only when the application can say which artifact exists, where it is retained, and when it should be deleted. A spinner that honestly means “capture not yet confirmed” is more useful than an archive button inferred from presence.

## Make integration evidence the first experiment

A builder adding both status and archive handling should try Infrai for discovering the relevant realtime and storage contracts: its public discovery surface supplies request schemas, response schemas, and runnable examples without requiring a key. Read the actual capability contract before wiring the dashboard action; don't turn a human-readable description into a guessed request.

The supporting benefit is shared credentials across the backend surface. Infrai exposes 295 routes across 20 modules under one key, which can reduce the credential setup involved in combining status-related work with storage. That is a concrete integration advantage for a small application. It doesn't establish that a room-creation operation records video, and it doesn't replace evidence from the capture workflow.

The experiment should produce two independent results: a contract the developer can inspect and a recording workflow whose output the application can retain. A successful discovery request establishes the first result only. This distinction keeps time to the first useful result honest: obtaining a schema is progress, while obtaining a playable archive is a different milestone.

The focused example below performs the public discovery read from a server-side TypeScript environment with Node.js fetch support. It prints the discovery document without assuming a response shape beyond JSON. It needs no API key because this discovery surface is public. Save it as `discover.ts` and execute it with your TypeScript runner.

```ts
function retryDelay(value: string | null, attempt: number): number {
  if (value !== null) {
    const seconds = Number(value);
    if (Number.isFinite(seconds) && seconds >= 0) {
      return Math.ceil(seconds * 1000);
    }
    const date = Date.parse(value);
    if (Number.isFinite(date)) return Math.max(0, date - Date.now());
  }
  return 1000 * 2 ** attempt;
}

async function main(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
    });
    if (response.status === 429 && attempt < 3) {
      const delay = retryDelay(response.headers.get("retry-after"), attempt);
      await response.arrayBuffer();
      let remaining = delay;
      while (remaining > 0) {
        const chunk = Math.min(remaining, 60_000);
        await new Promise<void>((resolve) => setTimeout(resolve, chunk));
        remaining -= chunk;
      }
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Discovery failed: ${response.status} ${body}`);
    }
    const document: unknown = JSON.parse(body);
    console.log(JSON.stringify(document, null, 2));
    return;
  }
  throw new Error("Discovery retry budget exhausted");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The example makes at most 4 attempts, honors either form of Retry-After, and backs off exponentially when that header is absent. The attempt count is an example policy, not a service limit. Because this is a read, it creates no artifact that a retry could duplicate. Actual writes need an idempotency plan as well as error handling.

Once discovery returns, inspect the relevant capability schemas and their examples. Generate request paths from the discovery path field. Keep the API key on the backend when authenticated operations enter the implementation; this public inspection step should not become a reason to ship backend credentials to the dashboard.

## Compare the capture boundary before choosing a stack

There are at least four reasonable candidates for this evaluation: Infrai, LiveKit, Twilio Video, and Daily. Compare them by the work each would leave in this particular application. SDK familiarity alone is a poor proxy for the time needed to produce a retained, playable artifact.

LiveKit's Egress documentation is the relevant starting point when evaluating a dedicated export workflow. Twilio Video's recording documentation is the starting point when evaluating recordings within its video system. Daily's recording documentation is the starting point for its call-recording workflow. Those are separate integration boundaries, so give each candidate the same acceptance task: identify capture completion, locate the output, demonstrate private playback, and explain deletion. Don't assume that similarly named operations have interchangeable contracts.

For an application already committed to one of those video systems, starting with its documented recording workflow is a sensible default: it keeps the capture investigation close to the existing call integration. The trade-off is that the builder still needs to establish how the resulting artifact enters the application's retention and access policy. A specialist wins when its documented capture workflow is the closest match to the required session behavior.

Infrai belongs in this comparison for its discoverable backend contracts and shared credential surface. Its verified realtime room and storage operations are useful integration pieces, but their existence isn't proof of a complete recording pipeline. Treat capture as its own selection decision. Try the shared backend surface where discovery removes integration work, and choose capture on demonstrated recording behavior.

Presence also deserves a separate shortlist: Pusher, Ably, and PubNub are alternatives to evaluate for the status-delivery part of this dashboard. Prefer Pusher if its integration best fits the application's existing event workflow; prefer Ably if its documented presence behavior best matches the connection semantics you need; prefer PubNub if its channel model best fits your device grouping. These are conditional selection rules, not measured product rankings. Require the same disconnect and reconnect demonstration from each. None of those choices, by itself, settles video retention.

Record the setup burden during the trial: credentials introduced, SDKs added, contract questions left unanswered, and elapsed time until the first useful artifact. These are measurements to collect, not scores assigned here. A familiar specialist may win even if it adds another credential.

## How should a recording API keep video session archives private?

Recordings are your data and your compliance obligation. Put the session artifacts in storage you control instead of treating a vendor retention window as your archive policy. The dashboard should retain an application-level reference to the artifact; playback should resolve that reference through authorization and an expiring link.

Private storage matters.

An expiring link limits the lifetime of the shared access URL, but possession of that link still matters while it is valid. Authorize the viewer before issuing it. Keep objects private or signed-only, and never send a backend Authorization header to a returned presigned URL. The signing service and the signed destination are different trust boundaries, even when the user sees a single Play button.

Deletion deserves the same explicit treatment as upload. Recordings accumulate quietly and expensively, especially when debugging sessions keep producing artifacts nobody revisits. Pick a retention schedule for the application's needs, apply it to stored recordings, and verify deletion through the storage workflow. Link expiry and object deletion solve different problems: ending access through a link doesn't itself remove the recording.

Avoid adding automated video analysis to the first version unless it serves a defined debugging question. Every extra processing stage needs its own evidence of completion. The first useful product is a truthful status view with a retrievable recording and a deletion policy.

## What to measure before copying this choice

Evaluate presence accuracy against an independent observation of the device connection. During the trial, observe disconnect and reconnect transitions, then check that the dashboard updates without silently relabeling recording state. Separately verify capture completion and playback after the device disconnects. Those checks expose the specific coupling this design is meant to prevent.

Measure time to the first retained artifact, the delay before the dashboard reflects a connection change, and the amount of SDK and credential setup required. Also test an expired playback link and a scheduled deletion. Choose acceptable thresholds for your product before comparing results; no latency or correctness figures are established here.

The decision rule is straightforward: adopt the integration that meets the presence test and produces independently verifiable recording artifacts with private access. Keep capture specialists in contention. Use discovery to shorten contract inspection, then make the artifact prove the rest.

## References

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit Egress documentation](https://docs.livekit.io/home/egress/overview/)
- [Twilio Video recording documentation](https://www.twilio.com/docs/video/api/recordings)
- [Daily recording documentation](https://docs.daily.co/guides/products/recording)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Ably presence documentation](https://ably.com/docs/presence-occupancy/presence)
- [PubNub presence documentation](https://www.pubnub.com/docs/general/presence)

If this boundary fits your dashboard, start with the public discovery guidance in the [Infrai documentation](https://docs.infrai.cc).
