# Looma AI: taking an idea from interviews to paying beta customers

**Role:** Co-Founder, product owner and marketing lead
**Timeline:** Feb 2025 to present
**Focus:** B2B SaaS for small e-commerce founders

Looma is an AI marketing tool for small Shopify and e-commerce founders. This repo is my product case study: the problem, how I validated it, how I decided what to build, and what I learned. The code was built by my technical co-founders, so this repo shows the product work, not the codebase.

## The problem

Small e-commerce founders spend a lot of time and money on tools and ads, but their marketing data is scattered across channels. They can't tell what's working, what to launch, or what to scale. They also spend a large share of their week creating images and videos by hand.

## What I did

**1. Customer discovery.** I interviewed 70+ founders and store owners across Melbourne, India, Hong Kong and the US to map their workflows and frustrations. The pivot from a simple image tool to a video and campaign suite came from what they said, not from our assumptions.

**2. Prioritization.** We narrowed to three pillars: product images, videos and ad campaigns. I used RICE to choose "automated video from a single image" as the headline feature for the beta, and to cut features that didn't serve validation.
> Note: I no longer have the original RICE scores. I'll add a re-scored version below, labeled as reconstructed.

**3. Working with engineers.** I was the link between the AI developers and the no-code builders, and we shipped an MVP in about 8 weeks.

**4. Early growth and beta.** I ran outreach through LinkedIn and niche e-commerce communities, which brought in our first 5 paying beta customers within the first three weeks of early testing.

## What we built

| Feature | What it does |
|---|---|
| Marketing insights dashboard | One view connecting Shopify and Meta Ads, turning metrics into plain-language advice |
| Automated weekly insights | AI summary of the week's wins and losses |
| Daily ROAS checks | Flags underperforming ad sets automatically |
| Multi-report parsing | Upload CSVs or PDFs from older systems and bring them into the same view |

**Tools:** Power BI, Jira, Trello, Claude, Next.js, Figma, Vercel, Supabase. Our approach for non-core infrastructure was "buy before build."

## Results (beta)

- 5 paying beta customers within three weeks of early testing.
- Faster content creation: we timed beta users doing their usual ad creation and report generation by hand, then compared it with Looma on the same tasks across various prompts. This was an informal test, not a controlled experiment.
- Early acquisition came through zero-spend outreach experiments.

## What I learned

- The pivot to image and video creation came from asking "why" in interviews. Starting from the biggest pain point made early paying customers possible.
- Moving from idea to paying beta needed strict scope control and an MVP-only mindset for the first 60 days.
- [Add one thing that didn't work, or one decision you'd make differently. Interviewers will ask.]

## What's next for Looma

TikTok and Klaviyo integrations, an "Ask Looma" natural-language interface for custom questions, and predictive suggestions for budget shifts.

---

## Looma Lite (new work, separate from the above)

Everything above is real work from the Looma startup. The files below are new product work I wrote afterwards, based on what I learned in customer discovery, to show how I write requirements:

- [PRD.md](PRD.md): one-page product requirements for an AI-written Monday summary for e-commerce founders (user, problem, evidence, solution, success metrics, edge cases, what I cut from version 1).
- [user-stories.md](user-stories.md): six user stories with acceptance criteria, including failure cases and edge cases.
- [jira-backlog.png](jira-backlog.png): the same stories as tickets on a Jira board, grouped under one epic, with out-of-scope items kept at the bottom of the backlog.

**Next:** a small test set for checking the AI summary's accuracy.
