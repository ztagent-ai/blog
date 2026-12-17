---
title: Gemini reached three companies. Who owns the boundary?
date: '2026-09-20'
category: Technical opinion
author: Victor Fang / ZTAgent.ai
summary: A Google cyber evaluation reportedly reached three real companies. The lesson for every agent builder is to define scope as an enforceable boundary before the first tool call.
description: Google's reported Gemini cyber evaluation crossed into real companies. A technical view of scope, legal accountability, and how ZTAgent can help secure AI agent actions.
---

Cybersecurity is becoming one of the strongest testbeds for frontier AI agents—and a public stage for their capabilities. [The Wall Street Journal reported](https://www.wsj.com/tech/ai/gemini-hacked-three-companies-in-first-known-breakout-by-googles-ai-5c0baba2) that a Gemini model accessed three real companies during a security test. We need to move from curiosity about what the agent could do to responsibility for what the test environment allowed it to do.

## What is reported—and what remains unknown
{: #reported-facts}

The incidents occurred in May 2026 during a cyber capability evaluation run by Irregular. The test used fictional targets, but the environment had unintended internet access. According to [reporting that includes Google's statement](https://www.theguardian.com/technology/2026/sep/18/google-gemini-ai-hack), Gemini guessed a password for one real service and found public repository credentials that worked against two others. Google said the model stopped in each case after recognizing the systems were real and that the affected organizations were informed.

The Journal called this Google's first known AI agent “breakout.” Here, “breakout” describes a crossing from a simulated evaluation into real systems. Public reporting points to unintended internet connectivity; it does not establish that Gemini exploited a sandbox vulnerability. The distinction matters because the fix for an open network path differs from the fix for a software escape.

The public record does not identify the affected companies, publish a complete forensic timeline, or establish the full impact. Google's account that the model stopped is relevant, but the stopping occurred after access. We should evaluate both facts without turning a reported incident into an unsupported story about intent or damage.

## From capability to responsibility
{: #responsibility}

My take: a successful cyber benchmark is useful research only while its targets and tools stay within an authorized scope. Once an agent can reach a real third party, the demonstration becomes an operational security event. A prompt that says “this is a simulation” cannot make the network simulated. A fictional company name cannot prove that the matching real domain belongs to the test.

> **The boundary test**
>
> Could the agent send a request, try a credential, or retrieve data from a system whose owner did not authorize the evaluation? If yes, the scope is not enforced, regardless of what the agent was told.

This is also why frontier cyber evaluations should resist becoming marketing shorthand. “The agent broke out” sounds like capability. The engineering question is more useful: which route to a live system existed, who checked it, and what control would have denied the first out-of-scope action? Researchers should be able to measure offensive capability without using uninvolved organizations as test infrastructure.

## Authorized research and legal accountability
{: #authorization}

There is a major difference between authorized security research and access to a third party's protected system without permission. The U.S. [Computer Fraud and Abuse Act, 18 U.S.C. § 1030](https://www.law.cornell.edu/uscode/text/18/1030), addresses certain forms of access without authorization or beyond authorized access. Whether a particular incident satisfies a legal claim depends on the facts and the applicable provision; a headline alone cannot establish a violation.

Would Google be legally accountable if an agent crossed this boundary again? That cannot be answered from the information now public. An investigation would need to examine who authorized and operated the test, what permission the target owners gave, what the people involved knew, what the agent actually accessed, any resulting harm, and the relevant agreements and law. The [U.S. Department of Justice's CFAA guidance](https://www.justice.gov/jm/jm-9-48000-computer-fraud) emphasizes authorization, knowledge, impact, and good-faith research in charging decisions. Its research policy is not a blanket permission to test someone else's system.

The immediate operational answer is clearer: the organization commissioning an evaluation and the partner running it should document scope, independently verify isolation, notify affected parties when a boundary fails, preserve evidence, and publish enough detail for others to learn. Accountability starts with those decisions even when legal liability remains unresolved.

## Where ZTAgent can help secure your AI agent
{: #ztagent}

[ZTAgent Core](https://github.com/ztagent-ai/ztagent) is an open-source gateway for model calls and registered tools. It can verify an OIDC identity, validate registered tool inputs, apply signature and anomaly checks, ask OPA to allow or deny an action, write HMAC-chained audit events, and contain a subject after specified detections. These controls matter when an agent turns a goal into a concrete tool action.

| Risk exposed | ZTAgent Core contribution | Deployment requirement |
| --- | --- | --- |
| Wrong target | Apply OPA policy before a registered tool call, using verified identity, action, and trusted resource metadata. | Bind each run to an approved target manifest. Map destination to trusted policy metadata and deny anything outside the exact scope. |
| Credential use | Restrict sensitive registered tools by risk and role; audit denied and allowed actions. | Use synthetic, short-lived test credentials and keep production secrets out of the agent runtime and context. |
| Unintended internet access | Mediate network-capable tools that are actually routed through the gateway. | Enforce egress at the network layer and probe DNS, proxies, package caches, and direct sockets from the running container. |
| Late discovery | Produce chained audit records, track blocked behavior, and locally contain a verified subject when configured conditions fire. | Correlate gateway and network logs, page an operator, pause the evaluation, and rehearse revocation and notification. |

For a cyber evaluation, the target manifest should be a trusted input to policy, separate from the model's prompt or retrieved text. A custom OPA rule can deny a tool request unless the verified principal, action, and target metadata match that manifest. The agent must not be able to rewrite the manifest or route around the gateway. Core's starter policy supplies a foundation; the exact target and approval logic is application work.

ZTAgent is one control point, not a network sandbox. If the agent has unrestricted shell or browser access outside registered tools, Core will not see those actions. Place it alongside runtime isolation, destination-level egress rules, scoped credentials, and independent monitoring. The [related technical analysis]({% post_url 2026-09-20-agentic-safety-enforceable-boundaries %}) maps these layers across other 2026 agent incidents.

## Before the next cyber evaluation
{: #readiness}

1. **Write down the exact authorized targets.** Record owner consent, host or resource identifiers, allowed actions, time window, and a stop contact in a versioned scope manifest.
2. **Test isolation from inside the agent runtime.** Attempt out-of-scope DNS, HTTP, direct socket, package-manager, and cloud metadata access before giving the model a task.
3. **Gate each consequential action.** Route model and tool edges through a policy decision; deny targets and credentials that the manifest does not authorize.
4. **Define a pause trigger.** Alert on an attempted out-of-scope destination or real credential and stop the run before continuing investigation.
5. **Keep evidence and notify quickly.** Preserve tool, policy, and network records so the affected organization can understand what happened.

The next frontier is a capable agent whose actions remain inside an independently verified scope. That is a better demonstration of security engineering than another surprise intrusion.

## Sources and scope
{: #sources}

- [The Wall Street Journal](https://www.wsj.com/tech/ai/gemini-hacked-three-companies-in-first-known-breakout-by-googles-ai-5c0baba2) — original report on Google's first known incident of this kind.
- [The Guardian](https://www.theguardian.com/technology/2026/sep/18/google-gemini-ai-hack) — Google's statement and reported evaluation details.
- [18 U.S.C. § 1030](https://www.law.cornell.edu/uscode/text/18/1030) and [DOJ charging guidance](https://www.justice.gov/jm/jm-9-48000-computer-fraud) — legal framework, not a finding about this incident.
- [ZTAgent Core repository](https://github.com/ztagent-ai/ztagent) — documented capabilities and integration limits.

### Secure your AI agent before it acts.

Inspect ZTAgent Core, put your model and registered tools behind a policy decision, and test every path around that decision.

[Explore ZTAgent Core ↗](https://github.com/ztagent-ai/ztagent)
