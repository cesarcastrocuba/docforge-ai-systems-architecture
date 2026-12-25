---
title: "Incident Postmortem: The Chicken in the Cake"
subtitle: "How a correct rule answered somebody else's question"
doc_type: "postmortem"
incident_id: "AII-2026-19"
service: "Store assistant"
severity: "sev3"
status: "final"
authors:
  - "Architect of the store assistant"
  - "Food safety specialist"
  - "Head of store operations"
date: "2027-01-15"
started: "2026-11-23T09:12:00+01:00"
detected: "2026-12-22T10:20:00+01:00"
mitigated: "2026-12-22T16:30:00+01:00"
resolved: "2027-01-11T06:00:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Architect of the store assistant"
  reviewers:
    - "Store manager who reported the answer"
    - "Evaluation lead"
    - "Data protection officer"
    - "Works council"
  approvers:
    - "Enterprise AI architect"
  history:
    - version: "1.0.0"
      date: "2027-01-15"
      author: "Architect of the store assistant"
      changes: "Final version after the review of 13 January 2027"
---

# Summary {#sec-summary}

On 21 December 2026, an employee held a tray of cream cakes and asked the store assistant: "How long may I keep it out?" The answer was: "Up to four hours, provided the core temperature was reached." This is the rule for grilled chicken. A colleague had asked about chicken on the same device 35 minutes earlier, and the assistant had completed the word "it" from the conversation [@fsk-handbook-7-6].

**Nothing had failed.** The record was right, the citation was right, and the model did what it was told. For the system, it was one conversation. For the store, it was two people [@fsk-handbook-7-6].

In four weeks, an estimated 190 answers belonged to an earlier subject, in most cases probably to a colleague's question [@fsk-handbook-7-6]. We know of no harm to health. The reported answer and those of 21 and 22 December are not in this number, since the evaluation ends on 20 December.

<!-- postmortem-metrics -->

The recorded start is not when the problem began. It is the first case that our traces still show, because we delete them after 30 days. The design had this gap from the first day of the pilot, 6 July 2026.

<!-- standards -->

This review names roles and never people. It does not ask who held the device, and we could not find out.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Follow-up questions in four weeks | About 75,000 of 250,000 questions |
| With more than ten minutes and a new subject in between | 1,725, or 2.3% |
| Answered on an earlier, wrong subject | About 190; between 140 and 260 |
| Of these, on food safety | At least 28, counted and not estimated |
| Less strict than the correct rule | 4 |
| Known harm | None |

: Impact from 23 November to 20 December 2026; share and estimate from the handbook [@fsk-handbook-7-6], the rest assumed [@fsk-assumptions] {#tbl-impact}

**How we arrived at 190.** A script found the follow-up questions with a gap of more than ten minutes. The large model marked those with a new subject. Two people read 300 of the 1,725 with the complete context, and 33 had received an answer on the earlier subject. That is 11%, and 11% of 1,725 is 190. We read all 196 suspicious questions on food safety, since an estimate was not enough there [@fsk-assumptions].

**What we saw and what we concluded.** The traces show a wrong subject. That a second person asked is our inference, since the traces contain no person. One employee who returns after a break with a new question looks the same, and receives the same wrong answer. The number can therefore err in both directions. It includes employees who returned after a break. It misses a quick change of hands after two minutes. It also misses most questions that name no product, like the reported one, because no trace can show what the person meant.

**The four answers.** We called the four stores on 23 December. In three, the goods had been thrown away or cooled in time, as the employees remembered it. In the fourth, nobody could remember, and the goods had long been sold. No customer had complained by 15 January [@fsk-assumptions]. We cannot say more than that.

In our scheme for AI incidents, this is class 2, "limited", which corresponds to severity 3 on the cover. On 23 December, after the calls, the specialist argued for class 3 because of the fourth store. We kept class 2, because no systematic harm was found, and we did one thing that belongs to class 3: the AI governance board was informed on the same day.

# Contributing Factors {#sec-contributing_factors}

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| Shared devices | Six per store, up to 14 people a day | It stood in the brief as a reason for having no personal log, and nobody connected it with the history |
| Signing off | Employees sign in to the store account at the start of a shift and hand the device over without signing off | Known to every store manager, and to nobody in the team |
| End of a conversation | Sign-off, or eight hours without a question | Eight hours were the default of the component that we use |
| Evaluation | 72 cases with follow-up questions | The first question came from notes on telephone calls; the second was added at a desk by one person |
| Data catalogue | "Conversation history: until the conversation ends" | Reviewed twice, and nobody asked what ends it |
| Weekly sample | Two people read 40 answers, and the specialist reads those on food safety | The form shows question, answer and source. The earlier questions were not on it |
| Reports from stores | Three reports of "this is wrong" since October with the same pattern | Each was closed as a single wrong answer |

: Factors and the information available [@fsk-handbook-7-6] [@fsk-assumptions] {#tbl-factors}

The first line hurts most. We had protected employees from being recognized. The same protection hid from us that there were two of them.

# Root Causes {#sec-root_causes}

**The budget fixed how much history the assistant may keep. It had not said whose** [@fsk-handbook-7-6]. Two questions and answers, at most 800 tokens, owner: the application. Every property had been specified but the one that mattered.

```diagram
type: sequence
id: fig-handover
title: "One conversation, two people"
alt: "At 13:35 the first employee asks the assistant service about grilled chicken and receives the rule for grilled chicken. The device is handed over on a charging station without signing off. At 14:10 the second employee asks how long it may be kept out. The service adds the history, searches for grilled chicken and answers with four hours and the core temperature."
participants:
  - {id: a, kind: person, label: "Employee 1"}
  - {id: b, kind: person, label: "Employee 2"}
  - {id: app, kind: container, label: "Shared device"}
  - {id: svc, kind: container, label: "Assistant service"}
messages:
  - {from: a, to: app, label: "13:35 Grilled chicken?"}
  - {from: app, to: svc, label: "Question"}
  - {from: svc, to: app, label: "Four hours, if heated", kind: reply}
  - {from: a, to: b, label: "Device, not signed off"}
  - {from: b, to: app, label: "14:10 How long may I keep it out?"}
  - {from: app, to: svc, label: "Question, history"}
  - {from: svc, to: app, label: "Rule for chicken", kind: reply}
```

**Why did no check stop it?** The answer check compares the text with the record, and both spoke about chicken. The citation check asks whether the record was in the context, and it was. All our controls protect the way from the record to the answer. This error lay before it, between the person and the question.

The screen did show the truth. The architecture document promises that the approved record appears at once, before the explanation, and it did: "Grilled chicken, holding time at the counter: at most four hours." We had counted on this line as a barrier. A person with a tray in their hands reads the number, and a record that is always right is soon read by nobody.

# Trigger {#sec-trigger}

A change of shift, a charging station and a short word. In the weeks before Christmas, stores have more temporary staff, and devices change hands more often. No release and no change of configuration preceded the event.

# Resolution {#sec-resolution}

| Option on 22 December | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Close food safety | Certain for the dangerous topic | 990 questions a day go to the telephone in the week before Christmas; the other topics keep the error | Rejected |
| Switch off the history | Works for all topics, by configuration | Every real follow-up question fails or must be repeated | Chosen |
| Remind employees to sign off | No change to the system | Asks 7,200 people to correct a design | Rejected |

: Options for the first day [@fsk-assumptions] {#tbl-options}

For 20 days, the assistant had no memory. The share of refusals rose from 6% to 13%, and the regional offices received about 40 more calls a day [@fsk-assumptions]. Most employees simply repeated their question in full. That was the price of a certain solution during a freeze of releases.

Release 1.4 replaced it on 11 January with three rules [@fsk-handbook-7-6]:

1. **The history ends after four minutes without a question.** In the extract, 94% of the real follow-up questions came within four minutes [@fsk-assumptions].
2. **A follow-up question is recognized only if the topic matches.** The completed question is displayed: "You are asking about grilled chicken."
3. **A food question must name the product**, or the assistant asks.

**Why the third rule?** Chicken and cakes share a topic. The second rule would have let our own case pass, if it had happened within four minutes. In the test with 40 cases of two people, the first two rules stopped 36. Three of the four others were food questions, and the third rule stopped those. The last one is visible on the screen, and that is all we can offer [@fsk-assumptions].

# Detection {#sec-detection}

A store manager noticed an odd word. "Core temperature" does not belong to a cake. If the answer had been "four hours" and nothing more, nobody would have called.

We had two chances before. Three reports with the same pattern had arrived since October, from three regions, and each was answered politely and alone. And the works council had asked in June whether traces of two people could be mixed up. We answered with a sentence about data protection. **It was the right question, and we heard only half of it** [@fsk-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The context of the answer could be rebuilt from its trace within two hours.
- The specialist had the right to close the topic. The better solution was therefore found within the same meeting.
- The works council agreed to a longer retention within a day, because the purpose, the end and the person who deletes were named.

## What went wrong {#sec-went_wrong}

- We tested conversations and never a handover.
- We read "until the conversation ends" twice and took it for a rule.
- We treated an answer as wrong or right. This one was right, for someone else.

## Where we got lucky {#sec-got_lucky}

- The answer contained a word that did not fit.
- The employee knew better. The assistant had been introduced for those who do not.
- The store manager called on the next morning. After 30 days, the trace would have been gone, and with it the explanation.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Trace extract from 23 November to 20 December 2026, deleted on 29 January 2027 at the latest.
- Architecture document of the store assistant, version 1.1, and data architecture for food safety, version 1.1.
- Forty evaluation cases with two people and one device, written with employees of three stores.

**One question remains open.** Four other assistants of the group keep a history. Two of them run on personal devices, one belongs to a customer's session, and one is used at a counter by whoever stands there [@fsk-assumptions]. For the last one, we did not wait: its history has been switched off since 23 December (FS-11).
