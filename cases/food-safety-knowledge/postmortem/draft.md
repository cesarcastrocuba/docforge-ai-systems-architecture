# Incident Postmortem: The Chicken in the Cake

*How a correct rule answered somebody else's question*

2027-01-15
<a id="sec-summary"></a>

# Summary

On 21 December 2026, an employee held a tray of cream cakes and asked the store assistant: "How long may I keep it out?" The answer was: "Up to four hours, provided the core temperature was reached." This is the rule for grilled chicken. A colleague had asked about chicken on the same device 35 minutes earlier, and the assistant had completed the word "it" from the conversation [1].

**Nothing had failed.** The record was right, the citation was right, and the model did what it was told. For the system, it was one conversation. For the store, it was two people [1].

In four weeks, an estimated 190 answers belonged to an earlier subject, in most cases probably to a colleague's question [1]. We know of no harm to health. The reported answer and those of 21 and 22 December are not in this number, since the evaluation ends on 20 December.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 29d 1h 8m |
| Time to mitigate | Detected → Mitigated | 6h 10m |
| Time to resolve | Mitigated → Resolved | 19d 13h 30m |
| Total duration | Started → Resolved | 48d 20h 48m |
| Impact duration | Started → Mitigated | 29d 7h 18m |

The recorded start is not when the problem began. It is the first case that our traces still show, because we delete them after 30 days. The design had this gap from the first day of the pilot, 6 July 2026.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people. It does not ask who held the device, and we could not find out.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact from 23 November to 20 December 2026; share and estimate from the handbook [1], the rest assumed [2]

| Measure | Value |
| :--- | :--- |
| Follow-up questions in four weeks | About 75,000 of 250,000 questions |
| With more than ten minutes and a new subject in between | 1,725, or 2.3% |
| Answered on an earlier, wrong subject | About 190; between 140 and 260 |
| Of these, on food safety | At least 28, counted and not estimated |
| Less strict than the correct rule | 4 |
| Known harm | None |

**How we arrived at 190.** A script found the follow-up questions with a gap of more than ten minutes. The large model marked those with a new subject. Two people read 300 of the 1,725 with the complete context, and 33 had received an answer on the earlier subject. That is 11%, and 11% of 1,725 is 190. We read all 196 suspicious questions on food safety, since an estimate was not enough there [2].

**What we saw and what we concluded.** The traces show a wrong subject. That a second person asked is our inference, since the traces contain no person. One employee who returns after a break with a new question looks the same, and receives the same wrong answer. The number can therefore err in both directions. It includes employees who returned after a break. It misses a quick change of hands after two minutes. It also misses most questions that name no product, like the reported one, because no trace can show what the person meant.

**The four answers.** We called the four stores on 23 December. In three, the goods had been thrown away or cooled in time, as the employees remembered it. In the fourth, nobody could remember, and the goods had long been sold. No customer had complained by 15 January [2]. We cannot say more than that.

In our scheme for AI incidents, this is class 2, "limited", which corresponds to severity 3 on the cover. On 23 December, after the calls, the specialist argued for class 3 because of the fourth store. We kept class 2, because no systematic harm was found, and we did one thing that belongs to class 3: the AI governance board was informed on the same day.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available [1] [2]

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| Shared devices | Six per store, up to 14 people a day | It stood in the brief as a reason for having no personal log, and nobody connected it with the history |
| Signing off | Employees sign in to the store account at the start of a shift and hand the device over without signing off | Known to every store manager, and to nobody in the team |
| End of a conversation | Sign-off, or eight hours without a question | Eight hours were the default of the component that we use |
| Evaluation | 72 cases with follow-up questions | The first question came from notes on telephone calls; the second was added at a desk by one person |
| Data catalogue | "Conversation history: until the conversation ends" | Reviewed twice, and nobody asked what ends it |
| Weekly sample | Two people read 40 answers, and the specialist reads those on food safety | The form shows question, answer and source. The earlier questions were not on it |
| Reports from stores | Three reports of "this is wrong" since October with the same pattern | Each was closed as a single wrong answer |

The first line hurts most. We had protected employees from being recognized. The same protection hid from us that there were two of them.

<a id="sec-root_causes"></a>

# Root Causes

**The budget fixed how much history the assistant may keep. It had not said whose** [1]. Two questions and answers, at most 800 tokens, owner: the application. Every property had been specified but the one that mattered.

<a id="fig-handover"></a>

![At 13:35 the first employee asks the assistant service about grilled chicken and receives the rule for grilled chicken. The device is handed over on a charging station without signing off. At 14:10 the second employee asks how long it may be kept out. The service adds the history, searches for grilled chicken and answers with four hours and the core temperature.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: One conversation, two people

**Why did no check stop it?** The answer check compares the text with the record, and both spoke about chicken. The citation check asks whether the record was in the context, and it was. All our controls protect the way from the record to the answer. This error lay before it, between the person and the question.

The screen did show the truth. The architecture document promises that the approved record appears at once, before the explanation, and it did: "Grilled chicken, holding time at the counter: at most four hours." We had counted on this line as a barrier. A person with a tray in their hands reads the number, and a record that is always right is soon read by nobody.

<a id="sec-trigger"></a>

# Trigger

A change of shift, a charging station and a short word. In the weeks before Christmas, stores have more temporary staff, and devices change hands more often. No release and no change of configuration preceded the event.

<a id="sec-resolution"></a>

# Resolution

<a id="tbl-options"></a>**Table 4.** Options for the first day [2]

| Option on 22 December | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Close food safety | Certain for the dangerous topic | 990 questions a day go to the telephone in the week before Christmas; the other topics keep the error | Rejected |
| Switch off the history | Works for all topics, by configuration | Every real follow-up question fails or must be repeated | Chosen |
| Remind employees to sign off | No change to the system | Asks 7,200 people to correct a design | Rejected |

For 20 days, the assistant had no memory. The share of refusals rose from 6% to 13%, and the regional offices received about 40 more calls a day [2]. Most employees simply repeated their question in full. That was the price of a certain solution during a freeze of releases.

Release 1.4 replaced it on 11 January with three rules [1]:

1. **The history ends after four minutes without a question.** In the extract, 94% of the real follow-up questions came within four minutes [2].
2. **A follow-up question is recognized only if the topic matches.** The completed question is displayed: "You are asking about grilled chicken."
3. **A food question must name the product**, or the assistant asks.

**Why the third rule?** Chicken and cakes share a topic. The second rule would have let our own case pass, if it had happened within four minutes. In the test with 40 cases of two people, the first two rules stopped 36. Three of the four others were food questions, and the third rule stopped those. The last one is visible on the screen, and that is all we can offer [2].

<a id="sec-detection"></a>

# Detection

A store manager noticed an odd word. "Core temperature" does not belong to a cake. If the answer had been "four hours" and nothing more, nobody would have called.

We had two chances before. Three reports with the same pattern had arrived since October, from three regions, and each was answered politely and alone. And the works council had asked in June whether traces of two people could be mixed up. We answered with a sentence about data protection. **It was the right question, and we heard only half of it** [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 5.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| FS-01 · End the history after four minutes without a question; verified by a test with a clock on three devices | P0 · Prevent |
| FS-02 · Use the history only if the topic matches; verified with 40 new cases of two people on one device | P0 · Prevent |
| FS-03 · Require the product in every food question, or ask for it; verified with 30 food questions without a product | P0 · Prevent |
| FS-04 · Display the completed question above the answer; verified with employees in three stores | P0 · Detect |
| FS-11 · Switch off the history of the counter assistant until its end of a conversation has been designed; verified by two people asking in turn | P0 · Mitigate |
| FS-05 · Add the 40 cases of two people to the evaluation, with an owner; verified when a release without these cases is blocked | P1 · Detect |
| FS-06 · Count follow-up questions with a gap and a new subject every week, without persons; verified with the extract of December | P1 · Detect |
| FS-07 · Add the question "Who might be holding the device?" to the template for context budgets; verified by its use in two further systems | P1 · Process |
| FS-08 · Give every entry of a data catalogue an event that ends it, in place of a phrase; verified by a review of all five assistants | P1 · Process |
| FS-10 · Delete the extract of four weeks and confirm it to the works council | P1 · Process |
| FS-12 · Show the earlier questions in the form of the weekly sample; verified by placing three known cases in the sample | P1 · Detect |
| FS-09 · Read reports of "this is wrong" together once a week and look for patterns; verified with the three reports of autumn | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 6.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| FS-01 | Store assistant team | 2027-01-08 | Done | ASK-311 |
| FS-02 | Store assistant team | 2027-01-08 | Done | ASK-312 |
| FS-03 | Food safety specialist | 2027-01-08 | Done | ASK-313 |
| FS-04 | Store operations | 2027-01-08 | Done | ASK-314 |
| FS-11 | AI platform team | 2026-12-23 | Done | ASK-310 |
| FS-05 | Evaluation lead | 2027-01-22 | Open | ASK-315 |
| FS-06 | Store assistant team | 2027-01-22 | Open | ASK-316 |
| FS-07 | Enterprise AI architect | 2027-01-29 | Open | ASK-317 |
| FS-08 | Knowledge architect | 2027-02-26 | Open | ASK-318 |
| FS-10 | Data protection officer | 2027-01-29 | Open | ASK-320 |
| FS-12 | Evaluation lead | 2027-01-22 | Open | ASK-321 |
| FS-09 | Store operations | 2027-01-22 | Open | ASK-319 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The context of the answer could be rebuilt from its trace within two hours.
- The specialist had the right to close the topic. The better solution was therefore found within the same meeting.
- The works council agreed to a longer retention within a day, because the purpose, the end and the person who deletes were named.

<a id="sec-went_wrong"></a>

## What went wrong

- We tested conversations and never a handover.
- We read "until the conversation ends" twice and took it for a rule.
- We treated an answer as wrong or right. This one was right, for someone else.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The answer contained a word that did not fit.
- The employee knew better. The assistant had been introduced for those who do not.
- The store manager called on the next morning. After 30 days, the trace would have been gone, and with it the explanation.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 7.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -4481:12 2026-05-20 16:00+01:00 | The run over 240 cases includes 72 with follow-up questions; the second question was always added at a desk by a single person | Evaluation record |
| -3600:12 2026-06-26 09:00+01:00 | The architecture document fixes the last two questions and answers as part of the context; it does not say when a conversation ends | Architecture document 1.0 |
| -2020:12 2026-08-31 05:00+01:00 | Food safety opens in the first 28 further stores and in the twelve pilot stores | Release record |
| -339:12 2026-11-09 06:00+01:00 | The sixth step brings the assistant to all 180 stores | Release record |
| +0:00 09:12+01:00 | First answer with another person's context that the traces still show; older traces have been deleted after 30 days | Trace extract |
| +676:23 2026-12-21 13:35+01:00 | In a store in the north, an employee asks about grilled chicken at the hot counter and receives a correct answer | Trace |
| +676:58 2026-12-21 14:10+01:00 | On the same device, a colleague asks "How long may I keep it out?" about cream cakes and receives the rule for grilled chicken | Trace; report of the store manager |
| +677:28 2026-12-21 14:40+01:00 | The colleague knows better and puts the cakes back into the cold room | Report of the store manager |
| +697:08 2026-12-22 10:20+01:00 | The store manager reports the answer because of the words "core temperature" | Call note |
| +698:53 2026-12-22 12:05+01:00 | The team repeats the answer from the trace and finds the chicken in the history | Investigation note |
| +701:18 2026-12-22 14:30+01:00 | The food safety specialist wants to close the topic; the team offers to switch off the history for all topics, and the specialist agrees with a limit of two hours | Meeting note |
| +703:18 2026-12-22 16:30+01:00 | The history is switched off in all stores by configuration; every question stands alone | Configuration record |
| +703:58 2026-12-22 17:10+01:00 | All stores receive a notice in the app: name the product in every question | Store app |
| +704:28 2026-12-22 17:40+01:00 | The works council agrees that an extract of four weeks may be kept until 29 January 2027 for this investigation only | Minutes of the works council |
| +728:48 2026-12-23 18:00+01:00 | All 196 suspicious food questions have been read, and four stores have been called; the class of the incident is discussed, and the AI governance board is informed | Investigation note |
| +729:18 2026-12-23 18:30+01:00 | The history of the counter assistant is switched off as well | Configuration record |
| +1037:48 2027-01-05 15:00+01:00 | The sample of 300 follow-up questions has been read twice; the estimate is 190 answers in four weeks | Investigation note |
| +1172:48 2027-01-11 06:00+01:00 | Release 1.4 is active in all stores with a new end of the conversation and a visible completed question | Release record |

<a id="sec-supporting_information"></a>

# Supporting Information

- Trace extract from 23 November to 20 December 2026, deleted on 29 January 2027 at the latest.
- Architecture document of the store assistant, version 1.1, and data architecture for food safety, version 1.1.
- Forty evaluation cases with two people and one device, written with employees of three stores.

**One question remains open.** Four other assistants of the group keep a history. Two of them run on personal devices, one belongs to a customer's session, and one is used at a counter by whoever stands there [2]. For the last one, we did not wait: its history has been switched off since 23 December (FS-11).

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 7.6: Worked Example — A Context Budget for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch07-context-architecture.qmd
2. DocForge AI systems architecture examples (2026). *Seven degrees for minced meat: illustrative assumptions (cases/food-safety-knowledge/assumptions.yaml)*.
