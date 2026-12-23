# Looma Lite PRD: Insight Summary

**Note:** This is new product work for my portfolio. It is based on the discovery I did while building Looma, but it was written afterwards and is separate from what the Looma team shipped.

## 1. User

**Primary user:** an e-commerce founder with a team of 1-10 people who spends about 5 hours a week on marketing.
**When they need it:** Monday morning, before deciding where to put that week's ad budget.
**What they do today:** pay a part-time freelancer (a graphic designer or Meta ads manager) to analyze results, or check Shopify and Meta Ads dashboards themselves, which costs the hours they don't have.

## 2. Problem

- **Pain:** founders pay for marketing work but can't tell what's working, so they can't decide what to keep, change or stop.
- **Evidence:** founders I interviewed and our beta users told me freelance designers and Meta ads managers cost about $20/hour, and after several weeks of work their conversion rate was flat or did not improve.
- **Cost:** about 16 hours per week × $20/hour = about $320 a week, spent with no clear signal of what is working.
- **Framing:** the problem is *not knowing why* results are flat. It is not "freelancers don't work."

## 3. Solution: the weekly summary (version 1)

A summary Looma sends every Monday, built from the store's Shopify and Meta Ads data.

1. **Performance table:** what went up, stayed the same or went down last week, for these core metrics: ROAS, add-to-cart rate, click-through rate (CTR), and a funnel showing the drop-off at each step of the customer journey. Each row shows a text label such as "up 12%" or "down 8%" as well as a green or red arrow, so it is readable without color.
2. **Last week's target vs. this week's result:** whether last week's target was met. This closes the loop: set a target, see the result, set the next one.
3. **Needs attention:** red flags (clearly wrong, fix now) and watch items (early warning signs).
4. **One suggested target for next week** (minimal version). It feeds section 2 the following Monday. Example shape: "raise add-to-cart rate by 0.5 points."

## 4. Success metrics

- **Primary metric:** weekly returning users, meaning beta users who open the summary each week.
  **Target:** all 5 current beta users open it every week for 12 weeks, which is 60 opens in total (5 users × 12 weeks).
- **Secondary metric:** interactions with Looma AI while reading the summary (for example, asking a follow-up question). **Target: set as a per-user, per-week number once the first weeks of beta data give a baseline.**
- **Guardrail:** summary accuracy. The number of founders who report a wrong figure in a summary, and the number of founders who stop opening it. A wrong number in an AI summary destroys trust faster than anything else. **Limit: set from the same beta baseline.**

## 5. Edge cases

- **Week 1:** there are no last-week targets yet. Decision: show the performance table as a baseline, hide section 2, and explain in one line that comparisons start next week. Section 4 asks the founder to choose one core metric to focus on, and that choice becomes the first target. This gives the founder value on day one instead of making them wait.
- **Color-blind readers:** handled with text labels in section 3, not color alone.
- **No ads data connected, or a broken connection:** still send the summary using the sources that work. Show one line at the top naming the missing source, with a link to reconnect it, and mark the affected rows "no data" instead of leaving them blank.
- **A very low-traffic week:** percentages can swing widely. Show the underlying counts next to the percentages.

## 6. Out of scope for version 1

- **Google Ads integration:** each integration is separate engineering work, and Shopify plus Meta Ads already cover the core loop. Consequence: version 1 cannot flag Google Ads problems.
- **Multiple targets per week:** version 1 suggests one target, not a list. The one target is kept, because section 2 depends on it.
- **Onboarding flow:** a welcome message that explains the report, collects basic business context (business name, years active, target customers) and invites the founder to upload extra documents from ads or analytics dashboards. It is a separate feature, and some of the data, such as demographics, may be pulled automatically from Shopify and Meta Ads instead of asked.
- **More metrics:** start with ROAS, add-to-cart rate, CTR and the funnel, and add more once founders use the summary.

## 7. Open questions

- How accuracy errors will be detected and reported.
