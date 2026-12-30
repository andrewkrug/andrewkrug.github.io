# Standing themes

Edit this file as Andrew's interests shift. The `propose-blog` skill reads it every run.

## 1. The vulnpocalypse as a transformative moment

**Position:** AI collapsing the cost of finding and exploiting bugs is not just a volume problem; it is a forcing function that changes how the industry has to work. The bottleneck moved from finding bugs to validating and fixing them. This is an opportunity as much as a threat.

**Already covered:** `the-bugs-are-damn-near-free.md` (attacker economics, EV equation, shared queue across Detection / AppSec / Cloud Security, in-the-wild exploitation rates, EPSS vs CVSS).

**Promised follow-up:** the "bugonomics" ROI analysis, with data and notebook, planned for 1H 2027.

**Angles not yet taken:**
- What "transformative" means concretely: which industry practices (patch SLAs, CVSS-driven triage, bug bounty economics, disclosure norms) break, and what replaces them.
- Maintainers and open source under report floods (curl, bounty shutdowns), and who pays for validation.
- What changes for small teams that can't staff a triage function.

## 2. How I think about advocacy work in the software space

**Position:** (Andrew to fill in; keep this section current. The skill must not invent his views here.) Starting points to confirm with him: advocacy is a feedback channel in both directions, between a community and the people building the product; it is measured by trust and outcomes rather than impressions; it is distinct from marketing and from sales (the site states "no sales inquiries").

**Source material in the repo:** `src/speaking.njk`, `src/bio.njk`, `src/_data/*` for talks, community roles, and fwd:cloudsec involvement.

**Angles not yet taken:**
- What advocacy is, what it isn't, and how to tell the difference from the inside.
- How to measure advocacy without vanity metrics.
- Advocacy for security specifically: making the secure path the easy path for developers.
- The conference talk as research: using a CFP to force a hard problem into shape.

## 3. How cloud security is evolving

**Position:** Cloud security is not dead (Gonda's "Cloud Security Is Dead. Long Live Infrastructure Security" is cited in the existing post), it is unfinished for most organizations. Risk is moving into identity, CI/CD, supply chain, AI pipelines, and the seams between teams. Defaults move the numbers; organizational intent mostly doesn't.

**Already covered:** the "Cloud Security Is Now Infrastructure Security" and "If You Can't Check Those Boxes" sections of the existing post (Datadog State of Cloud Security data, IMDSv2, data perimeters, long-lived keys).

**Angles not yet taken:**
- Identity as the control plane: what "own identity, own the outcome" means operationally.
- Secure-by-default as the only lever that reliably moves fleet-wide numbers; what providers should flip next.
- Multi-cloud and the SaaS/OAuth sprawl that sits outside the cloud console.
- What a cloud security team's job looks like when posture is mostly automated.

## 4. Incident response as a measure of readiness for agentic fixes

**Position:** Whether an organization can safely let AI agents fix things automatically is predicted by how well it already does incident response: knowing what you own, having reliable detection, being able to scope blast radius, having tested rollback, and having clear authority to act. IR maturity is the readiness test for agentic remediation. (Treat this as Andrew's thesis; ask him for the specifics he has in mind before outlining in depth.)

**Already covered:** only touched on in the existing post (auto-remediation as a precondition for "cloud security is dead", detection doing the work patching used to do). Largely open ground.

**Angles not yet taken:**
- A readiness checklist: what you'd need to be true in IR before turning on an agent that merges fixes.
- Autonomy levels for remediation (suggest, open PR, auto-merge with guardrails, auto-deploy) mapped to IR capabilities.
- Postmortems as training data and as the policy source for what an agent may do.
- Failure modes: an agent "fixing" during an active incident, destroying evidence, or widening blast radius.
- Metrics that matter: time to scope, time to contain, rollback success rate, fraction of incidents resolved from a runbook.

## Voice notes (from the existing post)

- Plain, direct, lightly wry; short declarative headings; a quotable line or two per post.
- Argument first, with numbers and primary sources behind it; no hand-waving about "AI changes everything".
- Reassures where warranted ("none of this calls for panic, just better plumbing").
- Discloses AI-assisted research; the argument and edit are Andrew's.
- Names people and sources precisely; credits conference talks (fwd:cloudsec) and original researchers.
