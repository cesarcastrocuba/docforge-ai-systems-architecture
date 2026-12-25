---
title: "Incident Postmortem: Sixty Days in the Wrong Country"
subtitle: "How a new version damaged the old one, and why the dashboard called it progress"
doc_type: "postmortem"
incident_id: "AII-2028-07"
service: "Order assistant"
severity: "sev2"
status: "final"
authors:
  - "Solution architect of customer service"
  - "Release lead of the order assistant"
  - "Employee in customer service who reported the answer"
date: "2028-06-23"
started: "2028-05-10T07:30:00+02:00"
detected: "2028-05-14T10:50:00+02:00"
mitigated: "2028-05-14T20:35:00+02:00"
resolved: "2028-06-20T18:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Solution architect of customer service"
  reviewers:
    - "AI platform team"
    - "Heads of customer service in the three countries"
    - "Legal department"
  approvers:
    - "Head of customer operations"
  history:
    - version: "1.0.0"
      date: "2028-06-23"
      author: "Solution architect of customer service"
      changes: "Final version after the review of 22 May and the end of the second introduction"
---

# Summary {#sec-summary}

From 10 to 14 May 2028, the order assistant told customers in three countries that they had 60 days for a return. In their countries it is 30. In five days, 460 conversations received a wrong period [@rel-handbook-20-6].

**The version that said so was the old one.** We were introducing version 5 to 5% of requests. Its new index had been given the name that version 4 used as well. Version 4 looked for the country in the first line of each passage, and that line no longer existed. It took the first passage that fitted, usually the rule of the home market [@rel-handbook-20-6].

The dashboard showed the damage from the second day. Version 5 stood at 91% and version 4 at 82%. We read this as a success of version 5 and went to 25% a day early.

<!-- postmortem-metrics -->

<!-- standards -->

This review names roles and never people, with one exception that the person agreed to: the employee who sent the screenshots is one of its authors.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Conversations in the five days | About 7,500 |
| With a wrong period for a return | 460, in three of nine countries |
| With another wrong rule, mostly delivery costs | 104 |
| Customers who sent goods back after the end of their period | 170 |
| Cost of accepting these returns | 9,400 euros |
| Correct answers of version 4 | 82%, after 91% in the week before |

: Impact from 10 to 14 May 2028; 460, 170, 9,400 euros and shares from the handbook [@rel-handbook-20-6], the rest assumed [@rel-assumptions] {#tbl-impact}

**How we found the 460.** Each trace contains the passages that an answer used. A query for answers about periods in the three countries with a passage from another country found 471. Two people read all of them and removed eleven in which the assistant had corrected itself. A second query, for all other rules that differ between countries, found 104 [@rel-assumptions].

**What we did for them.** The 170 late returns were accepted. The other customers received a message: the general period is 30 days, and for this order the promised 60 days hold. More goods can therefore come back until 13 July; the 170 and the 9,400 euros are the state of 23 June. The 104 received one as well, and 61 of them got back the difference in delivery costs, 540 euros in all [@rel-assumptions]. We promised nobody more than their own statement: whoever had been told 60 days could rely on it. The legal department asked for this on 15 May, and it was the cheaper way too.

A single number hides one group. Some customers read 60 days in the second answer and 30 in the fifth, since requests and not customers had been distributed between the versions. They had done nothing wrong and had good reason to distrust both answers.

# Contributing Factors {#sec-contributing_factors}

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| A name that can move | "customer-knowledge" pointed to the current index, and both versions read it | It had been convenient for two years |
| Test before the introduction | Version 5 with the new index, 93% | Nobody had tested version 4 with the new index, because nobody planned to run it so |
| Distribution by request | The gateway had a ready function | It comes from web pages, where each call stands alone |
| Dashboard | Two columns, version 5 and version 4 | No column for version 4 in the week before |
| Colour | The lower of the two values was printed in green | The colour stood for "version 5 is ahead" |
| Smaller countries | Three of nine have other periods | The test cases of the three contained four questions on periods, and all were run with the matching index |

: Factors and the information available [@rel-handbook-20-6] [@rel-assumptions] {#tbl-factors}

The fourth line is the one that hurts. We had the number that would have told us. The week before stood in another report, one click away.

# Root Causes {#sec-root_causes}

**We released a part and believed that we had released a version.** An instruction and an index fit each other like a key and a lock [@rel-handbook-20-2]. Version 5 brought both. The introduction gave 5% of the requests the new instruction and all of them the new index.

```diagram
type: dataflow
id: fig-name
orientation: portrait
title: "One name, two versions, one index"
alt: "Requests go through the gateway, 95 percent to version 4 and 5 percent to version 5. Both versions read the name customer-knowledge. Since the morning of 10 May, the name points to the new index without a country line. The old index with the country line is no longer read by anybody."
elements:
  - {id: req, kind: external, label: "Requests", at: [0, 1]}
  - {id: v4, kind: process, label: "Version 4: reads the first line", at: [1, 0]}
  - {id: v5, kind: process, label: "Version 5: reads a field", at: [1, 2]}
  - {id: name, kind: process, label: "Name customer-knowledge", at: [2, 1]}
  - {id: old, kind: store, label: "Old index, country in line 1", at: [3, 0]}
  - {id: new, kind: store, label: "New index, country in a field", at: [3, 2]}
relations:
  - {from: req, to: v4, label: "95%"}
  - {from: req, to: v5, label: "5%"}
  - {from: v4, to: name, label: "Search"}
  - {from: v5, to: name, label: "Search"}
  - {from: name, to: new, label: "Since 10 May"}
```

**Why did no check stop it?** All gates examined version 5, and version 5 was in order. The comparison of two versions rests on a silent condition: that the old one stays what it was. Whoever shares an index, a quota or a cache between them breaks it [@rel-handbook-20-4].

**Why did we misread the figure?** We had expected version 5 to win. In the evaluation it had been two points ahead, 93% against 91%. On the second day it was nine points ahead. A result four times better than expected is a finding, and we ordered dinner. Version 5 had not improved: 91% was slightly less than in the evaluation [@rel-handbook-20-6].

**What the distribution did.** With 5% by request, 26% of all conversations with six turns meet both versions [@rel-handbook-20-4]. With 25% it is 82% [@rel-assumptions]. From 12 May on, most longer conversations were therefore no longer evidence for either version.

# Trigger {#sec-trigger}

The new index was built in the night to 10 May, and at 07:30 the name was moved to it. This step was in the release plan. It had been done in the same way eleven times before, always for all customers at once [@rel-assumptions]. This was the first time that two versions ran side by side.

# Resolution {#sec-resolution}

| Option on 14 May | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Go to version 5 for everyone | It gave the right answer each time | Its good figure was mixed with version 4, and we had just learned that we could not read our figures | Rejected |
| Switch off answers on periods | Quick; right in the morning, when the cause was unknown | In the evening the cause was known, and the other wrong rules would remain | Rejected |
| Go back to version 4 with the old index | A state that had worked for months | The old index had been removed from the fast storage | Chosen |

: Options on the afternoon of 14 May [@rel-assumptions] {#tbl-options}

Going back took 50 minutes, almost all of it for loading the old index [@rel-handbook-20-6]. In our plan, the way back was one line: "move the name back". It did not mention that the index has to be there.

**The second introduction** ran from 5 to 20 June. Version 5 came as a bundle with one number for model, instruction, index, tools and settings. Each customer stayed with one version. After 16 days, version 5 had 92% and version 4 had 91% [@rel-handbook-20-6]. We do not claim more from this than it holds: version 5 is not noticeably worse in production, and it is slightly better in the test cases.

# Detection {#sec-detection}

An employee in one of the smaller countries wrote on the morning of the fifth day. Several customers had been promised 60 days. We tested version 5, received the right answer and replied "cannot be reproduced". The employee sent three screenshots [@rel-handbook-20-6]. They showed version 4.

**Our reply was correct and worthless.** We had tested what we were thinking about. From the screenshots to the decision, it took seven hours, because every trace carried the number of the instruction and none carried that of the index [@rel-assumptions].

The value itself could have reported the fault. On 11 May, after two days, 150 conversations of each version had been assessed. For version 4 this gave 82%, with a range of 75% to 87%. The 91% of the week before lies clearly outside [@rel-assumptions].

# Action Items {#sec-action_items}

Five of the measures prevent or discover. The others repair, or carry the lesson to other systems.

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The passages in the traces made a complete list of those affected possible. We did not have to estimate either number.
- The employee did not accept the first reply.
- The heads of customer service decided within a day that a promise of the assistant counts.

## What went wrong {#sec-went_wrong}

- We compared the new version with the old one and never the old one with itself.
- We increased the share on a Friday, a day early, because of a figure that we could not explain.
- We described the way back and had not practised it.
- We searched for the cause first and limited the damage afterwards. From the report at 10:50 to the return at 20:35, the assistant went on giving wrong periods. Nobody was allowed to switch off a topic on a suspicion. Now the person on call is.

## Where we got lucky {#sec-got_lucky}

- The wrong period was longer than the right one. A shorter one would have cost customers their right, and hardly anybody would have written to us.
- The old index had been removed from the fast storage and not deleted. Deletion was planned for 24 May.
- It was May and not the week after Christmas.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Lists of the 460 and the 104 conversations, with version, passage and country; kept until 14 May 2029 for questions from customers.
- Comparison of both versions from 10 to 14 May, marked as not usable.
- Release plan of version 5 before and after the change.

**One question remains open.** For these conversations we know what was said. For a single older answer, we could not say today which combination of parts had given it. Before 29 May, that number did not exist.
