# Amazon OA Questions: What the 90-Minute Test Actually Asks, Real Question Examples, and How to Prepare So You Don't Burn Your One Shot (Prep Plans and Pricing Compared)

Amazon's own hiring page settles most of the confusion around its online assessment. For SDE II candidates, the OA is a 90-minute coding challenge with 2 questions, plus roughly 15 minutes of system design and about 10 minutes of work-style questions. You get a unique link after applying or from your recruiter, you have 7 days to finish, you hear back within 2 days, and if you don't pass, you're asked to practice and re-apply in 6 months. That last number is the real stake here: a failed OA costs you half a year.

The messier question is what the coding problems actually look like. Popular forum posts stacked with LeetCode classics ("Number of Islands appears in 43% of OAs") clash with both the official page and the question banks that log real OA reports, which consistently show long, scenario-wrapped simulation and greedy problems instead. This article walks through the official format, three real question examples, that evidence conflict, and a comparison of prep options, including AlgoMonster's plans and what they currently cost.

> **Quick take:** Most candidates fail the Amazon OA on pattern recognition and implementation speed, not on knowledge volume. AlgoMonster's Pro plan (Yearly, listed around **$99/year** when last checked, shown at a 50% discount with no stated end date) covers the pattern templates, decision flowchart, and company question banks in one subscription. There is no monthly plan, so if you're unsure, start with the free lessons first. 👉 [See AlgoMonster's current plan prices](https://algo.monster/subscribe?fpr=li69)

## What Amazon officially says about its OA

These numbers come straight from Amazon's SDE II prep page on its hiring site, so they're the baseline every other claim should be checked against:

- **Coding challenge: 90 minutes, 2 questions.** This is the only timed section. You write syntactically correct code in the HackerRank environment. No pseudocode allowed.
- **System design: about 15 minutes.**
- **Work styles: about 10 minutes.**
- **Optional feedback survey: about 1 minute.** Amazon recommends reserving 2 hours total.

The timeline around the test is fixed too: complete within 7 days of receiving the link, get a pass/fail decision within 2 days, and if the answer is no, come back in 6 months.

One detail candidates often miss: Amazon explicitly publishes a list of potential coding topics on that prep page, with the note that its coding challenge is "NOT meant to be a mystery." The actual questions dig deep into a couple of those areas. If you're guessing at topics based on Reddit threads while the official list sits unread, you're prepping backwards. Amazon also frames the OA as two-way matchmaking, an chance to see you as "a holistic engineer," which is why the work-style section exists even though the coding block eats most of your prep time.

## What the real questions look like

A Reddit poster who collected 40+ Amazon OA questions (the post itself was later removed by moderators, so treat it as anecdote rather than gospel) shared three full examples, and they're worth reading carefully because the style is unmistakable:

1. **Disk block writes.** You manage n disk blocks, each writable up to `maximumCycles` times. Every write goes to the block with the fewest remaining cycles; ties go to the smallest id. After writing, decrement that block's counter. Return -1 once everything is full. The task: output the id written on each operation.
2. **Load balancing.** `numServers` servers all start at 0 requests. In the i-th second, a request must go to the server with the minimum request count among the first `requests[i]` servers, ties to the smallest id. Output the assigned server id per request.
3. **Cluster throughput.** Given a `hostThroughput` array, form clusters of exactly three distinct servers. A cluster's throughput is the median of its three values, each server belongs to at most one cluster, and you maximize the sum of medians.

Notice the shape: a long story, precise tie-breaking rules, and a requirement to simulate the process correctly every step. The underlying patterns are heaps/priority queues, sorting, and greedy selection. Nothing here resembles a linked-list reversal.

The question banks that track OA reports month by month tell the same story. One site's log running through November 2026 lists recent Amazon OA questions like "Minimum Grid Inconvenience" (Hard), "Maximize Shipment Order by Sorting One Window" (Hard), "Fill One Exact-Length Binary Window" (Easy), "Task Scheduler" (Medium), and yes, a plain "Two Sum" (Easy) still shows up. Another tracker lists 60+ questions as of October 2026, including "Maximum Money in K Consecutive Bags" (Hard) and "Minimum Coverage Radius After Building One Fountain" (Hard). Across both, Medium dominates, Hard is the second-biggest bucket, and Easy questions are rare. The packaging is consistently Amazon-flavored: warehouses, parcels, S3 storage costs, souvenir shops.

## The "Number of Islands 43%" list, and why you shouldn't build your prep on it

A widely shared Reddit post claimed to have analyzed 300+ Amazon interviews from 2024–2025 and ranked 47 problems by "OA frequency": Number of Islands at 43%, LRU Cache at 41%, Merge Two Sorted Lists at 39%, and so on. It also claimed the OA is binary, meaning you must pass 100% of test cases with no partial credit, and that top performers finish both problems in 40–45 minutes.

There are two problems with treating that as OA fact. First, a self-identified AWS senior replied directly in the comments: Amazon does not ask linked list or tree questions in the OA, and the test sticks to a small set of patterns. Second, the original poster conceded the point, admitting that in India Amazon OAs are scenario-based problems that don't even appear on LeetCode, and that some roles and regions don't follow the list at all. The most plausible reading is that those frequency numbers blend phone screen and onsite data with OA reports and present the mixture as one pool. The official page and the question-bank records both point the same direction: expect scenario problems built on simulation, greedy, sorting, and heap patterns.

One claim from that post does matter and has no official contradiction: the reported all-or-nothing scoring, where a single failed edge case fails the whole assessment. Amazon doesn't publish its scoring rules, so file this under "candidate reports." But it's consistent with how expensive failing is. Combined with the 6-month cooldown, the conclusion is straightforward: you need to produce bug-free code on the first pass, from a problem statement that takes several minutes just to read. Pattern fluency beats grinding volume, because a scenario question you recognize in two minutes is one you can finish and self-test inside 45.

## Picking a prep tool for Amazon OA questions

The tools worth your time fall into two groups. Recent-question banks (Fastprep and AOneCode are the two most actively updated) log actual OA reports with difficulty labels, useful for a final week of practice on what's currently circulating. Pattern courses teach you the transferable skill: reading a long scenario, mapping it to a known shape, and writing clean code from a template. AlgoMonster is the best-known of the pattern-first courses, built by an ex-Googler around roughly 48 reusable templates, a flowchart that takes any problem to its pattern, and a curated set of about 300 problems instead of thousands of random ones. Pro subscribers also get company question banks, AI coding interview practice, an AI assistant that debugs submissions in context, and a Discord community. One long-form reviewer on Medium, who used the platform across a couple of years, recommends it for FAANG-style prep; a testimonial on AlgoMonster's own site describes landing an Amazon Alexa role and credits the course for a large part of it.

Here's the full plan lineup as currently shown on AlgoMonster's pricing page:

| Plan | What you get | Price & billing | Best for | Link |
| --- | --- | --- | --- | --- |
| Free | A sample of the pattern lessons, enough to judge the teaching style | $0, no card needed | Anyone deciding whether the text-and-template format works for them | [Try the free lessons first](https://algo.monster?fpr=li69) |
| Pro Yearly | Full Pro content: pattern templates, flowchart, 300 curated problems, company question banks, AI coding interviews, AI assistant, Foundation course, Low-Level Design, LLM Fundamentals, Agentic Workflows, Discord, plus free updates | About **$99/year** at last check (shown at 50% off; AlgoMonster's own pages have shown $119, and prices move with sales). Annual, auto-renews. No monthly option. | Most candidates on a prep deadline | [Check Pro Yearly pricing](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same Pro content and updates, one payment | Around **$459** at the most recent third-party check (March 2026); confirm the current figure on the pricing page | People who expect to interview again over several years | [See the Lifetime option](https://algo.monster/subscribe?fpr=li69) |

### What AlgoMonster doesn't cover

Be clear-eyed about the scope. The course is built around data structures, algorithms, and low-level design (object-oriented work), and Pro now adds LLM and agentic-workflow content. It does not replace a dedicated system design course for senior-level architecture rounds, so if you're past the OA and prepping onsite design interviews, plan a second resource. Specialized partner courses, such as quant SWE interview prep, are sold separately.

### The billing details worth knowing before you pay

This is the part most reviews skip, and it's where the friction lives. There is no monthly plan, so any paid access means paying for at least a year up front. The 50% discount is framed as a limited-time offer with no stated end date, and the price has genuinely moved: AlgoMonster's own pages have shown both $99 and $119 for the annual plan, and a March 2026 third-party breakdown listed Pro Yearly between $119 and $299 and Lifetime at $459, noting prices swing with seasonal sales. On the policy side, the Terms and Conditions page showed no refund, cancellation, or renewal section when checked in October 2026, and the pricing page says only "cancel or upgrade anytime." Forum users report yearly renewals they didn't expect; one got a refund by emailing the support address, another said the same address never replied. If you buy Pro Yearly, set a calendar reminder a week before renewal. If you expect to interview periodically over the next few years, the one-time Lifetime payment removes that risk entirely. 👉 [Check the current prices and what each plan includes](https://algo.monster/special-offer?fpr=li69)

## FAQ

**How long do I have to complete the Amazon OA?**
Seven days from when the link is sent, per Amazon's official page. Block out two hours in one sitting, since only the coding section is timed but you must submit all sections together.

**What happens if I fail the OA?**
You're notified within 2 days, and Amazon encourages you to practice and re-apply in 6 months. There's no partial credit pathway back within the same application.

**Is the OA really pass/fail with no partial credit?**
That's the report from candidates on forums, including the claim that Amazon tightened scoring in 2025 to 100% of test cases or nothing. Amazon doesn't officially publish scoring details, so treat it as strong rumor, but prepare as if one failed edge case ends it.

**Are there debugging questions?**
Forum reports sometimes mention a third debugging question added to the coding section. It's not on the official prep page, so expect variation by role and region.

**Do intern and new grad OAs work differently?**
The official prep page quoted here covers SDE II. Older question-bank records tag intern/new grad questions to a different assessment platform (SHL) than the experienced-hire HackerRank set, and non-SDE AWS roles like Solutions Architect have entirely separate 75–90 minute assessments with work simulations. Don't mix those materials up when you prep.

**Is AlgoMonster enough for the whole Amazon interview loop?**
For the OA's coding patterns, it covers the core need well. For onsite system design rounds, you'll want a dedicated architecture resource on top.

## The bottom line

Here's the decision rule. If you can read a scenario problem cold and name its pattern within a couple of minutes, and you reliably pass hidden test cases on the first submission, spend your money on a recent-question bank and mock OAs instead of a course. If long prompts scramble you, or you're comfortable in an IDE but freeze in a plain HackerRank editor, a pattern course is the higher-leverage spend, and AlgoMonster's flowchart-plus-templates approach maps directly onto the simulation, greedy, and heap questions that dominate OA reports. Either way, use the free plan before paying for a year, and if you do go Yearly, set that renewal reminder or just take Lifetime and stop thinking about it. 👉 [Start with AlgoMonster's free lessons](https://algo.monster?fpr=li69)
