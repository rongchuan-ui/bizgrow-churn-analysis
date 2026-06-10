# Project Write-Up: Diagnosing BizGrow's Q3 Churn Spike
**Team:** Quantum Six — Jingyi Chen, Ranxin Deng, Yiran Guo, Fangfei Li, Aaryan Magnani, Rongchuan Shi  
**Event:** Google Analytics Hackathon  
**Format:** 8-minute executive presentation + Q&A  
**Score:** 29/40 (Judge 1) | "Excellent" (Judge 2)

---

## 1. The Challenge

BizGrow, a fictional SaaS inventory platform for SMBs, experienced a sudden and severe churn spike: from 4% in Q2 to 12% in Q3. Three internal teams pointed fingers in different directions — Sales blamed a slow dashboard, Product blamed low-quality customer acquisition, and Customer Support said they were overwhelmed and ignored.

The COO's ask was deliberately constrained: **identify the single biggest leak, give one actionable recommendation, and convince me I'm right.**

The data came with intentional real-world flaws:
- SalesForce export: ~30% missing Industry values
- Usage logs: European server logs corrupted for all of September
- Support tickets: unstructured free-text requiring classification

---

## 2. Our Approach

### Step 1 — Define Churn Rigorously Before Analyzing It

Rather than accepting the stated 4%→12% numbers at face value, we first established a formal, consistent churn definition:

> **Churn Rate(Q) = contracts active at quarter start whose end date falls within that quarter / all contracts active at quarter start**

We validated this definition using a **reverse-validation approach**: applied it to Q2 and confirmed it reproduced the known 4% baseline. This step was non-trivial — different plausible definitions yielded materially different rates, and an incorrect definition would have invalidated all downstream analysis.

For the corrupted EU September logs, we flagged the data as unreliable for usage-based analysis in that period and excluded it, rather than imputing or silently ignoring it.

### Step 2 — Rule Out the Noise First

Before diving into what caused churn, we systematically ruled out the competing hypotheses:

**Is Sales the culprit?**  
We compared churn increases across acquisition channels (Inbound, Outbound, Partner, SelfServe) within each sales segment. Outbound — the channel Sales controls — consistently showed *lower* churn increases than Inbound and SelfServe across all segments. Sales was not the primary driver.

**Is it just ticket volume — the support team being overwhelmed?**  
We tested two hypotheses: (1) did churned users submit more tickets before churning? (2) were they more likely to contact support at all? Both answers were no — ticket volume was nearly identical between churned and retained users (17.54% vs 16.85% contact rate). Volume alone was not the lever.

### Step 3 — Find the 80/20 Driver

With the false leads eliminated, we dug into *how* support was handled, not just *whether* customers reached out.

**Root Cause 1: Urgent Ticket Handling Collapsed**

Segmenting by ticket priority revealed a stark signal:

| Priority | Q2 Churn | Q3 Churn | Δ Churn |
|---|---|---|---|
| High | 25.7% | 27.1% | +1.5% |
| Low | 29.0% | 29.1% | +0.1% |
| Medium | 28.1% | 28.0% | −0.1% |
| **Urgent** | **24.1%** | **30.8%** | **+6.7%** |

Urgent tickets drove a +6.7pp churn increase — more than 3× the next largest category. At the same time, support *performance* on urgent tickets deteriorated: first response time increased by 0.54 hours, resolution time by 0.94 hours, and the resolution rate dropped by 7.26 percentage points.

Drilling further:
- **By geography:** In Q2, Canada dominated urgent churn. In Q3, the hotspots shifted to **Netherlands and Germany** — a geographic concentration suggesting a localized support failure, not a systemic one.
- **By company size:** The 1000+ enterprise segment went from zero urgent churn in Q2 to one of the highest rates in Q3. The problem had begun migrating upmarket into high-value accounts — amplifying revenue risk significantly.

**Root Cause 2: Billing & Admin Issues Became Churn Triggers**

Across issue categories, billing and administrative tickets showed the largest churn increase (+2.18pp). Deep-diving into ticket text revealed two specific issues crossing the 30% churn threshold in Q3 (vs. none in Q2): inability to change billing email, and incorrect charges for extra users. These are high-friction, trust-eroding events that drive churn regardless of response speed.

However, this was a secondary cause — the delta was 3× smaller than the urgent ticket signal.

### Step 4 — Go Beyond Diagnosis: Build the Early Warning System

As a forward-looking deliverable, we built a **Churn Early Warning System** using a Random Forest classifier trained on usage, contract, and support features:

| Risk Tier | Customers | Avg. ARR | Login Decline | Primary Signal |
|---|---|---|---|---|
| Critical | 695 | $25K | −61.5% | Activity abandonment |
| High | 140 | $24K | −33.8% | Low engagement |
| Medium | 312 | $37K | −13.6% | Low exploration |
| Low | 1,853 | $41K | −2.9% | Healthy usage |

**$20.7M ARR identified as at-risk** across 835 customers, with an estimated **$6.2M recoverable** at a 30% intervention success rate. We also produced a concrete deliverable: a **Top 20 "Must-Call" list** for immediate sales and retention outreach.

---

## 3. The Recommendation

> **Prioritize a targeted improvement in Urgent ticket handling, with focused interventions in Germany and the Netherlands, and enhanced escalation protocols for large enterprise customers.**

Specific actions:
- Assign senior support agents exclusively to Urgent tickets
- Create a dedicated escalation queue for Germany and Netherlands
- Ensure local business-hour coverage in those markets
- Enforce stricter SLA targets for Urgent tickets (e.g., first response < 1 hour)
- Assign a named owner to Urgent tickets from 201–1000 and 1000+ enterprise accounts

---

## 4. Evaluation & Feedback

**Judge 1 (Jiaki) — Score: 29/40**

| Criteria | Score | Comment |
|---|---|---|
| Problem Scoping | 7/10 | — |
| Analytical Rigor | 7/10 | "Potential over-segmentation" |
| Business Logic | 8/10 | — |
| Storytelling & Communication | 7/10 | "Data dense slides" |

**Judge 2 (NY) — Qualitative**
- "Good voice project — **Excellent!**"
- "Better to start with a context slide, not straight into the problem"
- "**Very strong narrative / story telling**"
- "Love the labeling of insights (not just facts)"
- "Solid ability to be assertive in Q&A"

---

## 5. What Went Well

**Analytical structure was genuinely rigorous.** Rather than jumping to charts, we built a logical elimination chain — ruling out Sales, ruling out ticket volume, isolating ticket priority as the lever. This gave the narrative a "whodunit" momentum that landed well with judges.

**The churn definition slide was a differentiator.** Most teams likely skipped this step. Formalizing the metric mathematically and validating it against Q2 demonstrated analytical maturity that judges noticed under Problem Scoping.

**Labeling insights, not just showing data.** Judge 2 specifically called this out. Each analytical slide concluded with a named "Insight" statement that told the audience what to conclude — rather than leaving them to interpret tables on their own.

**The Early Warning System added forward-looking business value.** Moving from "here's what happened" to "here are the 835 customers you need to call this week, representing $20.7M ARR" turned a diagnostic exercise into an actionable business tool.

**Q&A performance was strong.** Judge 2 praised the team's assertiveness in defending conclusions under questioning — a skill that matters enormously in real executive contexts.

---

## 6. What Could Be Improved

**"Potential over-segmentation" (Judge 1, Analytical Rigor).** The analysis drilled down by priority × country × company size simultaneously. While each cut added signal, the combination may have appeared to the judge as chasing granularity for its own sake rather than simplifying to the clearest story. A tighter hierarchy — lead with urgent tickets, then add the geo/size layers as supporting evidence rather than parallel root causes — would have been cleaner.

**"Data dense slides" (Judge 1, Storytelling).** Several slides had multiple tables on them. For an 8-minute presentation to a COO persona, each slide should ideally carry one number and one conclusion. The tables that showed all four priority tiers, all four issue categories, and all the delta metrics simultaneously required the audience to do work we should have done for them.

**Missing a context slide (Judge 2).** The deck opened immediately with the churn definition rather than first establishing the business stakes ("$X ARR at risk, decisions made in the last two quarters, three conflicting theories"). A 60-second scene-setting slide before the framework would have primed the audience and made the diagnostic structure feel more necessary.

**The EU data handling deserved more explicit treatment.** We excluded corrupted September logs, but never explicitly showed the audience what we excluded and why. For Problem Scoping points, a single sentence on the slide quantifying the exclusion ("September EU logs: N rows excluded, representing X% of usage data") would have demonstrated more rigorous data hygiene.

---

## 7. Key Takeaways

1. **Define before you analyze.** The churn definition step felt like overhead but was the foundation everything else rested on. In real DS work, a misaligned metric definition invalidates months of work.

2. **Elimination is a form of analysis.** Showing that Sales was not the driver, and that ticket volume was not the driver, made the final finding more credible — not just by supporting the conclusion, but by actively ruling out the alternatives.

3. **Executives want one answer, not ten findings.** The COO prompt said this explicitly. Every slide that added a second root cause, a second geographic segment, or a second size breakdown added cognitive load. The art is knowing when to stop drilling and when to synthesize.

4. **Data storytelling is a technical skill.** The difference between a 7 and a 10 in Storytelling is not about making slides prettier — it's about the discipline to show one idea per slide, label conclusions explicitly, and structure the narrative so the recommendation feels inevitable by the time you reach it.

5. **Forward-looking deliverables are disproportionately valuable.** The Random Forest churn risk model and the "Top 20 Must-Call" list were not required by the prompt, but they transformed the presentation from an academic analysis into something a real business could act on immediately.
