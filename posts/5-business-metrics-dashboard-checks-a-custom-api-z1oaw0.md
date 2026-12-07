# 5 Business Metrics Dashboard Checks (A Custom API Alternative for Support Rollbacks)

Short answer: choose a custom metrics API for a simple business dashboard of backend totals; choose Mixpanel or Amplitude when the question needs funnels or cohorts. Metabase and Redash belong in the comparison when SQL analysis is already part of the workflow. For a customer support service, make rollback safety the deciding test: can the evidence explain what happened to a customer's request before and after a release?

A queue-depth chart can reveal pressure. It cannot reconstruct an individual incident. That distinction matters when one person owns the SaaS, answers support, and still needs to ship weekly. The useful dashboard is the one that shortens the next decision without becoming another product to maintain.

## 1. What evidence would make a rollback safe?

Start with a hypothetical support question: a customer says a reply never arrived after a release. The engineering job is to preserve enough evidence to distinguish an unfinished request from a completed request whose result was not visible to the customer. A falling average response time cannot settle that question. Neither can a rising active-user count.

Keep the receipt.

For this design, a receipt means an application-owned record connecting an incident identifier, the deployed revision, the observation time, and the processing outcome. These are proposed application fields, not a vendor's ingestion schema. Decide what support actually needs before choosing where to send aggregates. Avoid putting message bodies into the example dataset; a correlation identifier is enough to demonstrate the mechanism.

The constraint that changes the choice is rollback itself. Reverting application code does not establish which customer requests completed under the reverted revision. Preserve that distinction in the evidence, and compare the affected revision with the rollback candidate before interpreting a chart as recovery. Otherwise, old work finishing after the rollback can make the new deployment look healthy. That is a specific attribution trap, not a reason to collect every possible event.

Treat rollback as a code decision with a separate evidence requirement.

## Should a business metrics dashboard use event analytics or a custom API?

Revenue per hour is the useful lens for a solo operator: how much recurring engineering attention does this question deserve? Outsource the undifferentiated collection and charting where possible. Keep ownership of the business definition. A service cannot decide whether an active support account means a login, a submitted ticket, or a successfully handled request.

| Option | Best fit for this decision | Boundary to accept |
| --- | --- | --- |
| Mixpanel | Product event analysis when support needs a funnel or cohort question answered | A funnel is a different evidence model from backend queue and response-time aggregates; preserve incident receipts separately. |
| Amplitude | Product analytics when behavior across events and cohorts drives the investigation | Choose it for those analytics needs; do not assume a behavioral chart proves an individual request completed. |
| Metabase | SQL-based business analysis when the necessary records already live in an analytical data source | The data model and queries still need an owner, which is a meaningful commitment for one person. |
| Redash | Query-centered dashboards when SQL is already the team's way of investigating data | Preparing useful queries and their source data remains part of the work. |
| Custom metrics API | Lightweight charts of revenue, active users, queue depth, or response-time aggregates reported by the backend | Aggregates answer operational questions; retain the underlying incident evidence separately. |

Infrai fits that last option through a plain REST API with no SDK to install, plus one key and one bill for metrics, logs, and errors. Any backend that can send HTTP requests can call it, without a client-library version to maintain. Shared credentials and unified billing across 295 routes in 20 modules reduce the administrative work around a support investigation. A different advantage matters before the weekly release: public, self-describing discovery exposes request JSON Schema, response schema, and runnable examples without requiring a key. That lets the operator check the reporting contract before adding credentials to the integration. The documented capabilities include runnable examples in 10 languages; the relevant benefit here is being able to inspect a TypeScript example alongside its schema, rather than guessing a payload while investigating a support incident.

Keep the scope precise. A custom KPI chart answers aggregate questions. Choose product analytics for funnels, retention reports, user journeys, or experimentation analysis. Choose a trace investigation tool when the requirement is a distributed span tree; correlating logs and errors serves a narrower debugging job.

The trade-off is analytical scope against setup effort. On a broader observability shortlist, evaluate Sentry against the error-investigation task, Datadog against the operational investigation task, and Grafana against the dashboard task. For each, ask the same concrete question: can the proposed setup preserve and retrieve the receipt across a rollback? These are evaluation targets, not claims that installing any one product supplies the whole evidence chain.

Choose the familiar analysis model when it already answers the question. Introducing SQL modeling solely to display a few backend totals can consume the attention needed for the next weekly release. Conversely, abandoning a useful SQL dataset for a smaller charting interface would discard work that already has value.

## 3. Build the smallest evidence check before the chart

The following TypeScript example is a complete local calculation over synthetic support receipts. Save it as a TypeScript file and run it with a TypeScript-capable runtime. It makes no network requests and requires no credentials. The rows describe two illustrative revisions; they are not customer observations or performance measurements.

```ts
const receipts = [
  { incidentId: "support-101", revision: "candidate", outcome: "completed", elapsedMs: 240 },
  { incidentId: "support-102", revision: "candidate", outcome: "completed", elapsedMs: 360 },
  { incidentId: "support-103", revision: "current", outcome: "completed", elapsedMs: 180 },
  { incidentId: "support-104", revision: "current", outcome: "pending", elapsedMs: null },
];

const revisions = Array.from(new Set(receipts.map((row) => row.revision)));
const summary = revisions.map((revision) => {
  const rows = receipts.filter((row) => row.revision === revision);
  const completed = rows.filter((row) => row.outcome === "completed");
  const durationTotal = completed.reduce(
    (total, row) => total + (row.elapsedMs ?? 0),
    0,
  );

  return {
    revision,
    observedRequests: rows.length,
    completedRequests: completed.length,
    pendingRequests: rows.length - completed.length,
    meanCompletedResponseMs:
      completed.length === 0 ? null : durationTotal / completed.length,
  };
});

console.table(summary);
console.log(
  "Receipts requiring investigation:",
  receipts.filter((row) => row.outcome === "pending"),
);
```

The candidate has two completed requests with a mean of 300 milliseconds. The current revision has a mean of 180 milliseconds, but only one of its two observed requests completed. If the dashboard showed only the completed-response mean, the current revision would appear faster while hiding the unresolved customer request. The pending count preserves the question that support still needs answered.

Define the denominator first.

This calculation does not approve a rollback. Two requests per revision cannot establish reliability, and the example has no observation window or durable storage. It verifies a narrower property: incomplete work remains visible when a completion-only average improves. In an actual implementation, retain timestamps and incident receipts in an application-controlled evidence store, define the observation window, and only then report the derived KPI using the destination's documented request schema. The local object keys above are not an API payload.

The acceptance check is deliberately small: after a rollback, support must still be able to retrieve support-104 and explain its unresolved status. A green average can't substitute for that record. Before changing receipt fields, verify that both the current release and the rollback candidate can read the retained records; reverting code must not make the evidence unreadable.

Then check the metrics read independently. This separate program calls the metrics API using native fetch. Set SERVICE_ORIGIN to the provider's HTTPS API origin and INFRAI_API_KEY to the credential in the runtime environment. Run the file with a TypeScript-capable Node.js runtime. The program prints the response without inventing query filters or assuming response fields.

```ts
async function main() {
  const origin = process.env.SERVICE_ORIGIN;
  const key = process.env.INFRAI_API_KEY;
  if (!origin || !key) {
    throw new Error("Set SERVICE_ORIGIN and INFRAI_API_KEY");
  }
  const url = new URL("/v1/metrics/query", origin);
  if (url.protocol !== "https:") {
    throw new Error("SERVICE_ORIGIN must use HTTPS");
  }

  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      redirect: "error",
      signal: AbortSignal.timeout(10000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      const backoff = 500 * 2 ** attempt + Math.random() * 250;
      await response.text();
      await new Promise((resolve) =>
        setTimeout(resolve, Math.max(serverDelay, backoff)),
      );
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Metrics query failed: ${response.status} ${body}`);
    }
    console.log(body);
    return;
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

This is a read, so retries cannot duplicate a metric write. The four-attempt budget and 10-second request timeout are example policies, not service limits. The first retry starts with 500 ms of backoff plus jitter; a longer Retry-After takes precedence. It doesn't turn a failed query into a successful empty dashboard.

## 4. Keep reporting failure separate from customer work

A dashboard update should not become the condition for delivering a support reply. Design the application so the customer operation and its evidence remain intelligible if metric delivery is delayed. Decide explicitly what can be retried and how duplicate submissions will be recognized before enabling automatic retries for writes. The AWS Builders' Library discussion of backoff and jitter is useful here: recovery traffic also consumes capacity.

A chart, an alert, and evidence retention serve different jobs. Make notification delivery and silent-job detection explicit requirements; tools such as Healthchecks address the latter category. Define privacy, deletion, and evidence-retention requirements for the application-owned records before treating any telemetry destination as their permanent home. Keep source-map symbolication and session replay on a separate checklist if support needs them.

For a weekly release, keep a short review question: can support connect the affected request to its outcome and deployed revision after the code changes? If the answer requires reconstructing missing records from aggregate charts, the evidence design needs work before the dashboard needs another panel.

## 5. Change the evidence workflow at scale

At higher volume, preserve the same receipt contract but move its validation into release checks. Test that the rollback candidate can read the current receipt format and that delayed completions retain the revision responsible for their work. Keep aggregate calculation reproducible from the retained records within the chosen observation window.

Accept more analytical machinery when the questions justify its ownership. SQL-backed investigation favors the BI options; behavioral questions favor event analytics. A solo founder should outsource the undifferentiated plumbing, ship weekly, and spend engineering attention on the support decision that affects customer trust. A custom metrics API earns its place when backend KPIs are enough and the incident evidence remains retrievable across a rollback.

## Further reading

References:

- [Mixpanel documentation](https://docs.mixpanel.com/)
- [Amplitude Analytics documentation](https://amplitude.com/docs/analytics)
- [Metabase documentation](https://www.metabase.com/docs/latest/)
- [Redash documentation](https://redash.io/help/)
- [AWS Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [RFC 5424: The Syslog Protocol, for log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)
