# Property Agent Monitoring: App Logging, Error Tracking, and Metrics for Reconstruction

A property-management agent needs app logging to reconstruct its work, error tracking to investigate failed attempts, and metrics to spot changes across runs. Start with a shared run identifier and a small event contract. That gives a beginner SaaS a practical production-monitoring setup without making every maintenance request a research project.

TL;DR: logs explain the sequence, error tracking organizes failures, and metrics summarize latency, failures, and usage. To measure an AI agent loop, record each attempt separately and distinguish a completed run from a successful business action. A fast response is not proof that a maintenance request reached the right destination.

For a solo founder, the useful question is how much investigation time this buys back. Treat revenue per hour as a decision lens: instrument the boundary that can stop a tenant's request from progressing, then get back to shipping. Ship weekly. Outsource the undifferentiated work of storing and searching events when maintaining it would consume the time reserved for the product.

## What changed the choice for a property agent?

Consider a proposed workflow: a tenant reports a leaking tap, an agent reads the property rules, selects a maintenance category, and submits a work order. This is an illustrative design, not a report of a production incident. The constraint is incident reconstruction. If submission fails after a successful model call, a single request-duration number cannot tell the operator which work happened, which work failed, or which attempt contributed usage.

Keep the sequence.

The smallest useful record therefore belongs to an attempt within a run. Give the entire maintenance workflow a run ID, each step an explicit name, and each retry its own attempt number. Carry the run ID into background work too. Otherwise, an asynchronous submission can look unrelated to the tenant request that caused it, precisely when the operator needs that connection.

A second boundary matters just as much: agent completion and work-order acceptance are separate outcomes. Record acceptance only after the downstream system acknowledges it. If the acknowledgment is missing, mark the outcome as unknown and reconcile it before allowing another submission. An exception alone cannot prove that a side effect never happened. That distinction should drive the application's recovery policy.

## When should beginners use app logging, error tracking, and metrics?

Use app logging first when the question is about one run: which step executed, how long did it take, and what happened next? Prefer structured events over sentences assembled from arbitrary objects. Include run ID, step, attempt, release identifier, elapsed time, and outcome. Avoid putting tenant messages, addresses, credentials, or maintenance descriptions into routine diagnostic records. A reference to an access-controlled business record is a better starting point. Error tracking becomes useful when repeated exceptions need a shared investigation path. Configure it to retain the release and run ID with a sanitized exception. Group on a stable failure category or stack location; a unique run ID belongs in context, not the grouping key. Otherwise, the same failing submission can become a new issue on every attempt. For an expected rejection, such as a missing required field, record the business outcome explicitly rather than manufacturing an exception.

Don't turn every rejected maintenance request into an alert that interrupts the person building the product.

Metrics answer the fleet question: are runs getting slower, are more steps failing, or is usage per completed work order rising? Start with completed-run counts, failure counts, a duration distribution, and usage totals. Use bounded dimensions such as step and outcome. Keep run IDs and tenant IDs out of metric labels; the detailed lookup belongs in logs.

| Signal | Question during reconstruction | Boundary to preserve |
| --- | --- | --- |
| App logs | Which attempt submitted the work order? | A recorded event is evidence of what the application observed. |
| Error tracking | Which recurring failure affected this release? | A clean error list does not establish business success. |
| Metrics | Did latency or usage shift after deployment? | An aggregate cannot reconstruct one tenant's sequence. |

These are responsibilities in the proposed design. They do not require three separate purchases. Begin with the application emitting the evidence, then choose storage and investigation tools around the questions that remain expensive to answer.

## The smallest working implementation

The following TypeScript helper wraps one asynchronous attempt in a Node.js service. It emits a JSON event to standard output, records elapsed time with a monotonic clock, and rethrows the original failure. The callback supplies usage only after it actually knows it. There is deliberately no default of zero tokens: missing accounting data should remain distinguishable from an observed zero.

```ts
import { performance } from "node:perf_hooks";

type Usage = { inputTokens: number; outputTokens: number };
type Context = {
  runId: string;
  release: string;
  step: "classify" | "submit_work_order";
  attempt: number;
};

export async function observeAttempt<T>(
  context: Context,
  work: (reportUsage: (usage: Usage) => void) => Promise<T>,
): Promise<T> {
  const started = performance.now();
  let usage: Usage | undefined;
  let outcome: "ok" | "error" = "error";

  try {
    const result = await work((observed) => { usage = observed; });
    outcome = "ok";
    return result;
  } finally {
    const event = {
      event: "agent_attempt_finished",
      timestamp: new Date().toISOString(),
      ...context,
      outcome,
      durationMs: performance.now() - started,
      usageStatus: usage === undefined ? "unknown" : "reported",
      ...(usage === undefined ? {} : usage),
    };
    try {
      process.stdout.write(JSON.stringify(event) + "\n");
    } catch {
      // Diagnostic output must not replace the application outcome.
    }
  }
}
```

Here, `ok` means the callback resolved. Make the callback validate business acceptance before resolving if that is the step's success condition. The wrapper does not infer acceptance from the absence of an exception. Likewise, `reportUsage` represents one authoritative usage report for that attempt; it is not an accumulator for several model calls. Wrap those calls separately if the workflow needs them.

Keep the limits visible. This helper does not provide durable delivery, a queue, error grouping, metric export, or crash recovery. Its output write is best effort. An abrupt process exit can leave no completion event, so a run-start record and an external reconciliation path are needed before interpreting a missing finish as a failed business operation. Handle output-stream errors at the process boundary, and define what happens when the collector cannot keep up. Never let a diagnostics retry resubmit a work order. The appender reference describes event output, including output destinations and custom appenders. That is the useful distinction here: writing an event is a separate concern from deciding what the event means. The TypeScript helper is an application-level sketch of that boundary, not an implementation of that reference's appender API. Before adopting it, decide where an operator would look for an unfinished submission if the process disappeared between acceptance and event delivery. If the answer is only the completion log, the reconstruction path still depends on the very event that can be missing.

That gap deserves a test before it deserves a dashboard.

## Reconstruct one run before shipping the next release

Use a synthetic tenant request in a test environment. Arrange 2 classification attempts followed by 1 submission attempt, then verify that all 3 records share a run ID and preserve their separate attempt numbers. These are test inputs, not measured production results. Check the rejected-callback path too: the original error must still reach the caller, and a missing usage report must remain unknown.

Next, test the uncomfortable case.

Have the submission test double accept a work order and then withhold its acknowledgment. The application should preserve uncertainty and reconcile with the business record. It should not declare the order absent just because the request ended in an error. This test buys more than another chart if duplicate maintenance visits are the failure you need to explain.

For latency, keep total run duration separate from individual attempt durations. A loop that waits between retries spends time outside those attempts; parallel steps can overlap. Neither summing every duration nor averaging step averages gives a dependable reconstruction of the whole run. Preserve the run boundary and inspect the sequence.

For cost, retain observed usage and the identifier of the accounting rule applied to it. Keep estimates labeled as estimates and reconcile them with authoritative billing records when available. Unknown usage on a failed attempt is an accounting gap, not evidence that it was free. Compare usage with completed work orders as well as initiated runs, so retry churn does not disappear behind a successful final response. No live unit price is needed to make that decision.

At deployment, attach the release identifier to new events and exercise the synthetic workflow again. Add an alert only after defining the action it should trigger. For a one-person SaaS, an alert with no practical response consumes the same attention needed to ship the next feature.

## What I would change at scale

I would move collection and buffering out of the request path, introduce retention rules, and automate reconciliation of unfinished runs. I would also keep a compact attempt ledger when diagnostic sampling makes complete reconstruction impossible. These are proposed next steps, not claims about an existing deployment.

The trade-off is operational work. Longer retention and more detail increase investigation options, but they also add data-handling duties and storage management. Start with the evidence needed to reconstruct a maintenance request, prove that it survives a release, and expand only when a specific unanswered question justifies the work.

## References

The appender manual supports the separation between logging events and their output destinations. The runtime references document the clock and output APIs used in the example. The workflow, test counts, and operational rules above are proposed design choices.

## Further reading

- https://logback.qos.ch/manual/appenders.html
- https://nodejs.org/api/perf_hooks.html#performancenow
- https://nodejs.org/api/process.html#processstdout
