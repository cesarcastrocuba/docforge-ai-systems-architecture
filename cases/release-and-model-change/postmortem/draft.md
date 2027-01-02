# Incident Postmortem: Sixty Days in the Wrong Country

*How a new version damaged the old one, and why the dashboard called it progress*

2028-06-23
<a id="sec-summary"></a>

# Summary

From 10 to 14 May 2028, the order assistant told customers in three countries that they had 60 days for a return. In their countries it is 30. In five days, 460 conversations received a wrong period [1].

**The version that said so was the old one.** We were introducing version 5 to 5% of requests. Its new index had been given the name that version 4 used as well. Version 4 looked for the country in the first line of each passage, and that line no longer existed. It took the first passage that fitted, usually the rule of the home market [1].

The dashboard showed the damage from the second day. Version 5 stood at 91% and version 4 at 82%. We read this as a success of version 5 and went to 25% a day early.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 4d 3h 20m |
| Time to mitigate | Detected → Mitigated | 9h 45m |
| Time to resolve | Mitigated → Resolved | 36d 21h 25m |
| Total duration | Started → Resolved | 41d 10h 30m |
| Impact duration | Started → Mitigated | 4d 13h 5m |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people, with one exception that the person agreed to: the employee who sent the screenshots is one of its authors.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact from 10 to 14 May 2028; 460, 170, 9,400 euros and shares from the handbook [1], the rest assumed [2]

| Measure | Value |
| :--- | :--- |
| Conversations in the five days | About 7,500 |
| With a wrong period for a return | 460, in three of nine countries |
| With another wrong rule, mostly delivery costs | 104 |
| Customers who sent goods back after the end of their period | 170 |
| Cost of accepting these returns | 9,400 euros |
| Correct answers of version 4 | 82%, after 91% in the week before |

**How we found the 460.** Each trace contains the passages that an answer used. A query for answers about periods in the three countries with a passage from another country found 471. Two people read all of them and removed eleven in which the assistant had corrected itself. A second query, for all other rules that differ between countries, found 104 [2].

**What we did for them.** The 170 late returns were accepted. The other customers received a message: the general period is 30 days, and for this order the promised 60 days hold. More goods can therefore come back until 13 July; the 170 and the 9,400 euros are the state of 23 June. The 104 received one as well, and 61 of them got back the difference in delivery costs, 540 euros in all [2]. We promised nobody more than their own statement: whoever had been told 60 days could rely on it. The legal department asked for this on 15 May, and it was the cheaper way too.

A single number hides one group. Some customers read 60 days in the second answer and 30 in the fifth, since requests and not customers had been distributed between the versions. They had done nothing wrong and had good reason to distrust both answers.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available [1] [2]

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| A name that can move | "customer-knowledge" pointed to the current index, and both versions read it | It had been convenient for two years |
| Test before the introduction | Version 5 with the new index, 93% | Nobody had tested version 4 with the new index, because nobody planned to run it so |
| Distribution by request | The gateway had a ready function | It comes from web pages, where each call stands alone |
| Dashboard | Two columns, version 5 and version 4 | No column for version 4 in the week before |
| Colour | The lower of the two values was printed in green | The colour stood for "version 5 is ahead" |
| Smaller countries | Three of nine have other periods | The test cases of the three contained four questions on periods, and all were run with the matching index |

The fourth line is the one that hurts. We had the number that would have told us. The week before stood in another report, one click away.

<a id="sec-root_causes"></a>

# Root Causes

**We released a part and believed that we had released a version.** An instruction and an index fit each other like a key and a lock [3]. Version 5 brought both. The introduction gave 5% of the requests the new instruction and all of them the new index.

<a id="fig-name"></a>

![Requests go through the gateway, 95 percent to version 4 and 5 percent to version 5. Both versions read the name customer-knowledge. Since the morning of 10 May, the name points to the new index without a country line. The old index with the country line is no longer read by anybody.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: One name, two versions, one index

**Why did no check stop it?** All gates examined version 5, and version 5 was in order. The comparison of two versions rests on a silent condition: that the old one stays what it was. Whoever shares an index, a quota or a cache between them breaks it [4].

**Why did we misread the figure?** We had expected version 5 to win. In the evaluation it had been two points ahead, 93% against 91%. On the second day it was nine points ahead. A result four times better than expected is a finding, and we ordered dinner. Version 5 had not improved: 91% was slightly less than in the evaluation [1].

**What the distribution did.** With 5% by request, 26% of all conversations with six turns meet both versions [4]. With 25% it is 82% [2]. From 12 May on, most longer conversations were therefore no longer evidence for either version.

<a id="sec-trigger"></a>

# Trigger

The new index was built in the night to 10 May, and at 07:30 the name was moved to it. This step was in the release plan. It had been done in the same way eleven times before, always for all customers at once [2]. This was the first time that two versions ran side by side.

<a id="sec-resolution"></a>

# Resolution

<a id="tbl-options"></a>**Table 4.** Options on the afternoon of 14 May [2]

| Option on 14 May | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Go to version 5 for everyone | It gave the right answer each time | Its good figure was mixed with version 4, and we had just learned that we could not read our figures | Rejected |
| Switch off answers on periods | Quick; right in the morning, when the cause was unknown | In the evening the cause was known, and the other wrong rules would remain | Rejected |
| Go back to version 4 with the old index | A state that had worked for months | The old index had been removed from the fast storage | Chosen |

Going back took 50 minutes, almost all of it for loading the old index [1]. In our plan, the way back was one line: "move the name back". It did not mention that the index has to be there.

**The second introduction** ran from 5 to 20 June. Version 5 came as a bundle with one number for model, instruction, index, tools and settings. Each customer stayed with one version. After 16 days, version 5 had 92% and version 4 had 91% [1]. We do not claim more from this than it holds: version 5 is not noticeably worse in production, and it is slightly better in the test cases.

<a id="sec-detection"></a>

# Detection

An employee in one of the smaller countries wrote on the morning of the fifth day. Several customers had been promised 60 days. We tested version 5, received the right answer and replied "cannot be reproduced". The employee sent three screenshots [1]. They showed version 4.

**Our reply was correct and worthless.** We had tested what we were thinking about. From the screenshots to the decision, it took seven hours, because every trace carried the number of the instruction and none carried that of the index [2].

The value itself could have reported the fault. On 11 May, after two days, 150 conversations of each version had been assessed. For version 4 this gave 82%, with a range of 75% to 87%. The 91% of the week before lies clearly outside [2].

<a id="sec-action_items"></a>

# Action Items

Five of the measures prevent or discover. The others repair, or carry the lesson to other systems.

<a id="tbl-postmortem-actions"></a>**Table 5.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| RL-01 · Release model, instruction, index, tools and settings as one bundle with one number; verified when the pipeline refuses a part that is addressed by a moving name | P0 · Prevent |
| RL-02 · Assign customers and not requests to a version for the whole introduction; verified with 200 test customers over three days | P0 · Prevent |
| RL-03 · Show the old version in the week before as a third column, and stop at a deviation of more than three points that chance does not explain; verified by a planted fault on 31 May | P0 · Detect |
| RL-04 · Test the old version in the new surroundings before each introduction; verified by repeating the fault of May in the test environment | P0 · Prevent |
| RL-05 · Keep the previous index in the fast storage for 30 days and practise the way back; verified by a return in under five minutes | P0 · Mitigate |
| RL-06 · Set up the acceptance of every late return under the promise (in force until 13 July), refund delivery costs to 61 customers and inform all others | P0 · Mitigate |
| RL-09 · Let the person on call switch off a topic within 15 minutes of a credible report, before the cause is known; verified in an exercise on 1 June | P0 · Mitigate |
| RL-07 · Look for names that can move in the other eleven AI uses; verified by a scan of all configurations | P1 · Process |
| RL-08 · Take the number of the bundle into cache keys, records of actions and the screen of customer service; verified with ten cases from each | P1 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 6.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| RL-01 | AI platform team | 2028-05-29 | Done | ORD-812 |
| RL-02 | AI platform team | 2028-06-02 | Done | ORD-813 |
| RL-03 | Release lead of the order assistant | 2028-06-02 | Done | ORD-814 |
| RL-04 | Evaluation lead | 2028-06-02 | Done | ORD-815 |
| RL-05 | AI platform team | 2028-06-02 | Done | ORD-816 |
| RL-06 | Heads of customer service | 2028-05-19 | Done | ORD-810 |
| RL-09 | Head of customer operations | 2028-06-02 | Done | ORD-819 |
| RL-07 | Enterprise AI architect | 2028-07-14 | Open | ORD-817 |
| RL-08 | Order services team | 2028-07-28 | Open | ORD-818 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The passages in the traces made a complete list of those affected possible. We did not have to estimate either number.
- The employee did not accept the first reply.
- The heads of customer service decided within a day that a promise of the assistant counts.

<a id="sec-went_wrong"></a>

## What went wrong

- We compared the new version with the old one and never the old one with itself.
- We increased the share on a Friday, a day early, because of a figure that we could not explain.
- We described the way back and had not practised it.
- We searched for the cause first and limited the damage afterwards. From the report at 10:50 to the return at 20:35, the assistant went on giving wrong periods. Nobody was allowed to switch off a topic on a suspicion. Now the person on call is.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The wrong period was longer than the right one. A shorter one would have cost customers their right, and hardly anybody would have written to us.
- The old index had been removed from the fast storage and not deleted. Deletion was planned for 24 May.
- It was May and not the week after Christmas.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 7.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -279:30 2028-04-28 16:00+02:00 | Version 5 passes the evaluation with 93% against 91% for version 4; each version is tested with its own index | Evaluation record |
| +0:00 07:30+02:00 | The name "customer-knowledge" is moved to the new index; version 5 receives 5% of the requests | Release record |
| +0:04 07:34+02:00 | First answer of version 4 with a wrong period in the traces | Trace |
| +33:30 2028-05-11 17:00+02:00 | The dashboard shows 91% for version 5 and 82% for version 4, with 150 assessed conversations each | Dashboard |
| +49:30 2028-05-12 09:00+02:00 | The share of version 5 is raised to 25%, a day earlier than planned; a voucher is ordered for the team's dinner | Release record |
| +99:20 2028-05-14 10:50+02:00 | An employee in customer service reports that several customers have been promised 60 days | Message to the team |
| +100:10 2028-05-14 11:40+02:00 | The team tests version 5 and replies "cannot be reproduced" | Message to the team |
| +101:00 2028-05-14 12:30+02:00 | The employee sends three screenshots | Message to the team |
| +107:50 2028-05-14 19:20+02:00 | The passages in the traces come from the new index although version 4 answered; the cause is found | Investigation note |
| +108:15 2028-05-14 19:45+02:00 | Decision to go back to version 4 with the old index | Release record |
| +109:05 2028-05-14 20:35+02:00 | The old index has been loaded and version 4 answers correctly again | Release record |
| +127:30 2028-05-15 15:00+02:00 | Heads of customer service and the legal department decide that the promised period counts | Minutes |
| +172:30 2028-05-17 12:00+02:00 | The lists of 460 and 104 conversations are complete; the customers receive a message on the same day | Investigation note |
| +294:30 2028-05-22 14:00+02:00 | Review with all teams involved, including the employee who had reported the answer | Minutes |
| +456:30 2028-05-29 08:00+02:00 | Bundles with one number are active; the number stands in each trace | Release record |
| +624:30 2028-06-05 08:00+02:00 | The second introduction of version 5 begins with 5% of the customers | Release record |
| +994:30 2028-06-20 18:00+02:00 | Version 5 answers all customers | Release record |

<a id="sec-supporting_information"></a>

# Supporting Information

- Lists of the 460 and the 104 conversations, with version, passage and country; kept until 14 May 2029 for questions from customers.
- Comparison of both versions from 10 to 14 May, marked as not usable.
- Release plan of version 5 before and after the change.

**One question remains open.** For these conversations we know what was said. For a single older answer, we could not say today which combination of parts had given it. Before 29 May, that number did not exist.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 20.6: Worked Example — Releasing a New Assistant Version*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch20-deployment-and-release-architecture.qmd
2. DocForge AI systems architecture examples (2026). *Better on average: illustrative assumptions (cases/release-and-model-change/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 20.2: Versioning Models, Prompts and Data*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch20-deployment-and-release-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 20.4: Shadow, Canary and Staged Release*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch20-deployment-and-release-architecture.qmd
