# INTERNAL MEMORANDUM

| | |
|---|---|
| **TO:** | Jason (Operator) · Carlos (Capital Partner) · Gil Lopez (Systems Architect) |
| **FROM:** | Strategic Planning — Wholesale Real Estate AI Operation |
| **DATE:** | March 2026 |
| **RE:** | Evie AI System — Operational Readiness, Capability Assessment & Launch Strategy |
| **CLASSIFICATION:** | **Confidential — Internal Use Only** |

---

## Executive Summary

This memo summarizes the strategic direction, operational assessment, and launch sequencing for the Evie-powered wholesale real estate operation being built by Jason, Carlos, and Gil Lopez. It is intended to serve as a shared reference point before any capital is committed or contracts are signed.

The core question this memo answers is: given where we actually are — pre-revenue, sub-$1,000/month budget, no deal history — what is the right sequence of moves, and what can Evie realistically handle?

| THE VERDICT ON TIMING | THE VERDICT ON CARLOS | THE VERDICT ON EVIE |
|---|---|---|
| Do not build the AI system yet. Close two deals manually. Let the deal fees fund the build. | Partner first, sell second. Rev-share for 90 days. Formalize after 5 closed deals. | ~80% capable for buyer-side ops on criteria-defined tasks. Per-deal pay now. Full-time at 5–6 deals/month. |

---

## The Idea — What We Are Actually Building

The business is wholesale real estate assignment. The team sources off-market properties, gets them under contract at a discount, and assigns those contracts to end buyers (investors) for assignment fees typically ranging from $5,000 to $20,000 per deal. No rehab, no holding, no flipping. Pure contract assignment.

The differentiation from other wholesalers — specifically from the operators who have burned Carlos in the past — is that this operation is being built with a data-driven, compliance-first AI calling infrastructure designed by Gil Lopez. That infrastructure (which we call Evie) is capable of processing tens of thousands of property records per month, identifying motivated sellers, routing qualified leads to human closers, and automating buyer-side operations including deal posting, follow-up, and contract delivery.

That is the vision. The reality of where we are today is that we are a pre-revenue startup with under $1,000/month in available budget. The full Evie system costs $3,000–$7,000/month to run at scale. Those two facts define the entire sequencing strategy in this memo.

> **TWO WHOLESALE DEALS AT $7,500 AVERAGE = $15,000. THAT FUNDS SIX MONTHS OF THE FULL SYSTEM. CLOSE THE DEALS FIRST.**

---

## Evie — Capability Assessment & Probability of Success

Evie was designed and built by Gil Lopez as a wholesale real estate AI operating system. The system is technically sound and the architecture has been designed against U.S. compliance requirements including TCPA, FTC TSR, and state-level DNC rules. **Compliance posture requires ongoing counsel review on a minimum quarterly cadence and before any new state or channel is activated** — see Section 4 of the Service Agreement for the full qualification schedule.

The question is not whether Evie can work. The question is what Evie can handle at each stage of this operation, and what confidence level we should assign to each function.

### How Confidence Scores Are Assigned

Confidence percentages below are not gut estimates. Each score is derived from three measurable criteria:

| Criterion | What It Measures |
|-----------|-----------------|
| **Task structure** | Is the task rule-based and repeatable (high), or does it require contextual judgment (low)? |
| **Template coverage** | Does a documented SOP or template exist that removes ambiguity? |
| **Failure cost** | What breaks if Evie gets it wrong — a delayed deal (recoverable) or a compliance violation (not recoverable)? |

Scores will be recalibrated after the first 30 deals using actual KPIs: task completion rate, error rate per 100 executions, and escalation frequency. The scores below are pre-launch baselines, not permanent assessments.

### Capability Breakdown by Function

| Task | Confidence | Basis | Notes |
|------|-----------|-------|-------|
| Multi-platform deal posting (all 6 platforms) | **90%** ✅ | Fully rule-based; SOP exists; failure = delayed post, recoverable | Core function — repeatable with zero judgment required |
| DocuSign send, track, and coordinate with buyers | **90%** ✅ | Tool-driven workflow; Gil guardrails in place; failure = delayed signature, recoverable | Drops to 70% if buyer has LLC/trust complications |
| Buyer inquiry management and triage (hot/warm/cold) | **85%** ✅ | Rule-based if Carlos's criteria doc is complete; failure = misrouted inquiry, recoverable | Score assumes criteria doc is signed off before launch |
| Buyer follow-up cadence (2x/week warm, weekly cooling) | **85%** ✅ | Scripted cadence; SOP exists; failure = missed touchpoint, recoverable | Drops to 65% without CRM template discipline |
| Proof of funds collection and buyer qualification | **75%** ⚠️ | Partially rule-based; gray area on non-standard POF formats | Needs written POF acceptance standards from Carlos before launch |
| Property access and walkthrough coordination | **70%** ⚠️ | Market-dependent; no SOP yet for unknown geographies | Rises to 85% once contact lists for target zip codes are established |
| Weekly CRM reporting and pipeline tracking | **70%** ⚠️ | Template-dependent; failure = stale data in report, recoverable | Requires consistent data entry by Jason |
| LLC/Trust decision-maker identification | **65%** ⚠️ | Process exists (see SOP below) but SOS lookup is manual and state-dependent | Escalate to Jason if SOS search returns no result within 48 hrs |
| AI calling system management and monitoring | **20%** ❌ | Requires engineering judgment; high failure cost if misconfigured | Gil's domain — do not delegate |
| TCPA / DNC compliance management | **15%** ❌ | High failure cost; requires legal judgment; state rules vary materially | Counsel-owned — do not delegate |
| Seller negotiations | **0%** ❌ | Requires real-time contextual judgment; failure cost = lost contract | Jason's core function — never delegate |

> **OVERALL ASSESSMENT: ~80% OPERATIONAL CONFIDENCE FOR BUYER-SIDE SCOPE**
>
> The 80% figure applies specifically to buyer-side tasks where SOPs exist and failure is recoverable. It explicitly excludes compliance, tech stack management, and seller-side work. This score is a pre-launch baseline and will be updated monthly using actual task completion rate and error rate data. **Target: 88%+ by Month 3** as templates mature.

---

## LLC / Trust Decision-Maker Identification SOP

This is a required workflow before any outbound contact attempt on a property vested in an LLC, corporation, trust, or other non-individual entity. Skipping this step produces wrong-party contacts and creates TCPA exposure.

### When This SOP Applies

Trigger this workflow whenever the deed vesting field contains any of the following:
- Any string ending in: `LLC`, `LP`, `Inc`, `Corp`, `Ltd`, `Trust`, `Trustee`, or `TR`
- Any name followed by "et al." or "and/or"
- Any name that does not resolve to a natural person in BatchData

---

### Step 1 — Extract the Deed Signer

**Source:** County recorder deed record (available via BatchData or county assessor direct)

**What to pull:**
- Vesting name exactly as it appears on the most recent deed
- Instrument date (how old is the ownership — older = more likely stale contact info)
- Grantor name on the deed (the person who *sold* to this entity — useful as a back-channel)

**Record in CRM:**
```
Entity type:      [LLC / Trust / Corp / LP / Other]
Vesting name:     [exact as on deed]
Instrument date:  [MM/YYYY]
Grantor name:     [if available]
```

---

### Step 2 — Secretary of State Manager / Member Lookup

**Purpose:** Identify the registered agent and, where disclosed, the member(s) or manager(s) of the entity.

| Entity Type | Where to Look | What You Are Finding |
|-------------|--------------|----------------------|
| LLC | State SOS business search → Articles of Organization or Annual Report | Registered agent + member/manager names if disclosed |
| Corporation | State SOS business search → Articles of Incorporation | Registered agent + officer names |
| LP / LLP | State SOS business search | General partner name |
| Series LLC | Parent LLC filing first, then series schedule | Controlling member of the specific series |
| Foreign entity | State of formation SOS (not just the state where property sits) | Same as above in home state |

**Record in CRM:**
```
SOS state searched:              [state]
SOS search date:                 [date]
Registered agent:                [name + address]
Member/Manager/Officer found:    [names]
SOS result confidence:           [High = named individuals / Medium = agent only / Low = no result]
```

> **If SOS returns no result or only a registered agent name:** Do not skip ahead. Flag as "SOS unresolved" and proceed to Step 3 before any skip trace.

---

### Step 3 — Trust Trustee Identification

**Applies when:** Vesting contains "Trust," "Trustee," "TR," "Living Trust," "Revocable Trust," or similar.

1. Check deed for trustee name — it is often present in the vesting line (e.g., *"John Smith, Trustee of the Smith Family Trust dated 01/01/2010"*)
2. If trustee name is on the deed → proceed to Step 4 with trustee as the target contact
3. If trustee name is **not** on the deed:
   - Search county recorder for a recorded Declaration of Trust or Certification of Trust for this parcel
   - Search BatchData for any prior deeds on this parcel that may name the trustee
   - If still unresolved → flag as "Trust unresolved" and escalate to Jason

**Record in CRM:**
```
Trust name:           [exact]
Trustee found:        [yes / no]
Trustee name:         [if found]
Source of trustee ID: [deed / recorded declaration / prior deed / other]
```

---

### Step 4 — Skip Trace Priority Order

Once a natural person has been identified (member, manager, officer, or trustee), run skip trace in this exact order. Do not skip levels unless the prior level returns zero results.

| Priority | Source | Why This Order |
|----------|--------|----------------|
| 1st | BatchData Person Search — identified name + entity address | Highest match accuracy when you have both name and associated address |
| 2nd | BatchData Person Search — identified name + property address | Catches cases where person's mailing address differs from entity address |
| 3rd | TLO / IDI cross-reference (if BatchData returns no result) | Secondary database with different source coverage |
| 4th | LinkedIn / public business profiles (corporate officers) | Useful for entities with public officer listings |
| 5th | Grantor name from Step 1 as alternate contact path | Back-channel — seller to this entity may still have influence |

> **Do not call the registered agent** unless all five levels return zero results. Registered agents are not decision-makers.

---

### Step 5 — Confidence Score Assignment

Before any contact attempt, assign a contact confidence score:

| Score | Criteria | Action |
|-------|----------|--------|
| **A — High (85%+)** | Named individual identified via deed or SOS + skip trace returned 2+ phone matches + address history consistent | Proceed to dial — priority record |
| **B — Medium (60–84%)** | Named individual identified but only 1 skip trace match OR address history inconsistent | Proceed to dial — note uncertainty in CRM; use verification opener |
| **C — Low (40–59%)** | Individual identified but no skip trace match, OR match returned but name confidence is weak | Hold — attempt one additional skip trace source before dialing |
| **D — Unresolved (<40%)** | No individual identified after Steps 1–3, OR all skip trace sources return no result | Escalate to Jason — do not dial |

**Record in CRM:**
```
Contact confidence score:  [A / B / C / D]
Decision-maker name:       [final identified name]
Best phone number:         [number + source]
Alternate phone:           [if available]
Score rationale:           [one sentence]
```

---

### Step 6 — Escalation Protocol

Escalate to Jason **same business day** when any of the following are true:

- SOS search returns no result after searching both the property state and likely state of formation
- Trust trustee cannot be identified after checking deed, recorded declarations, and prior deeds
- Skip trace returns zero results across all five priority sources
- Entity appears dissolved, revoked, or administratively inactive per SOS records
- Property is vested in a land trust (common in Illinois) — requires a different resolution path
- Any record that has been attempted twice with no right-party contact

**Jason's escalation options (in order):**
1. Direct mail to entity address — no phone contact attempt
2. Contact grantor from Step 1 as a referral path
3. Mark record as "unworkable — entity" and remove from active campaign
4. Refer to title company or real estate attorney for ownership resolution (high-value targets only)

---

## Gil Lopez — The Architect

Evie exists because Gil Lopez built it. The entire technical compendium underpinning this operation — the enrichment waterfall, the compliance architecture, the consent ledger design, the API contracts, the phased deployment framework — is Gil's work product.

Without the system Gil built, this would be a standard wholesale operation running on a spreadsheet and a power dialer. With it, this operation has a defensible, scalable, AI-powered lead generation engine that can be packaged as a service for Carlos and eventually for other investors.

> *"You built the whole system. Without you this is just three guys cold-calling with a spreadsheet. Your name is on this thing because it deserves to be." — Jason*

Gil's compensation is structured to reflect his foundational role without front-loading cash the operation does not have yet. In Phase 1–2, he earns $150 per deal closed from the pre-split pool. In Phase 3, his build-out fee and ongoing maintenance retainer are agreed separately before that phase launches.

### Gil's Compensation Structure

| Component | Amount | Paid From |
|-----------|--------|-----------|
| Phase 1–2 systems advisory | $150 per deal closed | Pre-split pool (before Jason/Carlos split is calculated) |
| Phase 3 AI system build-out | Fixed fee or equity stake — agreed in writing before Phase 3 launch | Separate written agreement |
| Ongoing maintenance (Phase 3+) | $500–$1,000/mo retainer | Funded from Carlos service retainer revenue |

### Pre-Split Pool Formula — Worked Example

```
Assignment fee collected:           $10,000
Less: Gil's systems fee ($150):     -$150
Less: Evie's per-deal fee ($150):   -$150
                                    ───────
Net pool for Jason/Carlos split:    $9,700

Jason's share (60%):                $5,820
Carlos's share (40%):               $3,880
```

> Third-party buyer deals use the 85/15 split on the same net pool, after the same pre-deductions.

---

## Financial Projection — Path from Zero to $25K+/mo

| Month | Phase | Deals/Mo | Gross Fees | System Cost |
|-------|-------|---------|-----------|-------------|
| Month 1 | Phase 0–1 | 0–1 | $0–$10K | $293–$341 |
| Month 2 | Phase 1 | 1–3 | $5K–$30K | $293–$341 |
| Month 3 | Phase 1–2 | 2–4 | $10K–$40K | $1,149–$1,649 |
| Month 4 | Phase 2–3 | 4–5 | $20K–$50K | $2,500–$4,000 |
| **Month 5–6** | **Phase 3** | **5–6** | **$25K–$100K** | $2,500–$4,000 |

*Fee splits and compensation per the partnership agreement apply. Gross fees above are before splits.*

---

## Recommendations & Immediate Next Steps

### This Week (Phase 0)
- All three parties sign the Joint Venture Agreement
- Carlos provides written deal criteria (Section 3 of agreement) — single most important prerequisite
- Jason registers on all free platforms and begins building the buyer list
- Gil confirms Evie's Phase 1 configuration is ready for buyer-side operations
- One-time legal consult on state assignment laws — funded by Carlos per the agreement

### Month 1–2 (Phase 1)
- Jason and team dial manually — 150–200 calls/day is the target
- First qualified lead goes to Carlos for a same-day offer — test the pipeline
- Evie stays on standby — earns $150 when the first deal closes
- No AI system spend until at least one deal closes

### Month 3–4 (Phase 2)
- Use deal fees to upgrade to BatchData and add DNC scrubbing
- Evie comes on part-time — base $250/mo + $150/deal, posting and buyer management only
- Gil begins Phase 3 architecture prep — vendor contracts, compliance counsel, 10DLC registration

### Month 5–6 (Phase 3)
- Full AI calling system deployed on proven campaigns with counsel sign-off
- Evie goes full-time — $800–$1,200/mo base + $200/deal
- Carlos converts from joint venture partner to paying service client
- Begin identifying Client #2 and Client #3 for the service offering

> **THE GATE THAT UNLOCKS EVERYTHING: FIRST TWO DEALS. GET THOSE CLOSED. EVERYTHING ELSE FOLLOWS.**

---

## Closing Note

The reason Carlos has been burned by other wholesalers is that those operators sold him a result they couldn't deliver, took his money, and disappeared when the pipeline ran dry. The reason this operation is different is the foundation Gil built — a compliance-first, data-driven system that actually produces qualified, motivated seller leads rather than recycled junk.

The playbook above is conservative sequencing. Every gate is designed to prevent the operation from spending money it doesn't have on infrastructure it isn't ready for. If the team clears each gate cleanly, the target of 5–6 deals/month within 6 months is achievable without heroics.

The single biggest risk is not the technology, the compliance, or the market. It is the temptation to skip Phase 1 and go straight to the system. Don't do it. Close the deals first.

---

*Prepared by: Strategic Planning | March 2026 | Confidential — Jason · Carlos · Gil Lopez · Evie*
