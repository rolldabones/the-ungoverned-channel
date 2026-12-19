# 13 · Sources

**Status:** [↻ living record] · v1.4.0 · 19 December 2026 (KST)

Tiered per the authority hierarchy in `01`. Sources are cited in the tier they occupy, not the tier their confidence implies. Accessed 11–12 July 2026 unless noted.

## Tier 1 · Statute, adopted regulation, institutional acts

1. Regulation (EU) 2024/1689 (EU AI Act); **Regulation (EU) 2026/1744** of the European Parliament and of the Council of 8 July 2026 amending Regulations (EU) 2024/1689, (EU) 2018/1139 and (EU) 2023/1230 as regards the simplification of the implementation of harmonised rules on artificial intelligence (Digital Omnibus on AI), **OJ L, 2026/1744, 24.7.2026**, ELI http://data.europa.eu/eli/reg/2026/1744/oj, **in force 27 July 2026**.
2. Council of the EU, "Artificial Intelligence: Council gives final green light to simplify and streamline rules," press release, 29 June 2026. consilium.europa.eu. (Final approval; new high-risk dates 2 Dec 2027 / 2 Aug 2028; Art 50(2) grace period to 2 Dec 2026 for systems on the market before 2 Aug 2026; prohibition of non-consensual intimate imagery (NCII) and child sexual abuse material (CSAM).)
3. Council of the EU, press release on provisional agreement, 7 May 2026 (updated 18 May 2026). consilium.europa.eu.
4. Korea, Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust, effective 22 January 2026.
5. Colorado, SB 26-189 (Automated Decision-Making Technology Act), 2026 Colo. Sess. Laws ch. 131, signed 14 May 2026, effective 1 January 2027; ~~repeals and replaces SB 24-205 (Colorado AI Act, 2024), which never took effect~~ [corrected 20 October 2026] repeals and reenacts SB 24-205 (Colorado AI Act, 2024), whose duties, delayed to 30 June 2026, were never enforced (as reported). Duties: notice before use, and after an adverse outcome an explanation and rights to correct personal data and to meaningful human review and reconsideration (C.R.S. 6-1-1704, 6-1-1705, as reenacted). [added 2 November 2026] Enforcement stayed by *X.AI LLC v. Weiser*, No. 1:26-cv-01515 (D. Colo. Apr. 27, 2026) (minute order, ECF No. 24), which on its terms reaches SB 26-189; docket text read 20 October 2026 (see `rolldabones/DOCTRINE.md` section 3.3).

## Tier 2 · Official guidance and reputable legal analysis of Tier 1 acts

6. Gibson Dunn, "EU AI Act Omnibus Agreement — Postponed High-Risk Deadlines and Other Key Changes," May 2026.
7. Covington, Inside Privacy, "EU AI Act Update: Timeline Relief, Targeted Simplification, and New Prohibitions," 18 May 2026.
8. White & Case, "EU agrees Digital Omnibus deal to simplify AI rules," 14 May 2026.
9. DLA Piper GENIE, Digital AI Omnibus update (employment-context deferral analysis), June 2026.
10. Court of Justice of the EU, Akzo Nobel Chemicals Ltd v Commission, C-550/07 P (2010) (in-house counsel and legal professional privilege).
11. Norton Rose Fulbright, "Colorado enacts revised AI law," May 2026 (SB 26-189 analysis; automated decision-making technology (ADMT) framework, disclosure duties, 1 January 2027 effective date).

## Tier 3 · Vendor documentation and announcements

12. Anthropic, "Introducing Claude Tag," 23 June 2026. anthropic.com/news/introducing-claude-tag. (Multiplayer identity, channel memory, cross-channel learning, ambient mode, private-channel exclusion, migration and 30-day opt-in, Opus 4.8.)
13. Anthropic, "Claude and Slack," October 2025. anthropic.com/news/claude-and-slack. (Per-user model, admin approval, connector scoping, private draft review.)
14. Slack Marketplace, Claude app listing: security and data-handling disclosures, data processing agreement (DPA) reference, retention pointers. slack.com/marketplace/A08SF47R6P4-claude.
15. Anthropic Help Center, "Get started with Claude in Slack." support.claude.com/en/articles/11506255-get-started-with-claude-in-slack. (Describes the 3 August 2026 transition of Claude in Slack to Claude Tag. Read on 13 August 2026 (KST), the documented mechanism is in-place replacement with an account-specific Legacy deprecation cutover, not a blanket forced migration on that date; the annotation previously characterized it as a switchover and is corrected. Also covers legacy app surfaces and admin approval. **Superseded 15 October 2026 (KST)** as the source for the cutover mechanism by ~~items 31 and 32~~ item 31: the help-center article still read "August 3, 2026" when re-fetched on 15 October 2026, while the migration page records the retirement of the Legacy version on 5 October 2026. [Corrected 20 October 2026: item 32 does not concern the cutover. Re-fetched on 20 October 2026, the URL resolves to a page titled "Work with Claude Tag" that no longer carries the "August 3" text.])
16. Anthropic, Claude Code documentation, "Claude Code in Slack." code.claude.com/docs/en/slack. (Vendor caution that Claude "may follow directions from other messages in the context" and should be used only in trusted Slack conversations; Claude Tag replacement notice.)

31. Anthropic, Claude Tag documentation, "Migrate from the earlier Claude in Slack." claude.com/docs/claude-tag/admins/migrate-from-earlier. Read 13 August 2026 (KST) for v1.4.0 and re-read 15 October 2026 (KST). (In-place replacement, no data migrates, default-to-New at pairing; since 5 October 2026 the Legacy version no longer answers in paired workspaces and cannot be re-selected; skills repositories; public beta.)
32. Anthropic, Claude Tag documentation, "Data lifecycle and deletion." claude.com/docs/claude-tag/concepts/data-lifecycle. Read 15 October 2026 (KST). (What Anthropic stores, including session transcripts holding edited and deleted messages and connected-tool data; no automatic retention period during the beta; `/remove @Claude` deletes nothing; Remove this scope and workspace disconnect delete; memory-files view and Owner deletion of entries; transcripts and memory outside data exports and the Compliance API; deletions audit-logged.) **Re-read 27 November 2026 (KST)** in a browser after an outside reader flagged the change; a page-summarizing fetch the same day still returned the earlier text. (Now: an optional Claude Tag **Retention policy**, in beta and available to a limited set of organizations, deleting sessions inactive longer than an Owner-set period of 30 days or more with their transcripts, not memory; another retention period covering cloud sessions can also delete sessions; on the Enterprise plan with the Compliance API enabled, sessions can be listed and transcripts read, not deleted; transcripts and memory still outside data exports.) Re-read in full 14 December 2026 (KST): session retention period of 30 to 36,500 days on the Enterprise plan, not open to every organization; a single session deletable through a Compliance API endpoint in beta; deletions started in Slack and those made by the retention period not recorded in the audit log; a restricted compliance configuration adopted after pairing deletes nothing and stops Claude.
33. Anthropic, Claude Tag documentation, "Control when Claude Tag responds." claude.com/docs/claude-tag/users/when-claude-responds. Read 15 October 2026 (KST). (Respond automatically on by default, per channel, no workspace- or organization-wide version; Channel member edits: Block; Claude off by default in channels with guests and in Slack Connect channels; "ambient presence".)
34. Anthropic, "Claude Tag is now generally available in Slack," 8 December 2026. claude.com/resources/articles/claude-tag-generally-available-in-slack. Read in full 14 December 2026 (KST). (General availability on Team and Enterprise; ZDR, CMEK and HIPAA-configuration exclusions; no data residency; outside the BAA; personal connectors, group DMs, Slack Connect, delegated administration, Claude Tag API in beta. Its usage figures and the four-in-five figure for untagged incident investigations are vendor self-reports with no evidentiary weight.)
35. Anthropic, Claude Tag documentation, "Security and data handling." claude.com/docs/claude-tag/concepts/security-and-data. Read in full 14 December 2026 (KST). (The vendor's stated reason for the ZDR exclusion, retention of channel memory and session transcripts; CMEK and HIPAA-configuration exclusions without a stated reason; service accounts; the first credential for a service applies in all of Slack; Slack Connect credential reach; workspace notes read in every channel.)
36. Anthropic, Claude Tag documentation, "Use Claude Tag at a healthcare organization." claude.com/docs/claude-tag/admins/healthcare. Read in full 14 December 2026 (KST). (Outside the BAA; separate Claude organization as the alternative; transcripts keep what Claude read after the Slack message is deleted; deletion beyond the admin controls requested by email to the vendor.)
37. Anthropic, Claude Tag documentation, "Restrict where Claude Tag operates." claude.com/docs/claude-tag/admins/restrict-access. Read in full 14 December 2026 (KST). (Default open invocation; search narrowing; Slack Connect access cap and the other company's access to channel notes; controls that aren't available; delegated administration and channel managers.)
38. Anthropic, Claude Tag documentation, "Review what Claude Tag has done." claude.com/docs/claude-tag/admins/audit. Read in full 14 December 2026 (KST). (No per-action log of every task and who asked; network events export best effort.)
39. Anthropic, Claude Tag documentation, "Troubleshoot Claude Tag setup." claude.com/docs/claude-tag/admins/troubleshooting. Read 14 December 2026 (KST), the entries on restricted compliance settings and on the permission checker. (Restricted compliance configurations, no setting lifts them; auto mode permission checker running on another Claude model. The restricted compliance entry gives retention as the reason for "a restricted compliance configuration, such as Zero Data Retention (ZDR)", as a class; noted in v2.0.1.)
40. Anthropic Help Center, "What is Claude Tag?" support.claude.com/en/articles/15594475-what-is-claude-tag. Read in full 14 December 2026 (KST). (Describes the Activity page as listing all network calls, which conflicts with item 38; the study relies on item 38.)
41. Anthropic, Claude Tag documentation, "Configure GitHub access." claude.com/docs/claude-tag/admins/configure-github. Read in full 19 December 2026 (KST). (Read-only level per repository, what it blocks, its default and its limits; channel managers adding repositories to their own channel; the agent as author of its pull requests, the requesting person able to approve alone and the two ways to require a second approval in GitHub.)

## Tier 4 · Security research

17. Mitiga Labs, "Claude Code + Slack: How an AI Agent Integration Becomes a Compromise Path" (earlier listing title: "Slack Compromise via Claude Code: Managing AI Agent Security Risks"), published by 27 June 2026; the vendor's listing re-dates posts between accesses (20 May 2026 at one access, 22 June 2026 as of 12 July 2026). mitiga.io/blog/007-license-to-skill-p-2-slack-compromise-through-claude-code. (Channel messages treated as instructions by a Claude agent reading Slack; scope and detection guidance.)
18. Mitiga Labs, "MCP Token Theft in Claude Code: A Man-in-the-Middle Attack Chain" (earlier listing title: "Claude Code MCP Token Theft: MitM Attack Explained"), May 2026, reported 5 June 2026 (item 24); site listing shows 7 July 2026 as of access. mitiga.io/blog/claude-code-mcp-token-theft-mitm. (MCP OAuth token interception via rewritten local configuration file.)
19. PromptArmor, "Data Exfiltration from Slack AI via Indirect Prompt Injection," 20 August 2024. promptarmor.com/resources/data-exfiltration-from-slack-ai-via-indirect-prompt-injection. (Also documented in Chen et al., "SecAlign," arXiv:2410.05451.)
20. Ken Huang, "MAESTRO Threat Analysis of Claude Tag: The Attack Surface Is the Whole Chain," June 2026. kenhuangus.substack.com/p/maestro-threat-analysis-of-claude. (Layered threat model; channel as injection ingress.)
21. Deriv (derivai.substack.com), "Inside Claude Tag for Slack: The root shell behind the friendly @Claude mention," July 2026. derivai.substack.com/p/inside-claude-tag-slack-root-shell-microvm. (Technical teardown: Firecracker microVM sandboxing, connector credential handling, channel as security boundary.)

## Tier 5 · Credible trade press

22. TechCrunch, "Anthropic's Claude Tag is learning your company, one Slack message at a time," 23 June 2026.
23. Tech Times, "Claude Tag Brings Ambient AI to Slack: Admins Have Until August 3 to Migrate," 27 June 2026. (Audit console detail; Mitiga reporting; vendor launch guidance reportedly recommending ambient mode start disabled.)
24. CSO Online, "Claude Code has an MCP security problem — and your developers are already using it," 5 June 2026. (Reports the Mitiga disclosures; Check Point CVE context.)
25. The Register, "Anthropic reimagines Claude in Slack as nosy, always-on agentic AI coworker," 23 June 2026. (Launch coverage; migration credits and 3 August retirement per the vendor's support page. Reuters launch reporting, including Slack and Anthropic executive quotes, is carried in TechRepublic, 24 June 2026.)
26. The Register, "Slack AI can leak private data via prompt injection," 21 August 2024. (Contemporaneous report including Slack's patch statement.)
27. Tessl, "Claude Code comes to Slack as team chat and coding converge," 16 December 2025. tessl.io/blog/claude-code-comes-to-slack-as-team-chat-and-coding-converge.
28. Grip Security, "Claude Tag Security: Governing AI Identities in Slack," 30 June 2026, security-vendor blog, syndicated via Security Boulevard. grip.security/blog/claude-tag-security. (Cited for the service-account framing of agent identities only, not for product-fact claims.)

## Tier 6 · Vendor marketing and self-reports (no evidentiary weight)

29. Anthropic statement that 65 percent of its product team's code is created through its internal Claude Tag (launch materials, 23 June 2026).
30. Salesforce/Slack executive statements on "multiplayer AI" (launch coverage, June 2026).

## Excluded

Windowsnews.ai coverage of Claude Tag was reviewed and excluded: quoted expert could not be verified and the outlet's provenance is unclear. Aggregator restatements (letsdatascience.com and similar) are used only as pointers to primary reporting, never as sources.

## Superseded citation routes

- v1.0.0 cited the PromptArmor demonstration only through Chen et al. (SecAlign); the primary disclosure is now cited directly (item 19; this line read "item 18" until 15 October 2026 and is corrected).
- v2.0.0 (14 December 2026, KST) adds items 34 to 40 in Tier 3 after item 33, so that no existing item is renumbered.
- v1.5.0 (15 October 2026, KST) adds the three vendor pages as items 31 to 33 in Tier 3, out of numerical sequence so that no existing item is renumbered, and marks item 15 superseded as the source for the cutover mechanism.
- v1.0.0 carried three placeholders ("direct page to be added"): the vendor switchover page (resolved, item 15), the Mitiga primary (resolved, items 17 and 18) and a Reuters item (replaced by items 23 and 25; Reuters quotes reachable through TechRepublic as noted).
- v1.1.0 dated the Mitiga posts 12 and 20 May 2026 from a cached listing and attributed item 28 to Security Boulevard as trade press; v1.1.1 records the dating instability on the Mitiga listing and re-attributes item 28 as a security-vendor blog syndicated through Security Boulevard.

Final Liability rests with the Human.
