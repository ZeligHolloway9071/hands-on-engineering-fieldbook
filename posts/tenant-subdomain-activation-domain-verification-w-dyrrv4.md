# Tenant Subdomain Activation: Domain Verification Webhooks, Polling, and Mail Evidence

Use domain verification webhooks to trigger a fresh status check, and keep polling as a recovery path. For a developer tools SaaS that assigns every tenant a subdomain, completion should mean the evidence required for that tenant's next action is present. A callback alone should not release a mail-dependent onboarding step.

TL;DR: Treat events as prompts to reconcile. Read current verification state, record the configuration revision, and distinguish domain control from mail authentication and observed delivery. This makes the webhook-or-polling choice secondary to a more useful question: what exactly are you promising when onboarding says ready?

The working example below uses a fictional tenant, Cedar, at `cedar.devtools.example`. All names and states are illustrative. The design goal is automatic subdomain allocation with an honest readiness signal, so a solo founder can ship weekly without becoming the full-time operator of a notification pipeline.

## What evidence should make a tenant subdomain ready?

Start with the promise. If a tenant only needs its developer dashboard, mail delivery should not block that dashboard. If the next step is sending an invitation from the tenant's domain, a domain-control check alone is an incomplete acceptance criterion. Define those capabilities separately before wiring up the callback. Otherwise, one green badge ends up claiming more than the underlying check established.

Name the evidence.

For this design, keep three records: domain verification for the current configuration, authentication evidence from a controlled test message, and the delivery observation for that test. These are proposed application records, not three universal statuses exposed by every service. Store the tenant, configuration revision, observation time, and test identifier with them. A timestamp without a revision cannot tell the application whether the observation belongs to the configuration it is about to activate.

DMARC supplies a specific boundary here. RFC 7489 describes how authenticated identifiers align with the domain in the message's From field. A DMARC pass can result from an aligned SPF pass or an aligned DKIM pass; requiring both would be a separate application policy. The RFC also leaves receivers discretion over message handling. Therefore, authentication evidence cannot support a promise of inbox placement. See RFC 7489, Sections 3.1, 4.1, and 6.7, in References.

A controlled delivery test answers a narrower question: did this particular message reach the destination you observed? Record the observation at that scope. If all you observed was an upstream acceptance response, label it acceptance. Don't relabel it receipt. Even a confirmed receipt at one test mailbox is evidence about that test, not a guarantee for every future recipient.

That distinction changes the activation rule. Cedar can have an active dashboard while its invitation capability remains pending. The interface can explain the pending capability without making the whole tenant appear broken.

## Should domain verification use a webhook or polling for onboarding completion?

Automatic allocation is the easy promise to state. The harder constraint is deciding whose domain configuration the application can change. In this example, the platform controls the parent namespace and assigns `cedar.devtools.example` to Cedar. Allocate that name through one application workflow, record its owner, and give the resulting configuration a revision. This is a proposed operating model, not a claim that every DNS setup supports the same provisioning method.

A customer-owned domain would need a different ownership workflow.

Keep that distinction explicit instead of quietly treating a customer's DNS change as a platform-controlled deployment.

For the solo-founder version, choose a narrow reconciliation interface: read the current verification result for the tenant and revision. Use a webhook when the upstream integration offers an authenticated completion signal. Use polling when it offers a readable status but no suitable signal. When both exist, have both call the same reconciliation function. This is a design choice that buys one acceptance rule at the cost of maintaining a small scheduled worker.

The revenue-per-hour lens favors a bounded worker and a visible pending state over an elaborate event framework.

Outsource the undifferentiated transport where appropriate, while keeping tenant ownership and the activation decision in application code. The useful comparison is engineering attention: how much machinery must be maintained to explain why Cedar can or cannot send an invitation?

Set a polling deadline and a retry policy as application configuration. A deadline means the application stops automatic attempts and exposes a pending review state; it should not manufacture a successful verification result. No universal interval follows from the evidence here, so choose one against the actual integration's documented limits and onboarding expectations.

## The smallest working reconciliation rule

Keep the decision small enough to review in one sitting. This TypeScript example defines a pure acceptance rule and a reconciliation function. Its interfaces are local application contracts. They do not imply an endpoint, payload, or feature in an external product.

```ts
type Evidence = {
  revision: number;
  domainVerified: boolean;
  testId: string | null;
  alignedSpfPass: boolean;
  alignedDkimPass: boolean;
  testReceiptObserved: boolean;
};

type Decision = {
  domainReady: boolean;
  invitationReady: boolean;
};

function decide(expectedRevision: number, e: Evidence): Decision {
  const domainReady =
    e.revision === expectedRevision && e.domainVerified;
  const authenticated = e.alignedSpfPass || e.alignedDkimPass;
  return {
    domainReady,
    invitationReady:
      domainReady &&
      e.testId !== null &&
      authenticated &&
      e.testReceiptObserved,
  };
}

interface Store {
  revision(tenant: string): Promise<number>;
  saveIfCurrent(
    tenant: string,
    revision: number,
    decision: Decision,
  ): Promise<boolean>;
}

async function reconcile(
  tenant: string,
  store: Store,
  readEvidence: (tenant: string, revision: number) => Promise<Evidence>,
): Promise<boolean> {
  const revision = await store.revision(tenant);
  const evidence = await readEvidence(tenant, revision);
  return store.saveIfCurrent(tenant, revision, decide(revision, evidence));
}
```

The receipt requirement is the example application's invitation policy. It is not a DMARC requirement. Likewise, the adapter must bind the authentication results and receipt observation to the same test message and configuration revision; combining unrelated observations would create a misleading green result.

The storage boundary matters more than another callback handler. Implement `saveIfCurrent` as an atomic conditional write against the tenant's current revision, returning false if that revision changed. Reading the revision and later doing an unconditional update would leave a race: a check for an old configuration could activate the replacement. Consider a hypothetical sequence for Cedar. A worker starts reading evidence for revision 7. Before the read finishes, a configuration edit creates revision 8 and resets its invitation capability to pending. The old read returns a successful result for revision 7. Its evidence may be internally consistent, but it cannot establish readiness for revision 8. The conditional write must reject that result even though the worker originally read the expected revision correctly. Schedule reconciliation for the current revision after that rejection. This is why checking the revision only inside `decide` is insufficient: that function sees the worker's earlier snapshot, while the storage operation must compare against the revision that exists at commit time.

Both the authenticated webhook adapter and the scheduled worker call `reconcile`. The webhook payload identifies which authorized tenant to check; it does not supply the final decision. The evidence reader obtains the current authoritative verification result and the application's recorded test evidence. Authenticate callbacks according to the actual integration's documented scheme before using their identifiers.

Handle failure outside the pure rule. If reading evidence fails, preserve the previous observation with its time and schedule another attempt; don't convert a transport error into a new verification failure or success. Persist a successful state transition before enqueueing its side effects through a durable, idempotent mechanism. A repeated reconciliation should not send a second welcome invitation merely because the readiness decision is still true.

## What I would change at scale

Keep the same evidence contract. Add work distribution only when the volume of pending tenants makes the simple worker insufficient. Partition work by tenant, bound concurrent reads, and preserve the conditional revision check even if work is serialized in a queue. These are proposed controls for the design, not measured capacity claims.

Before that expansion, test four boundaries:

- A callback never arrives: polling still reconciles the tenant.
- Two triggers reconcile the same tenant: activation produces one invitation side effect.
- The configuration changes during a read: storage rejects the stale write.
- An authenticated test lacks a receipt observation: the invitation capability stays pending.

None should require guessing from a green domain badge.

For weekly releases, record the trigger source, revision, evidence age, decision, and failed conditional writes. Those fields let an operator distinguish an integration problem from an unmet acceptance rule. Add a deliberate configuration-change test to deployment checks. Revisit the delivery test policy when the mail workflow changes, because a historical receipt cannot establish the behavior of a new configuration.

There is a trade-off. Requiring an observed test receipt adds onboarding work and only proves a narrow delivery outcome. Reserve that gate for capabilities whose promise justifies it; keep basic tenant access independent. Choose webhooks for prompt reconciliation and polling for recovery, then judge completion by the evidence attached to the capability being released.

## References

RFC 7489, Sections 3.1 and 4.1, defines identifier alignment and the conditions for a DMARC pass. Section 6.7 explains receiver policy considerations. These establish the authentication boundary used here. The tenant records, reconciliation interfaces, retry behavior, and invitation gate are proposed application design choices.

- RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance (DMARC): https://datatracker.ietf.org/doc/html/rfc7489

## Further reading

- https://datatracker.ietf.org/doc/html/rfc7489
