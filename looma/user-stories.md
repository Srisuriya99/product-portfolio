# Looma Lite: user stories for the Insight Summary

**Core metrics (version 1):** ROAS, add-to-cart rate, CTR, and the funnel.
**Data sources (version 1):** Shopify and Meta Ads.
**Change** always means relative % change: (this week − last week) ÷ last week.

---

## Story 1: Performance table

**As an** e-commerce founder with a small team, **I want** to see last week's ROAS, add-to-cart rate and CTR with their changes, **so that** I can decide where to put this week's ad budget.

**Acceptance criteria**
1. **Normal Monday.** Given the founder has connected Shopify and Meta Ads, when the Monday summary is generated, then the performance table shows ROAS, add-to-cart rate and CTR for last week, each with the percentage change versus the week before, a text label ("up 12%" or "down 8%") and an arrow.
2. **Week 1.** Given this is the founder's first summary, when it is generated, then the table shows last week's numbers as a baseline with no percentage change, and a one-line note says comparisons start next week.
3. **Disconnected source.** Given Meta Ads is disconnected, when the summary is generated, then the rows that depend on Meta Ads (CTR and ROAS) show "no data", the Shopify rows still show, and a note at the top names Meta Ads as disconnected and links to reconnect it.
4. **Readable without color.** Given the table is shown, when a founder reads any row, then the change is shown as text and an arrow, so no information depends on color alone.

---

## Story 2: Last week's target vs. result

**As an** e-commerce founder with a small team, **I want** to see last week's target next to the result it produced, **so that** I can decide whether to keep, raise or change this week's target.

**Acceptance criteria**
1. **Target met.** Given last week's target was reached, when the summary is generated, then section 2 shows the target, the result, and the status "Target achieved".
2. **Target missed.** Given the result fell short of the target, when the summary is generated, then section 2 shows the target, the result, the gap (for example, "0.3 points below target"), and the status "Target missed".
3. **Exactly on target.** Given the result equals the target, when the summary is generated, then the status is "Target achieved". Equal counts as met.
4. **Disconnected source.** Given the source for the target's metric is disconnected, when the summary is generated, then that target shows "no data" with a link to reconnect, and targets from working sources still show their status.

---

## Story 3: Needs attention (red flags and watch items)

**As an** e-commerce founder with a small team, **I want** to see which metrics dropped sharply, split into red flags and watch items, **so that** I can decide which problem to fix first this week.

**Acceptance criteria**
1. **Red flag.** Given ROAS, CTR or add-to-cart rate dropped more than 20% versus the week before, when the summary is generated, then it appears under "Red flags" with the metric name, the percentage change and the values, for example "Add-to-cart rate: down 24% (5.0% → 3.8%)".
2. **Watch item.** Given one of those metrics dropped from 10% to 20% (both ends included), when the summary is generated, then it appears under "Watch" with the same details, for example "Add-to-cart rate: down 12% (5.0% → 4.4%)".
3. **Readable without color.** Given there are red flags and watch items, when they are displayed, then each group has a text subheading ("Red flags", "Watch") and each bullet carries the same text label, in addition to its color.

*Thresholds (20% and 10%) are starting values to test with beta data. A volatile metric like ROAS may need a wider band than CTR.*

---

## Story 4: Suggested target for next week

**As an** e-commerce founder with a small team, **I want** one clear target for the coming week, **so that** I know the one thing to focus on this week.

**Acceptance criteria**
1. **Red flag exists.** Given at least one red flag, when the summary is generated, then section 4 shows one target for the metric with the largest relative drop, in the form "Add-to-cart rate: 4.4% this week (now 3.8%, last week 5.0%)", which is half of the drop recovered.
2. **No red flag, but a missed target.** Given no red flags and at least one missed target, when the summary is generated, then the target is for the missed-target metric with the largest relative shortfall.
3. **Watch items only.** Given no red flags and no missed targets, and at least one watch item, when the summary is generated, then the target is for the watch item with the largest relative drop.
4. **Nothing flagged.** Given no red flags, no missed targets and no watch items, when the summary is generated, then section 4 shows a target to keep each core metric at or above last week's value.
5. **Week 1.** Given this is the first summary, when it is generated, then section 4 requires the founder to choose one of the three core metrics (ROAS, add-to-cart rate, CTR) to focus on this week. The choice cannot be skipped, and it becomes the first target.

---

## Story 5: Funnel view

**As an** e-commerce founder with a small team, **I want** to see how many visitors reach each step of the customer journey, **so that** I know which step is losing the most people.

**Acceptance criteria**
1. **Normal case.** Given the founder has connected Shopify, when the summary is generated, then the funnel shows the count at each step (sessions, add to cart, checkout started, purchase) and the percentage that continued from the previous step.
2. **Biggest drop-off.** Given the funnel is shown, when one step has the lowest continue rate, then that step carries the text label "Biggest drop-off".
3. **Missing step.** Given a step's data is not available (for example, checkout events are not tracked), when the funnel is generated, then that step shows "no data" and the remaining steps still show.

---

## Story 6: Report a wrong figure

**As an** e-commerce founder with a small team, **I want** to flag a number in the summary that looks wrong, **so that** I don't make a budget decision on bad data and the team can fix it.

**Acceptance criteria**
1. **Flagging.** Given a founder is reading the summary, when they click "Report a problem" next to any figure, then a short form captures the metric, the week and an optional note, and shows a confirmation message.
2. **Counted for the guardrail.** Given a founder has flagged a figure, when the flag is saved, then it is logged with the summary, the metric and the time, and counted toward the accuracy guardrail in the PRD.
3. **Correction.** Given a flagged figure is confirmed wrong, when the team corrects it, then the founder receives a corrected summary within 24 hours.

---

## Out of scope for version 1 (backlog)

- Google Ads integration
- Onboarding flow (welcome message, business details, document upload)
- Escalating warnings for red flags that repeat for several weeks
- Industry benchmark comparisons (needs a trusted source, to avoid wrong figures)
- More metrics beyond ROAS, add-to-cart rate, CTR and the funnel
