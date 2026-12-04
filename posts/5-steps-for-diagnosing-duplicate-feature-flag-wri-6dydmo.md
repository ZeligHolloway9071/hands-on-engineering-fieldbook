# 5 Steps for Diagnosing Duplicate Feature Flag Writes (After Marketplace Agent Retries)

A marketplace agent's feature flag retries can produce duplicate writes after a response disappears. The operational constraint is reconstructing whether a toggle applied twice, while also accounting for agent latency and cost. Use idempotency around explicit desired-state writes so backend integration errors don't become another mutation. A solo operator needs that answer without spending the next shipping window comparing dashboards.

Short answer: make feature flag writes express a desired value, preserve one operation ID across retries, and record each attempt separately from the logical change. Prefer a deterministic set or explicit rollout value over a toggle endpoint for backend automation. Read the current flag state before planning a change, but protect the write against concurrent updates too.

Count attempts separately.

The build below uses a marketplace agent kill switch as its concrete example. It is a proposed implementation, with synthetic inputs, rather than a report of a production incident or a measured benchmark. The decision axis is whether an operator can reconstruct what happened to the agent loop, including its latency and cost.

## 1. How do feature flag retries cause duplicate writes?

A toggle means “invert the current value.” Suppose a kill switch starts disabled. The first toggle enables it, its response is lost, and a second toggle disables it again. Both writes can succeed while the backend integration reports an error to its caller. A successful retry therefore does not prove that the desired final state survived.

Setting the kill switch to enabled twice has a different state outcome. It keeps the intended value. That is the reason to use explicit desired values for incident rollback, including rollout changes whose target must survive retransmission. It does not automatically make every surrounding side effect safe. A duplicated notification or a restarted agent run still needs its own protection.

This constraint changes the choice. An operator trying to ship weekly needs a small, explainable mutation boundary before adding more dashboards. Looking only at the latest flag value cannot reveal whether there were two writes, a concurrent operator action, or a delayed observation. Reading before writing helps establish intent; a read followed by an unguarded write still leaves a race. For a one-person SaaS, the revenue-per-hour question is practical: will this evidence shorten the next investigation enough to justify maintaining it? Start with the desired state, operation identity, and outcome. Those records connect the flag change to the marketplace agent that requested it.

## 2. Build the smallest deterministic mutation boundary

This TypeScript example models one backend-owned kill switch. Its field names belong to the example application; they are not a vendor request schema. It runs in a TypeScript execution environment without dependencies and simulates a lost response by submitting the same operation twice.

```ts
type Command = {
  operationId: string;
  expectedRevision: number;
  enabled: boolean;
};
type Receipt = { enabled: boolean; revision: number };

let state: Receipt = { enabled: false, revision: 0 };
const completed = new Map<
  string,
  { signature: string; receipt: Receipt }
>();

function setKillSwitch(command: Command): Receipt {
  const signature = JSON.stringify([
    command.expectedRevision,
    command.enabled,
  ]);
  const previous = completed.get(command.operationId);
  if (previous) {
    if (previous.signature !== signature) {
      throw new Error("Operation ID reused with different intent");
    }
    return { ...previous.receipt };
  }
  if (command.expectedRevision !== state.revision) {
    throw new Error("Stale revision: reread and reconcile intent");
  }
  state = { enabled: command.enabled, revision: state.revision + 1 };
  const receipt = { ...state };
  completed.set(command.operationId, { signature, receipt });
  return { ...receipt };
}

const command: Command = {
  operationId: "marketplace-agent-pause-001",
  expectedRevision: 0,
  enabled: true,
};
const first = setKillSwitch(command);
const retried = setKillSwitch(command);
if (first.revision !== 1 || retried.revision !== 1) {
  throw new Error("Retry applied another mutation");
}
console.log({ first, retried, current: state });
```

The important ordering is the receipt lookup before the revision check. A retry carries the original revision, so checking that revision first would reject an already completed operation. Reusing the operation ID with a different value is rejected instead of quietly acknowledging conflicting intent.

The limitation of this example is its in-memory state. It is not suitable for production persistence. Deploying the same idea requires durable operation receipts and an atomic transaction covering the receipt and the state change; otherwise, a restart or two concurrent workers can defeat the guarantee. If the flag lives in an external service, a local database transaction cannot include that remote write. Use the service's verified idempotency contract and reconcile uncertain outcomes. Do not describe a local receipt as proof that a remote mutation committed.

A retry must preserve its operation ID and payload. For rate limiting, respect Retry-After when present and use bounded exponential backoff. After an ambiguous timeout, reconcile the original intent rather than creating a fresh operation that bypasses deduplication. A deliberate later change needs a new identity.

## 3. Preserve evidence for the agent loop

The reconstruction record should distinguish a logical agent run, its individual model or tool attempts, and the flag mutation it requested. These are application-owned identifiers. Attach the intended flag value, observed revision, operation ID, attempt number, and outcome to the mutation record. Keep the initial observation as well as the final observation. The final state alone cannot explain the path between them.

Record latency at the boundary being discussed. End-to-end agent duration includes time between calls and retry delays; per-call latency describes a narrower interval. Likewise, associate returned call-cost metadata with the call attempt that produced it. A deduplicated flag write does not imply that earlier model calls were deduplicated, and an attempt with no returned cost should remain unknown rather than silently becoming zero. These are accounting rules for the proposed application, not measured cost results.

One run can contain 3 attempts and 1 logical mutation.

Infrai combines one key and one bill with a simple REST API (plain HTTP, no SDK required), public self-describing discovery, and runnable examples in 10 languages. Consolidating credentials and invoices reduces administrative work for a solo marketplace operator. The HTTP interface avoids maintaining a different client library for each backend capability. Its 295 routes across 20 modules share that interface; discovery provides request JSON Schema and response schemas with no key required, giving a weekly shipping workflow a concrete way to check an integration before wiring it into incident recovery. Per-call cost, vendor, and latency metadata can support the attempt records described here. Keep the application's durable mutation evidence explicit when evaluating this fit alongside specialist tools.

For the initial remote-state observation, this read-only integration example uses the verified flag-read route. Supply INFRAI_API_ORIGIN with the documented API origin, INFRAI_API_KEY with your key, and FLAG_KEY with the kill-switch key. Run it with a TypeScript runtime supporting fetch and top-level await. It prints the response without assuming an undocumented value or revision field. The returned observation is evidence to inspect, not an atomic precondition for a later remote write.

```ts
const origin = process.env.INFRAI_API_ORIGIN;
const apiKey = process.env.INFRAI_API_KEY;
const flagKey = process.env.FLAG_KEY;
if (!origin || !apiKey || !flagKey) {
  throw new Error("Set INFRAI_API_ORIGIN, INFRAI_API_KEY, and FLAG_KEY");
}
const url = new URL(`/v1/flags/get/${encodeURIComponent(flagKey)}`, origin);
for (let attempt = 0; attempt < 3; attempt++) {
  const response = await fetch(url, {
    method: "GET",
    headers: { Authorization: `Bearer ${apiKey}` },
  });
  if (response.status === 429 && attempt < 2) {
    const retryAfter = response.headers.get("Retry-After");
    const seconds = retryAfter === null ? NaN : Number(retryAfter);
    const retryAt = retryAfter === null ? NaN : Date.parse(retryAfter);
    const delay = Number.isFinite(seconds)
      ? Math.max(0, seconds * 1000)
      : Number.isFinite(retryAt)
        ? Math.max(0, retryAt - Date.now())
        : 500 * 2 ** attempt;
    await response.text();
    await new Promise((resolve) => setTimeout(resolve, delay));
    continue;
  }
  const body = await response.text();
  if (!response.ok) throw new Error(`Flag read ${response.status}: ${body}`);
  console.log(body);
  break;
}
export {};
```

Outsource the undifferentiated.

Keep the operation identity close to the business decision. A returned request ID can help connect records, but it does not replace the operation ID shared by several retries. Similarly, correlated log identifiers should not be treated as proof of a complete distributed trace. Require a separate acceptance check for alert delivery, trace-tree navigation, flag-change history, and evaluation statistics whenever those are necessary to the incident workflow. Treat privacy deletion, export, retention controls, and missed-job detection as explicit procurement requirements too; a shared API does not establish them.

## 4. Compare tools against the reconstruction requirement

A fair shortlist needs more than a shared feature-flags label. For this incident, ask every candidate to demonstrate the same sequence: submit an explicit value, lose the response, retry with the same identity, introduce a concurrent change, and retrieve enough evidence to explain the final state. This is an acceptance exercise, not a claim that every product implements identical semantics.

| Candidate | Reason to evaluate it | Boundary to verify before choosing |
| --- | --- | --- |
| LaunchDarkly | A dedicated flag-management candidate when flag operations justify a separate service | Verify the selected write operation's retry semantics and the change evidence available in the intended configuration. |
| Unleash | Another dedicated candidate for the flag-control part of the system | Check how the intended deployment handles concurrent changes and how its records connect to application operation IDs. |
| Flagsmith | A third dedicated candidate for an explicit-state flag workflow | Demonstrate lost-response recovery and confirm how the application can retrieve evidence for the incident timeline. |
| ClickHouse | An analytical-storage candidate for application-owned reconstruction records | Storage does not decide mutation intent; the backend still has to produce correct, correlated evidence. |
| Sentry | Evaluate when the incident review starts with an application error | Check whether the intended setup preserves the operation IDs needed to connect the error to flag intent. |
| Datadog | Evaluate when the review spans several operational signals | Require a demonstration that the selected configuration can join the relevant agent and mutation evidence. |
| Grafana | Evaluate when the review starts from existing operational data sources | Check the complete collection and storage path; a visualization alone cannot establish which write committed. |

These choices address different portions of the work. A specialist flag service is worth its integration effort when the flag-control requirements dominate. An analytical store becomes relevant when investigating accumulated application records is the heavier job. The trade-off is integration ownership: combining tools adds collection paths and identifiers to maintain. A consolidated backend is not suitable as the sole decision criterion when a required incident workflow has not been demonstrated. Select the specialist that passes that workflow's acceptance exercise.

The documentation links below are starting points for evaluation, not evidence that these products share a deduplication guarantee. In particular, an explicit-value write, an operation receipt, and a searchable history answer three different questions. Test all three against the workflow before outsourcing that boundary.

## 5. What to change at scale

Move receipts into durable transactional storage before adding a second worker. Keep the state transition and receipt atomic for application-owned flags. For remote flags, preserve the original intent through reconciliation and verify the provider's deduplication window; never assume a retry remains protected indefinitely. Record attempts before transmission so a missing response remains visible as an uncertain outcome.

Then separate the incident timeline from the hot mutation path. A marketplace agent can request a pause while earlier calls are still completing, so retain the relationship between each call attempt and the flag observation it used. Don't rewrite those earlier observations to match the final state. That would erase the evidence needed to explain both latency and cost.

The decision rule stays small: choose the service combination that can reconstruct the intended change, the attempted writes, and the observed outcome with the least ongoing operator work. Ship weekly. Add another integration when it answers a concrete incident question that the current records cannot answer.

## Sources

References for evaluating the candidates and analytical storage:

- LaunchDarkly documentation: https://launchdarkly.com/docs/
- Unleash documentation: https://docs.getunleash.io/
- Flagsmith documentation: https://docs.flagsmith.com/
- ClickHouse documentation: https://clickhouse.com/docs
- Sentry documentation: https://docs.sentry.io/
- Datadog documentation: https://docs.datadoghq.com/
- Grafana documentation: https://grafana.com/docs/
