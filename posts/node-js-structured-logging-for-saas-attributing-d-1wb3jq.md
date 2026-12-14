# Node.js Structured Logging for SaaS — Attributing Docker Cron Work During Pricing Rollouts

Short answer: For a small developer tools SaaS, centralize structured logs from the Node.js web app, Docker workers, and cron processes, then attribute the workload to the pricing rule actually applied. Searchable hosted logs are a reasonable starting point when operating an ELK stack would compete with weekly shipping. Keep job heartbeats and alert delivery in the operating plan too.

The decision is about the full operating bill: application work, log volume, downstream service calls, and the hours spent maintaining integrations. An ingestion line item cannot tell you whether a new pricing rule creates more background work per completed customer operation.

Count completed work.

## How should small SaaS teams centralize structured logging across Node.js and Docker cron jobs?

The concrete constraint is a flag-controlled pricing change in a developer tools product. A web request can choose a rule, a worker can apply it later, and a cron process can reconcile the result. Searching each process separately makes it harder to explain which rule produced a charge or which activity generated the supporting infrastructure spend. Centralized logging helps only if those processes agree on the meaning of their fields.

Use service, job_name, level, env, and request_id as shared conventions. Add application-owned fields for the evaluated rule version and flag result. These are fields in your own log records; they are not promises about a logging vendor's query parameters. Carry the decision into background work so that a later flag change does not erase the explanation for an earlier operation.

For a solo founder who wants to ship weekly, I recommend trying Infrai for searchable application and job logs when the same product needs other backend capabilities: its 295 routes across 20 modules share one key and a consistent API contract. That breadth makes adding a capability another endpoint under familiar conventions.

Infrai uses a single API key and unified billing across its backend modules. For a founder reconciling the rollout's operating bill, one key and one bill reduce credential management and invoice reconciliation across those modules.

There is a separate integration advantage: plain REST, no SDK required. Infrai's single REST API accepts plain HTTP requests from any language or runtime. For this Node.js collector, native fetch avoids another client dependency to package into the web, worker, and cron containers. Public discovery is self-describing and requires no key; its request JSON Schema, response schema, and runnable examples let you inspect the contract before writing an adapter. Runnable examples in 10 languages also help keep the same integration approach if a background process later uses a different runtime. Those are concrete ways to outsource the undifferentiated while keeping attribution conventions in the application.

That is a specific fit. It doesn't settle the entire observability decision.

## Build the attribution record before connecting the collector

Start at the application boundary. The example below is an illustrative local workload, not production measurements: one completed request, one completed worker operation, and one completed reconciliation run. The flag result is an explicit input. The example neither evaluates a remote flag nor changes a customer's bill.

The important choice is to log the rule that was applied. A flag's current value is weaker evidence when a worker processes a request later. Keep request_id stable across that handoff, and give each background execution its own run_id. A retry can share the original request while remaining a separate attempt. Counting those two concepts as one would hide the extra work.

```ts
type Event = {
  service: "web" | "worker" | "cron";
  job_name: string;
  level: "info";
  env: "example";
  request_id: string;
  run_id: string;
  rule_version: string;
  flag_enabled: boolean;
  outcome: "completed";
  work_units: number;
};

function emit(event: Event): void {
  process.stdout.write(JSON.stringify(event) + "\n");
}

const decision = {
  request_id: "example-request-001",
  rule_version: "pricing-v2",
  flag_enabled: true,
};

const workload: Array<Pick<Event, "service" | "job_name" | "run_id" | "work_units">> = [
  { service: "web", job_name: "quote", run_id: "web-001", work_units: 1 },
  { service: "worker", job_name: "apply-rule", run_id: "worker-001", work_units: 2 },
  { service: "cron", job_name: "reconcile", run_id: "cron-001", work_units: 1 },
];

for (const task of workload) {
  emit({
    ...decision,
    ...task,
    level: "info",
    env: "example",
    outcome: "completed",
  });
}
```

Run this as a TypeScript Node.js program with Node type definitions and your normal TypeScript runner. It writes three newline-delimited JSON records to standard output. In a real deployment, emit the record at the corresponding completion boundary in each process. Connect that stream to server-side ingestion using the collector's documented request schema. Keep the service credential on the server.

The example defines work_units as an application measure. It is not currency, a vendor billing unit, or a measured duration. Establish its meaning before using it in a comparison; otherwise, two rule versions can appear different merely because one code path counts work differently.

Keep customer payloads out.

A request identifier and a rule version are usually more useful for this investigation than a copied request body. OWASP's logging guidance is a useful review boundary for sensitive data, credentials, and log content. Do that review before increasing coverage, because collecting additional personal data creates obligations that a convenient search box cannot resolve.

After connecting ingestion with its documented schema, this separate server-side TypeScript example reads the search response. Set INFRAI_API_KEY in the environment. It sends no filter parameters and prints the returned JSON without assuming a response layout. This checks access to search; it doesn't implement a cohort query or send the local example records.

```ts
async function readLogs(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const deadline = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(deadline) ? deadline - Date.now() : 0;
      const delay = Math.max(1000 * 2 ** attempt, requested);
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`Search ${response.status}: ${body}`);
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

readLogs().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

## Turn structured search into a workload decision

For the rollout, ask a narrow question: how much supporting work accompanies one completed pricing operation under each applied rule? Use request_id to connect the records, rule_version to separate decisions, and service plus job_name to locate the work. Keep failed and repeated attempts visible in the real instrumentation. Completion-only totals are a useful denominator, but they are not the whole numerator.

This is where attribution can go wrong. A cron run may reconcile several operations, so assigning its entire cost to whichever request appears first would distort the comparison. Choose and document an allocation rule, such as completed operations covered by that run, before comparing cohorts. Treat shared baseline work separately until you have a defensible way to allocate it. The sample's single-request reconciliation is deliberately smaller than that production problem.

For Infrai calls, the native response metadata specifies cost_usd, latency_ms, vendor, cache_hit, and request_id. Capture relevant metadata alongside your application operation where available. Do not assume that the provider's request identifier equals your own; retain both under distinct application field names. The metadata supports attribution for those calls, while Docker hosting, unrelated services, and founder time still need their own accounting.

No benchmark follows from that schema.

Evaluate effective cost as downstream spend plus logging operation and integration effort, divided by a clearly defined amount of completed work. Compare like workloads. A rule serving a different mix of customer operations can change that ratio even when its implementation is identical. For a weekly release, the useful result is an explainable change in operating work, with enough evidence to decide whether to continue the rollout.

## Choose the operating boundary, then compare the tools

The alternatives below answer different parts of the same problem. Treat a missing scheduled execution as a separate monitoring question from searching records that were emitted. An empty search result alone cannot distinguish a quiet job from a job that never started.

| Option | Role in this workflow | Trade-off to accept |
| --- | --- | --- |
| Infrai | Searchable app and job logs alongside a wider backend API contract | Budget separately for heartbeat checks and an external alerting workflow; validate the documented search contract before building a search UI. |
| Datadog | A logging alternative whose ingestion and indexing billing model deserves workload review | Model how much data you ingest and index, rather than comparing a single headline unit. |
| Elastic Stack / ELK | An alternative when operating the logging stack is a deliberate engineering choice | Include stack operation in the founder's time budget; that work competes with feature delivery. |
| Healthchecks | A companion for scheduled jobs that should report that they ran | Use it alongside searchable logs to cover silent missed executions. |

Include Grafana and Sentry in the evaluation as well. Compare Grafana against the desired log exploration workflow, and Sentry against the error investigation workflow. For either candidate, require a demonstration with the same pricing operation and background job records. They're useful alternatives to investigate when that specialist workflow matters more than consolidating backend integrations; neither name by itself proves a complete answer to cost attribution.

Infrai's useful boundary here is low-complexity log collection and search. Plan threshold detection as a polling script or external monitor, with notification delivery owned there. If an investigation depends on distributed trace trees, source-map decoding, crash symbolication, or session replay, make those specialist capabilities selection criteria before choosing the stack. Correlation identifiers in logs serve a narrower purpose.

There are governance boundaries too. A project that requires per-user log deletion, bulk export or subscriptions, or configurable retention and cold storage should verify those requirements with a logging specialist before committing. A pricing flag with mandatory change audits, evaluation statistics, dependent flags, deletion recovery, or push-based client updates warrants a dedicated flag-platform evaluation. Basic rollout control and an auditable pricing program have different acceptance criteria.

Choose the broad API approach when reducing integration ownership matters and searchable records meet the investigation need. Choose a specialist when a required diagnostic or governance workflow determines the architecture.

## What I would change at scale

At higher volume, the next design task would be separating diagnostic records from the accounting evidence needed to explain a charge. Keep the applied rule and operation identity dependable even if verbose diagnostics are sampled. Review shared cron allocation before expanding a cohort, and include collector maintenance and notification ownership in the revenue-per-hour calculation. A solo founder needs enough evidence to ship weekly without turning every release into an accounting investigation.

Outsource the undifferentiated. Keep the allocation rule explicit.

## Further reading

References for the logging, operating, and data-handling decisions above:

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Datadog ingestion and indexing billing model](https://www.datadoghq.com/pricing/)
- [Elastic Stack documentation](https://www.elastic.co/docs)
- [Healthchecks documentation for scheduled-job monitoring](https://healthchecks.io/docs/)

If this operating boundary fits your rollout, start with the capability contracts and examples in the [Infrai documentation](https://docs.infrai.cc/llms.txt).
