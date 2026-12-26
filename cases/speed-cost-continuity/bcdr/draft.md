# Continuity Plan: The Returns Service

*How a return reaches its end when the first model does not answer*

2027-10-29
<a id="sec-scope_and_context"></a>

# Scope and Context

Customers return goods in a conversation with the order assistant. Simple returns follow a fixed process, and an agent works on the difficult fifth. Both use the same frame, the same tools and the same models. In this plan, "returns service" means both.

The plan says how a return reaches its end if a model, a provider or the frame fails. **The end is not an answer.** It is a return in the order system, one label if the goods come back, one refund if it was promised, and a message to the customer that agrees with them. Version 1.0 of this plan did not contain that sentence.

The general continuity plan covers the model gateway and the six critical AI uses. The order system, the payment service and the shipping service, which sends the labels, have plans of their own. We assume here that they work.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Access to a model | Tier 1 | 4h | 2m | 0m | Warm standby |
| Conversation history | Tier 1 | 4h | 1m | 0m | Multi-site |
| Frame of the assistant | Tier 1 | 4h | 2m | 0m | Warm standby |
| Label to the customer | Tier 1 | 1d | 1h | 0m | Warm standby |
| Return by conversation | Tier 1 | 4h | 2m | 0m | Warm standby |
| Return by form | Tier 1 | 4h | 15m | 0m | Pilot light |
| Decision on a difficult case | Tier 2 | 5d | 3d | 0m | Warm standby |

"Recovery point zero" means that no confirmed step may be lost. A customer who has given the order number does not give it twice, and a return that exists is not created again.

**The tolerance of four hours is a decision of the business, and the harm behind it grows with time.** In the first hours, a customer who is told "please come back later" can still finish on the same day. After about four hours, the return moves to the next day, a third of these customers call, and the shipping promise of three days begins to slip [1]. The head of customer operations set the limit there.

**People cannot be the way through.** From the first hour on, a busy afternoon would need 60 employees [2], each with a new case every 16 minutes. Customer service can never free 60 people at once [1].

<a id="tbl-volumes"></a>**Table 2.** Volumes of the service [2] [3] [1]

| Volume | Returns |
| :--- | ---: |
| Average day in the autumn of 2027 | about 1,000 |
| Of these, difficult | about 200 |
| Busy afternoon; Tuesdays are the strongest day | about 225 an hour |
| Day in the week after Christmas, four times as many | about 4,000 |
| Busiest hour in that week | about 500 |

**Why 500 and not 900?** On an ordinary Tuesday, a sixth of the 1,400 returns arrive in the busiest hour. In the week after Christmas 2026 it was an eighth, because people were at home all day [1]. If the peak had the ordinary shape, about 670 would arrive, and at four times the usual Tuesday 900. Every return would still reach its end, but later: the second model takes 585 of them under its new quota, the form takes the rest, and the queue for the order system grows to between 40 and 80 minutes. The promise of 30 minutes would then be broken, so the sentence to the customer takes its time from the length of the queue.

**The interface to the order system does not bear this hour yet.** 500 returns with 1.4 calls each are 700, and the other AI applications need about 250. The common limit is 800, and we do not want to raise it. The order system bears 7,000 requests an hour, employees need 6,000 of them, and the rest is its reserve. Writing calls will wait in a queue instead. Labels go to the shipping service, which has a limit of its own of 2,000 an hour [1].

A label can wait for a day. After that, customers call, as we have seen. A difficult case is normally decided on the next working day. It can wait for up to five, because the customer knows the date and the law gives us longer for the refund.

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-threats"></a>**Table 3.** Threats and answers [2] [4] [5] [1]

| Threat | Seen | Our answer | Discovered after |
| :--- | :--- | :--- | :--- |
| First provider does not answer | 21 September 2027, 2 h 5 min | Switch to the second model | One minute |
| **The second model behaves differently with tools** | **21 September 2027, 140 cases** | **Frame, confirmed state, 45 tool cases** | **Two days then, half an hour now** |
| Change of model in the middle of a conversation | 21 September 2027, 312 conversations | Our own history in a neutral format | At once, by nobody |
| Both providers fail | January 2027, 2 h 40 min | Form without a model | One minute |
| Quota of the second model is too small | September 2026, in an exercise of the order assistant without this service | Raised quota, load test before the peak | At the first peak |
| The shipping service sends no labels | Not yet | Labels wait in a queue, and the message says "within a day" | 15 minutes |
| The frame fails | Not yet | Second zone; then the form | One minute |
| Order system slow or down | 28 December 2026, 1,140 order lines with several returns | An unknown result is never repeated without a question about its state; new returns wait in the queue; "We have your return and confirm it by e-mail" | Two minutes |
| A cloud region fails | January 2027, part of the failure of both providers | Second model in another region; the form runs in a third, without gateway and frame | One minute |
| A step runs twice | 28 December 2026; 21 September 2027, 14 returns | Question to the customer if a return is open | One hour |

The last column was not in version 1.0. **A loud failure costs minutes, and a silent one costs days.** The first line looks worst in every report and did no harm. The second did the harm.

**What the second line looked like.** Since April 2027, a return and its label are two operations, because some goods stay with the customer and need no parcel [1]. The model therefore needs two tools. The first model calls one after the other. The second often calls both in one message, which its interface permits.

<a id="fig-label"></a>

![The second model sends two calls in one message to the frame: create the return, send the label. The frame creates the return in the order system, receives the confirmation, ignores the second call and reports one result to the model. The model tells the customer that the label is on its way.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: How a label was promised and never sent

The frame had been written for the first model and ignored what it did not expect, without an error [2]. It happened in three of ten returns.

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

<a id="fig-levels"></a>

![Level 1: first model, 97 percent of returns; second model, 3 percent every day. Level 2: the second model takes all returns, 40 seconds after the threshold. Level 3: a form without any model creates simple returns and accepts difficult ones for the next working day.](draft_files/diagram-2.svg)

Figure 2. Steps diagram: Three levels of the returns service

**The second model works every day.** It handles 3% of all returns, about 30 a day, from the first question to the label [2] [1]. Whoever wants to know whether it can do the work looks at yesterday. It runs with another provider and in another cloud region, since both had once been in the same one [5].

**Its quality is known in two ways.** With 600 cases it reaches 92%, against 94% for the first [2]. A loss of three points is permitted. 600 cases show a loss of two, and they cannot exclude one of four, so the daily 3% continues the test. These cases judge the text. The 45 tool cases judge what stands in the order system afterwards: parallel calls, empty results, a change of model in the middle. In their first run 11 of 45 failed, and since 15 October none has [2] [1].

**Four rules hold for every model:**

1. The history of a conversation is stored by us, in a neutral format. An adapter translates it for each model. It is deleted 30 days after the end of the case, only the frame and two roles can read it, and both providers process it in the EU without keeping it [1].
2. An unknown or additional tool call is an error. It stops the step and is never ignored. The frame reports the error to the model, which then calls the tools one after the other. After a second error, code finishes a simple return, and an employee finishes a difficult one.
3. The sentence "Your label is on its way" is written by code, from the confirmed state of the order system. No model may say that something has been done.
4. Before a return is created, code looks for an open one for the same order line. If there is one, the customer is asked: "You have already returned one of three. Is this another piece?" Since April, the order system permits the simple process a second return for the remaining pieces of an order line. For the agent, the rule of one open return has never changed. The second model did not know what had happened before the switch, and it created 14 returns again as if they were for other pieces [2] [1].

**The limits on money do not depend on the model.** The payment service enforces them. The second model can refund no more than the first.

**Level 3 shares no model, provider, frame or region with the others.** Only the order system and the shipping service are common to all three levels. A form asks for order, article and reason, and code creates return and label. That covers the four fifths of returns that are simple. For a difficult case, the form accepts photo and text and promises a decision on the next working day, or within three working days in the peak.

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Level 2, automatic.** The gateway observes errors and response time in windows of one minute. If the threshold is exceeded twice, it switches within 40 seconds [2]. The general plan of 2026 still knew three minutes until the alarm and nine for the switch. The new rule has applied to all critical uses since June 2027 [1]. A recovery time of two minutes would not hold with two full windows, so the windows overlap and begin every 20 seconds [1].

1. The gateway sends new and running conversations to the second model.
2. The adapter gives it the history. The customer notices a pause of a few seconds.
3. The person on call confirms the alarm and **opens the count of returns and labels.** It is the first screen and no longer the second.
4. After 30 minutes, the person on call follows ten returns to the end: order system, label, message.

**Level 3, by decision of the person on call.** It applies if both models fail, or if the count shows more than two returns without a label. The person on call looks at the shipping service first: if it is down, a form would not help, and the labels wait in its queue. During level 2, code counts every five minutes, and a return that needs a label counts as open after 15. Whether it needs one is a field that is set when the return is created.

5. The assistant is replaced by the form in one step. A sentence explains it: "Our assistant is not available. You can register your return here."
6. Conversations in progress receive a link to the form, already filled with what they had told us.
7. Difficult cases go to a list for the next working day. Customer service moves up to 12 employees to it.

**The list in figures.** Four hours at level 3 on a busy afternoon leave 180 difficult cases, or 42 hours of work at 14 minutes each [6]. Six people finish them the next day. In the week after Christmas it is about 400 cases and 93 hours. Twelve people need more than a day, beside their other work, and therefore the promise is three working days.

**Overflow.** If the second model reaches 90% of its quota, the gateway sends new conversations to the form and leaves the running ones with the model. This is a rule in the gateway and needs no decision.

**Return to the first model.** It must answer without errors for 30 minutes. New conversations change first, in steps of 10%, 50% and 100%. Running ones stay where they are until they end.

**After each use of level 2 or 3,** two employees compare returns, labels and messages for the whole period, on the same day. The check of 21 September would have taken an hour. We made it two days later, when customers called.

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 4.** Who decides [1]

| Role | Decides | Reachable |
| :--- | :--- | :--- |
| Person on call, AI platform | Level 3, return to the first model | Day and night |
| Head of customer operations | Text for customers, compensation | Service hours, on call in the peak |
| Order services team | Repair of returns in the order system | Day and night |
| Team lead in customer service | Employees for difficult cases | Service hours |
| Business continuity manager | Whether an exercise counts as passed | Service hours |

In September, the management thanked the team on the evening of the outage. The thanks were sincere, and two days early. Since then, **no outage is reported as handled before the count.** The report has three lines: how long, how many customers, how many returns without their end.

A customer who was promised something that did not happen hears from us first, with the reason. In September this took until Thursday evening. The 140 customers received their label, an apology and a voucher for five euros [2].

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

<a id="tbl-bcdr-tests"></a>**Table 5.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Access to a model | 2027-10-26 | Partial |
| Conversation history | 2027-10-26 | Partial |
| Frame of the assistant | 2027-10-26 | Partial |
| Label to the customer | 2027-10-26 | Pass |
| Return by conversation | 2027-10-26 | Partial |
| Return by form | 2027-10-19 | Partial |
| Decision on a difficult case | 2027-10-26 | Pass |

Three events tell the story of this plan:

<a id="tbl-events"></a>**Table 6.** Two exercises and one outage; times, 312, 95, 140, 14 and 217 from the handbook [2], the rest assumed [1]

| | Exercise 10 June | Outage 21 September | Exercise 26 October |
| :--- | :--- | :--- | :--- |
| Time | 06:00, 15 minutes | 14:05, 2 h 5 min | 14:00, one hour |
| Conversations in progress | None | 312 | 148 |
| Of these, given up | | 95 | 5 |
| Returns | 3 | about 467 | 217 |
| Returns without a label | Not counted | **140** | **0** |
| Created twice | Not counted | 14 | 0 |
| Promised refunds, paid once | Not counted | 11 of 11, counted later | 9 of 9 |
| What was examined | Do answers come? | | Returns and labels, by hand |
| Risk register afterwards | Green | | Yellow |

**Why the first exercise found nothing.** It asked whether answers came, and they came. It took place at six in the morning, when nobody was in the middle of a conversation. The 600 cases had assessed texts, and the texts were excellent. Afterwards the risk register changed from red to green. We had tested the switch and written down that the service was safe.

**26 October.** The exercise lasted an hour in the afternoon. At the end, two employees counted 217 returns and 217 labels [2]. Five customers of the 148 in progress gave up, about as many as in an hour without an exercise. The 217 are all returns of that hour that needed a label. Nine promised refunds without a return were counted as well, and each had been paid once. Twelve difficult cases were still undecided at three o'clock. They were followed to their decision, and the last one came on 28 October. The frame and the history worked in their first zone the whole time. Their second zone was not tried, and both are therefore "partial".

**19 October, the form.** Forty employees played customers and registered 60 returns. All 47 simple ones received their label. Of the 13 difficult ones, two were promised a decision on a Sunday. The calendar of working days was corrected on 21 October and tested with 30 dates. No real customer has used the form yet, so the result is "partial".

**Why the entry is yellow and not green.** The second model passed its hour. It is "partial" all the same, and so is the whole return by conversation, because of the first, the fifth and the last line of this table. Six things are open:

<a id="tbl-open"></a>**Table 7.** Open items [1]

| Open | What we do | Owner | Date |
| :--- | :--- | :--- | :--- |
| The quota of the second model covers 300 returns an hour, and the week after Christmas needs 500 | Quota for 650 ordered and promised for 3 November; load test with the full volume | AI platform team | 4 November 2027 |
| The interface to the order system allows 800 calls an hour, and the peak needs 950 | Queue for new returns: created within 30 minutes, with the sentence "the confirmation follows by e-mail"; tested with 6,000 requests of employees at the same time | Order services team | 4 November 2027 |
| The second zone of the frame and of the history has not been tried | Switch in the afternoon, with the count of returns and labels | AI platform team | 5 November 2027 |
| The form has not met customers | One hour for 10% of customers, on a quiet morning | Solution architect | 10 November 2027 |
| Four hours have never been tried; the longest run of the corrected design was one hour | Four hours on a Tuesday, one day after the new refund rules of the agent begin; the count includes refunds that wait for an objection | AI platform team | 9 November 2027 |
| The loss of a whole cloud region has not been tried with this service | Part of the yearly exercise with all critical uses; until then the form is the answer, and the chief operating officer accepts the risk for this Christmas | AI platform team | March 2028 |

All but the last must be finished before the freeze in the middle of November. The afternoons of 11 and 12 November are kept free for a repair and a second attempt.

**If something is not ready:** without the quota, the overflow rule applies. The second model takes about 270 returns in the busiest hour and the form the other 230. Without the queue, the common limit rises to 950 calls for the two weeks after Christmas. That takes almost the whole reserve of the order system, so it is a decision for the head of the order services team, on 11 November.

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

**Checked without people:** every hour, and every five minutes during level 2, code counts returns that need a label and have none after 15 minutes, second returns for one order line that nobody confirmed, promised refunds that the payment service does not know, and requests that we accepted in a conversation, by form or into the queue and that are no return after 30 minutes. The last count is new and is tried on 4 November. More than two of any kind raise an alarm. In September, this count would have reported the fault before half past two.

**Tested at each release:** the 600 cases and the 45 tool cases, for both models. A change of the frame is a change for the second model too, whoever asked for it.

**Exercised twice a year,** once in the afternoon and once without notice. The next one is planned for April 2028.

In June, tests and minimum use of the second model cost about 400 euros a month [2]. The price of the larger quota is not agreed yet; it will be added to this plan with the contract. The project of the spring took 61 days of work, and the corrections of September and October took 24 more [1].

The plan is reviewed in April 2028, and within ten days after each use of level 2 or 3. A new tool, a new model or a new country calls for a review as well. The question for each review is the one that June did not ask: **which end did we look at?**

# References

1. DocForge w5 examples (2026). *Every target was met: illustrative assumptions (cases/speed-cost-continuity/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 19.6: Worked Example — Surviving a Provider Outage*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch19-reliability-and-resilience.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 8.6: Worked Example — Connecting Order and Stock Systems*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch08-integration-and-tool-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.4: Multi-Provider and Portability Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 18.6: Worked Example — Choosing a Second Model Provider*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch18-sourcing-models-and-vendors.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 10.6: Worked Example — A Returns Agent with Refund Limits*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch10-agent-architecture-patterns.qmd
