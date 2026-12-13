# 03 · Product Architecture and Control Surfaces

**Status:** [✓ final] · v1.2.1 · 14 December 2026 (KST)

## What the product is

Claude Tag is a persistent agent that joins Slack channels as a team member under a single organizational identity. The identity model inverts the legacy app's: where the per-user app acted under the tagging user's own permissions and billing, Tag acts under an organization-scoped agent identity with admin-defined tool access, and channel work is billed to the organization. Any channel member can tag @Claude to delegate a task; the agent decomposes the task into stages and executes them asynchronously, sometimes over hours or days, using whatever tools have been scoped to it, posting progress and results back into the thread. It retains memory of the channels it inhabits and, where granted permission, gathers context from other channels and connected data sources (Anthropic states it does not report from private channels). With ambient mode enabled it monitors its channels continuously, flags what it judges relevant and follows up on stalled threads without being asked. It runs on Opus 4.8 and, per independent technical analysis, executes tasks in per-session sandboxed microVMs.

Three properties define the governance object:

1. **Shared identity.** One Claude per channel serves every member. There is no per-user agent instance in the channel context.
2. **Persistent memory.** Context accumulates across sessions and users. The agent's behavior at time T is a function of everything it has read up to T, ~~which no one can enumerate~~ [superseded 20 October 2026: an Owner can view and delete memory-file entries (`12` Q5); what stays beyond the deployer's reach is the session transcripts, which cannot be deleted per thread, and the earlier memory versions stored until the scope's data is deleted].
3. **Initiative.** In ambient mode, the trigger for action is the agent's own judgment of relevance, not a human instruction.

## Control surfaces the vendor provides

Recording these accurately matters, because the study's thesis is not that controls are absent but that they are misaligned with the product's risk.

| Control | What it does | What it does not do |
|---|---|---|
| Admin app approval | Workspace admins must approve the app; org-wide or per-workspace deployment | Does not govern per-channel risk once approved |
| Channel scoping | Admins choose which channels the agent joins and which connectors each channel gets | The channel is the unit; no per-user entitlement within a channel |
| Connector scoping | Tool access (repos, docs, email, SaaS) is admin-granted | Scopes are static grants, not task-scoped or time-boxed |
| Spend limits | Token spend caps set at organization and channel level; work that would exceed a cap is declined | A budget control, not a conduct control: it bounds the cost of misuse, not its occurrence |
| Private channel exclusion | Cross-channel learning does not report from private channels (vendor statement) | Public channel content, including pasted confidential material, is in scope |
| Ambient mode toggle | ~~Off/on per configuration; vendor launch guidance reportedly recommends starting with ambient disabled~~ [superseded 20 October 2026: the vendor setting **Respond automatically** is on by default, per channel (`12` Q4)] | ~~Default posture and per-channel granularity: see `12-open-questions.md`~~ [resolved, `12` Q4]: there is no workspace- or organization-wide version, and any channel member can change it by asking Claude unless an Owner sets **Channel member edits** to Block |
| Draft-privately review (legacy app) [superseded 20 October 2026: the legacy app no longer answers in channels of paired workspaces since 5 October 2026, see `02-timeline.md`] | Public-thread drafts shown to the requester before posting | Applies to the per-user flow; the agentic multi-stage flow posts work products directly |
| Centralized audit console | Logs which user initiated each request and what tools the agent used | Does not capture memory state, does not make outputs reproducible, ~~retention unverified~~ [20 October 2026: retention and export of the activity log remain Unknown; `12` Q2 is partly resolved, for transcripts and memory only] |
| Data handling | Commercial Slack data handled per Anthropic's data processing agreement (DPA); not used for training by default | ~~Vendor-held memory remains non-enumerable by the deployer~~ [superseded 20 October 2026: memory files are enumerable by an Owner (`12` Q5)]. Session transcripts cannot be deleted per thread, earlier memory versions remain stored until the scope's data is deleted, and neither transcripts nor memory are in the organization's data exports (`12` Q2) [27 November 2026 (KST): transcripts can be listed and read, not deleted, through the Compliance API on the Enterprise plan, and inactive sessions can be deleted under the Claude Tag Retention policy, in beta and available to a limited set of organizations] |
| Availability exclusions [added 14 December 2026 (KST), general availability 8 December 2026] | Team and Enterprise plans only; not available to organizations with Zero Data Retention (ZDR), a customer-managed encryption (CMEK) policy or the Health Insurance Portability and Accountability Act (HIPAA) configuration applied to Claude Code (local mode) and Cowork (local mode); no data residency; outside the Business Associate Agreement (BAA) | States a reason for ZDR only: retention of channel memory and session transcripts. ~~For the other exclusions the reason is Unknown.~~ [narrowed 14 December 2026 (KST), v2.0.1: the troubleshooting page gives the same reason for "a restricted compliance configuration, such as Zero Data Retention (ZDR)", as a class (`13` item 39); whether the CMEK and HIPAA configurations belong to that class is not stated; the reason for the absence of data residency is Unknown]. A restricted compliance configuration adopted after pairing deletes nothing already stored and stops Claude responding (`13` items 32 and 35) |
| Permission checker [added 14 December 2026 (KST)] | Channel sessions and routines run in auto mode, in which a checker running on another Claude model reviews each action and can stop it | Is a model reviewing a model, not a deterministic rule; turning that model off for the organization changes what it blocks (`13` item 39) |

## The architectural observation that organizes everything else

Slack's permission model is channel-based. Enterprise entitlement models, and every accountability framework worth the name, are person-based. The product inherits Slack's model: the relevant question inside the product is "what can this channel's members collectively ask the agent to do," not "what may this person do." Every governance failure analyzed in this study (`04` through `08`) is a downstream consequence of that single substitution of the channel for the person as the unit of control.

Final Liability rests with the Human.
