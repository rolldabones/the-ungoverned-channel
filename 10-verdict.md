# 10 · Verdict, Stress-Tested

**Status:** [✓ final] · v1.0.6 · 28 December 2026 (KST)

> **General availability note, 14 December 2026 (KST).** The re-run at general availability (`05`, re-check note of this date) breaks no ledger row. Three vendor controls are recorded against the thesis: search narrowed to channels Claude is in, the permission checker and the access cap in Slack Connect channels. Two findings move adversely: a new credential applies across all of Slack by default, and there is no per-action log of every task and who asked. The claim below stands as written.

> **Correction, 17 August 2026 (KST).** This file carried the claim that the legacy Claude in Slack app was force-migrated on 3 August 2026. **That claim is struck.** It was struck in v1.4.0 on 13 August 2026 against the vendor's own migration documentation, and the correction reached `02-timeline.md` and `05-feature-control-ledger.md` but not this file. Claude Tag replaces the earlier app *in place*: the same Slack app and `@Claude` handle remain, no data migrates, pairing the workspace defaults every scope to New, and Legacy is deprecated on an ~~**account-specific** cutover date~~ [superseded v1.5.0: the Legacy version was retired in every paired workspace on 5 October 2026, see `02-timeline.md`] after which Legacy scopes stop responding. There was no blanket automatic conversion on 3 August 2026.

## The claim

Ungoverned by default, governance-degrading by design; governable only at a discount that consumes most of the marketed value.

## The best counterarguments, taken seriously

**1. "The controls exist; you listed them yourself."** True (`03`, ledger row 9). Admin approval, channel and connector scoping, an ambient toggle, private-channel exclusion, an audit console. The rebuttal is not that these are fake but that they are perimeter controls on an interior problem: every one of them governs what the agent may touch, and none governs what happens among the people and the memory inside a channel the agent has lawfully joined. The failure modes in `04` (attribution, diffusion, authority, laundering) all occur entirely within the approved perimeter.

**2. "This is just the shared service account problem, and we solved that."** Partially true, and the study adopts the playbook where it transfers (C5). But the five non-transferring properties (`04.F`: memory, initiative, language as control plane, non-determinism, cross-context synthesis) are exactly the properties the identity playbook has no verbs for. Recertifying an account's scopes quarterly does nothing about what the account learned in the interim.

**3. "Human teams are also unattributable composites."** Met directly in `04.A`. Human contributors can be identified and questioned; bounded knowledge limits contribution; checkpoints are organization-designed. The agentic composite fails all three. The instinct behind the objection (document ownership) is correct and is adopted as C1.

**4. "The vendor will fix this."** Possibly, and the study binds itself to that possibility: ~~predictions P2 and P4 (`11`) are~~ prediction P2 (`11`) is registered precisely so that vendor remediation, if it comes, falsifies parts of the thesis on the record [corrected 20 October 2026: P4, default-on proactive behavior, is registered for the thesis rather than against it and is not remediation]. But the structural observation resists optimism: the displaced controls are not oversights, they are the features. A vendor can add memory enumeration and expiry tooling (P2, and it should) [updated 27 December 2026 (KST): P2 was confirmed early on 15 October 2026; enumeration and per-channel reset have shipped and memory expiry has not (`11`)]. A vendor cannot add individual attribution to a shared identity, or human initiation to an ambient agent, without unshipping the product. Rows 2 and 9 of the ledger are open to a vendor's fix; rows 1, 3 and 4 are the business model.

**5. "This is theater: an author who works with Anthropic's models performing skepticism about an Anthropic product to buy credibility."** The sharpest objection, and it cannot be fully answered from inside. Partial answers: the study's claims are sourced to ~~independent research and adopted regulation~~ adopted regulation, vendor documentation and independent research, tiered in `13`, [corrected 27 December 2026 (KST)] rather than to the drafter's authority; the predictions register creates falsifiable commitments the drafting process cannot later soften; and the reader holds the repository, so every revision that weakens a claim will be visible in the changelog. The residual risk that the framing itself is subtly generous is real and is left standing here, in the verdict, where it belongs.

## The verdict

The categorical claim "ungovernable" fails, and the study is better for its failure: a tool that yields, however expensively, to named ownership, scope minimalism, feature refusal and a rehearsed exit is governable in the only sense the word usefully has. What survives is the population-level claim, which matters more. Governability here is priced in exactly the currency most deployers will not spend: declined features, slowed adoption, standing review functions with no vendor support and controls that must be rebuilt in-house against a deprecation clock the deployer does not control ~~nor can see, the Legacy cutover being set per account rather than published~~ (superseded v1.5.0: the cutover was fixed and public, 5 October 2026, and still not the deployer's; what the deployer cannot see is the next one). The prediction that most deployments will therefore run ungoverned is not cynicism; it is the default configuration plus the deadline plus the discount. The predictions register will keep score.

One sentence for the board that asked: **the product is governable; your deployment of it, on the vendor's timeline and defaults, will not be.**

Final Liability rests with the Human.
