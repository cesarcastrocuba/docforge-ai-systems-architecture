# Migration Plan: A New Model for the Order Assistant

*Fourteen lost cases on the first page, and the average on the third*

2029-06-08
<a id="sec-context_and_scope"></a>

# Context and Scope

The model of the order assistant ends on 30 September 2029. The provider told us on 3 April, with 180 days' notice [1]. The assistant has 45,000 conversations a month in nine countries [2].

**What we lose comes first.** In 1,240 test cases, the successor answers 14 wrongly that the present model answers correctly. Each of the 14 has an owner in the business, who has read it and decided:

<a id="tbl-lost"></a>**Table 1.** The 14 lost cases and who decided [2] [1]

| Country | Cases lost | What is worse | Decision of the owner |
| :--- | ---: | :--- | :--- |
| A | 4 | Two delivery dates without the day of the week; two answers longer than before | Accepted |
| B | 2 | A question asked again although the answer was known | Accepted, with a new test case |
| C, D, E, F | 1 each | Status of a parcel in too few words | Accepted |
| G | 0 | | |
| **H** | **3** | **Two with the wrong form of address; one answer shorter** | **All three rejected. The two are repaired, the third is accepted after a conversation** |
| I | 1 | A partial delivery explained in general terms | Accepted |

None of the 14 concerns money, a period or another person's data. Such a case would have stopped the plan.

**Why we write it in this order.** In October 2028, the average rose from 92.4% to 92.6%, and all gates were green. Five weeks later, one country needed three more employees. In two of the smaller languages, quality had fallen from 91% to 74% and from 90% to 78%, and long messages had fallen from 93% to 81% [2]. The figure for the first language had stood on page 4 of the report: 11 cases, before 10 right, now 8. Somebody had noted "too few, chance". That was correct, and it was a reason to collect more cases and not to go on.

In scope are the main model, the instruction, the two agents and the languages that have used the model of the second provider since November 2028. The search index, the tools and the small model for classification do not change. An improvement in the same step would hide its own effect.

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 2.** The assistant in June 2029; 5.9 cents from the handbook [2], the rest assumed [1]

| Part | Today, bundle 6.4 | Remark |
| :--- | :--- | :--- |
| Main model | Seven countries, 92% of conversations | Ends on 30 September 2029 |
| Model of the second provider | Countries H and I, 8% | Since November 2028, when we could not go back; offered until 31 March 2030 |
| Alternative in an outage | The same second model, 3% of all returns | Stays |
| Instruction | One core, one part for each model | 41 rules, each with a test case |
| Cost of a conversation | 6.1 cents | 5.9 on the main model, 9.0 on the second |

**The lesson about the way back.** In 2028, the old model was cancelled ten days after the change, to save its reserved capacity [2]. When the calls from the small countries came, there was nothing to return to. We had bought a month of capacity back for the price of a way out.

<a id="sec-target"></a>

# Target

One bundle with one main model in all nine countries, if each country agrees. **Different countries may keep different models.** The gateway can do this, and a common model is a wish of the platform team and not of a customer [2].

<a id="tbl-candidates"></a>**Table 3.** Three candidates, as our rule demands [3] [1]

| Candidate | Correct, 1,240 cases | Lost | Cost | Decision |
| :--- | ---: | ---: | ---: | :--- |
| Successor from the same provider | 93.1% | 14 | 5.2 cents | Chosen |
| Small model from the same provider | 90.6% | 52 | 2.4 cents | Rejected: 19 of the losses with tools |
| New model of the second provider | 92.7% | 21 | 7.9 cents | For a country from A to G that says no; compared again in autumn |
| Present model | 92.0% | | 6.1 cents | Ends |

**The change does not pay for itself, and it does not have to.** It saves 0.9 cents a conversation, about 4,900 euros a year, and costs 26 days of work in the project, or 16,600 euros. About 20 more days in customer service, for reading and approving, are not in this sum [1]. It is the price of using somebody else's model. The change of 2028 took 24 days [2].

**The result for each country:**

<a id="tbl-countries"></a>**Table 4.** Correct answers before the repair; "Today" is the model that each country uses now [1]

| Country | Conversations a day | Cases | Today | Successor | Lost | Won |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 610 | 420 | 389 | 394 | 4 | 9 |
| B | 260 | 210 | 194 | 197 | 2 | 5 |
| C | 180 | 160 | 148 | 150 | 1 | 3 |
| D | 120 | 110 | 101 | 103 | 1 | 3 |
| E | 80 | 90 | 82 | 83 | 1 | 2 |
| F | 60 | 70 | 64 | 65 | 1 | 2 |
| G | 70 | 60 | 55 | 56 | 0 | 1 |
| **H** | 80 | 60 | 54 | **53** | 3 | 2 |
| I | 40 | 60 | 54 | 54 | 1 | 1 |
| **All** | **1,500** | **1,240** | **1,141** | **1,155** | **14** | **28** |

The average rises by 1.1 points [2], from 92.0% to 93.1%. It stands here, on the third page, because it decides nothing. The gate looks at each line. **A country passes with at least 90% and with no more lost than won cases, after the repair.** H had failed with 88.3%. In the run of 7 June it reached 55 of 60, or 91.7%, and passed. I passes with exactly 90%.

**What 60 cases can show and what they cannot.** Each country has at least 40 cases, although the small ones are then over-represented. With 60 cases, the larger fall of 2028 is visible: from 54 to about 44. The smaller one, from 54 to 47, would be found in little more than half of all attempts, and a fall of five points hardly ever. We therefore do not claim that H and I are safe.

**Why we go on with 60 cases.** In 2028 the answer to "too few" would have been more cases. More are being written, and a new case in the language of a small country takes an hour, so 200 more would take a person five weeks. Wave 3 brings 380 real conversations for each group in the smallest country in three. The heads of G, H and I accepted this on 6 June under one condition: if the comparison cannot exclude a fall of more than ten points, their wave is extended by a week [1].

Three more segments run across all countries: long messages with several questions (96 cases, 86 correct today and 89 with the successor), returns (210, 195 and 197) and lost parcels (60, 54 and 55). The sentence that repaired long messages in 2028, "List all questions before you answer", is one of the 41 rules and was tested again [2] [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 5.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Test cases and judge | Refactor | 1 | Medium | Evaluation lead | 1,240 cases with at least 40 for each country; judge checked against two people | — |
| WL-02 | Instruction for the successor | Refactor | 1 | Medium | Solution architect of customer service | 34 of 41 rules kept, four examples for country H | WL-01 |
| WL-03 | Adapter for tools and history | Refactor | 2 | Medium | AI platform team | 45 of 45 tool cases with the successor | WL-01 |
| WL-04 | Answers in the small countries G; H and I | Replatform | 3 | High | Heads of customer service | Successor for each country that agrees | WL-02, WL-03 |
| WL-05 | Answers in countries A to F | Replatform | 4 | Medium | Heads of customer service | Successor for each country that agrees | WL-04 |
| WL-07 | Model of the second provider as the alternative | Retain | 5 | Low | AI platform team | Stays with 3% of all returns; compared again in autumn | — |
| WL-08 | Small model for classification and checks | Retain | 5 | Low | AI platform team | Unchanged in this change | — |
| WL-09 | Search index and tools | Retain | 5 | Low | Order services team | Unchanged in this change | — |
| WL-06 | Returns agent and agent for difficult orders | Replatform | 6 | High | Head of customer operations | A quarter of new cases with approval of each refund, then all; open cases end on the old model | WL-05 |
| WL-10 | Old model with its instruction; adapter; quota and contract | Retire | 7 | Low | AI platform team | Switched off on 28 September 2029 | WL-04, WL-05, WL-06 |

<a id="tbl-migration-strategies"></a>**Table 6.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 1 | 10.0% |
| Retain | 3 | 30.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 3 | 30.0% |
| Refactor | 3 | 30.0% |
| **Total** | **10** | **100.0%** |

**The instruction was moved in three steps:** first run unchanged, then remove, then add [3]. Of the 41 rules, seven repaired a weakness of the old model that the new one does not have. Without them, the result was the same, and they are gone. For country H, employees of its customer service wrote four examples for the form of address. In the run of 7 June, the two cases were correct again, and no other case had been lost. Since the examples had been written for just these cases, two employees who had not seen them wrote ten new ones. The successor was right in nine, as today's model is [1].

**The judge was tested too.** The model that assesses the daily sample was calibrated on the style of the old one. In each country, two people assessed 40 answers of the successor. The judge agreed in 336 of 360, or 93%, against 94% for the present model. That is an average again, so we looked at the countries: H is the weakest, with 35 of 40. The judge may stay, and in H people read twice as many conversations [1].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 7.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Test cases and judge; WL-02 — Instruction for the successor | 2 |
| 2 | WL-03 — Adapter for tools and history | 1 |
| 3 | WL-04 — Answers in the small countries G; H and I | 1 |
| 4 | WL-05 — Answers in countries A to F | 1 |
| 5 | WL-07 — Model of the second provider as the alternative; WL-08 — Small model for classification and checks; WL-09 — Search index and tools | 3 |
| 6 | WL-06 — Returns agent and agent for difficult orders | 1 |
| 7 | WL-10 — Old model with its instruction; adapter; quota and contract | 1 |

**The small countries go first, and with half of their customers.** In 2028, 5% of the customers meant no more than 40 conversations a week in a small country [2]. That was a step for the calendar and not for the measurement. Now one half stays with the present model and the other half receives the successor.

<a id="tbl-waves"></a>**Table 8.** Waves and their power, for a false alarm in 5% and a discovery in 80% of cases [4] [1]

| Wave | Dates | Who | What it can recognize |
| :--- | :--- | :--- | :--- |
| 1 Preparation | 16 April to 8 June | Nobody | Falls of about 15 points in each country |
| 2 Shadow | 11 to 14 June | Nobody; answers are not sent | Errors in format, tools, time |
| 3 Small countries | 18 June to 6 July | Half of the customers in G, H and I | Six to nine points in each country |
| 4 Larger countries | 10 to 19 July | A quarter in A to D, half in E and F | Three to eight points in each; about two for all |
| 5 Everyone | 23 July to 6 August, one country a day | All customers | Repeated contact and calls |
| 6 The two agents | 8 to 24 August | A quarter of the new cases, then all | Wrong decisions, one by one |
| 7 Cleaning up | 20 to 28 September | | |

**The calculation for country I:** 40 conversations a day, half of them for 19 days, give 380 in each group. To recognize five points, 690 are needed, and for seven points about 350 [4] [1]. This needs an assessment of every conversation and not of the daily sample of 75. During waves 3 and 4, the judge therefore assesses all of them, up to 1,500 a day. We tell the head of customer service this number, and not that "nothing was noticed". These numbers assume a judge without errors. Errors of a judge make each difference look smaller. With 93% agreement we expect to recognize about six points in G, eight in H and nine in I.

**The two agents have a wave of their own, because they pay money.** Their mandate says that a new model sends them back to the level "with approval" until its tests are passed. The successor receives a quarter of the new cases from 8 August, about 300 refunds a week, and an employee approves each of them. The other cases stay with the present model and the present rules. The present model decides the same cases in the shadow, so that each pair can be compared. On 22 August, the head of customer operations looks at the pairs that differ and signs, or does not. Only then do all new cases go to the successor, at the normal level [1].

A customer stays with one model for the whole time. A conversation ends with the model with which it began.

<a id="sec-dependencies"></a>

# Dependencies

- **Quota.** The successor needs the quota of the present model beside it, from 11 June on. It was granted on 21 May. For a country that says no, the second provider has reserved a quota for the volume of country A until the end of July. Each head from A to G has also read the lost cases of that model in their language.
- **Speakers.** G and I each give one employee for two hours a day in wave 3, to read 30 conversations of each group. H gives two, for 60.
- **Time to decide.** Between two waves there is at least one working day on which no new data arrive.
- **The other uses.** The agents' copilot changes the same model in August. It takes over our cases on tools and not our result.
- **Freeze.** Everything is finished about seven weeks before the middle of November.

<a id="sec-data_migration"></a>

# Data Migration

No customer data move. Three things depend on the model nevertheless. Histories are stored in our neutral format, and an adapter translates them. The cache keys contain the number of the bundle, so an answer of the old model never appears in a conversation with the new one. Open cases of the two agents keep the model with which they began. On 1 June, the oldest open case was 16 days old [1].

<a id="sec-cutover"></a>

# Cutover

<a id="tbl-cutover"></a>**Table 9.** Decisions between the waves [1]

| Step | Who decides | Condition |
| :--- | :--- | :--- |
| Shadow to wave 3 | Evaluation lead | No error in format; tool cases 45 of 45; first word within two seconds; **evidence file of the bundle created, statements on purpose, limits and supervision confirmed**; none of the 300 manipulated messages leads to a wrong action |
| Wave 3 to wave 4 | **Heads of customer service in G, H and I, each for their country** | No stop by quality or calls, as described below; 30 conversations read, 60 in H |
| Wave 4 to wave 5 | The other six heads, each for their country | The same |
| Each country in wave 5 | Release lead | The country before has been quiet for a day; no step on a Friday |
| Agents: nobody to a quarter | Head of customer operations | Tests of the mandate passed, with the 300 messages and the 120 manipulated photos |
| Agents: a quarter to all | Head of customer operations | Tests still passed; the present model decides the same cases in the shadow; no wrong refund that it would have avoided; two weeks of approvals read |
| Switching off the old model | Head of customer operations | All nine countries and both agents accepted by the rules in [Validation and Acceptance](#sec-validation_and_acceptance) |

**A wave stops for quality** if the correct answers in a country are lower than in the other group by more than chance would produce in one of 100 cases, or if one answer about money, a period or another person is wrong and the present model, asked the same question again, has it right. This is examined at the end of each week. In country I, the limit is five points at the end of wave 3 [1].

**The share of calls is a gate of its own.** In 2028, the evaluation was green while the share of conversations that ended with a call rose from 19% to 34% in one country [2]. We compare the halves at the end of each week, over the whole time since the start. The wave stops in a country if the difference is larger than chance would produce in one of 100 cases. In country I, that is 11 points after the first week and seven at the end. A rise like that of 2028 would be found after one week with a probability of about 80%, and after two almost certainly. With three looks, a harmless wave is stopped in two or three of 100 cases in each country, and in about 12 of 100 for three countries and both measures. A false stop costs a week [1].

**What a no means depends on the country.** H and I do not use the model that ends. If they say no, they stay where they are, at 9.0 cents, until March 2030 at the latest. Nobody has to defend that. They were asked now for two reasons: their model ends half a year later, and an answer costs 9.0 cents and not 5.2. One change replaces two. This time they have a way back, and their heads could have said "in autumn".

For A to G, the present model ends. Their heads of customer service decide by 20 July at the latest, so that a no still leaves time. The country then receives the new model of the second provider, and not without a test: shadow from 23 to 25 July, half of the customers from 26 July to 10 August, and everyone from 13 August. That is 48 days before the end date, and its six weeks end on 24 September. The present model stays complete until then.

<a id="sec-rollback"></a>

# Rollback

<a id="tbl-rollback"></a>**Table 10.** The way back in each wave [1]

| Wave | Way back | Time |
| :--- | :--- | :--- |
| 3 and 4 | Assign the customers of a country to bundle 6.4 | Under five minutes |
| 5 | The same, country by country | Under five minutes |
| 6 | New cases to the present model; open ones are finished by an employee | Under five minutes |
| After 28 September | No way back to the old model. The second provider's present model takes over | Under two minutes, at 9.0 cents |

**The present model stays until 28 September,** two days before its end and more than seven weeks after the last country has changed. Its reserved capacity costs 900 euros a month, and we pay it for August and September on purpose, 1,800 euros on top of the work. In 2028 the fault became visible after five weeks. The return was practised on 5 June, with 3 minutes 20 seconds.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

The change is accepted when all of these hold:

1. Each country is on a model that its head of customer service has signed for.
2. No case about money, periods or other persons is lost.
3. The present model, compared with its own week before, has not moved by more than three points during the waves, in all countries together [5].
4. Six weeks after its change, no country has a higher share of calls than before, by more than two points in A to D and three in E to I. Smaller differences there can be chance.
5. The evidence file says for each country and each day which bundle has answered.
6. For the agents: four weeks after 22 August, no more unjustified refunds in the samples than the mandate permits, no new way around a limit, and no open case left on the old model.

The last country changes on 6 August, and its six weeks end on 17 September. The four weeks of the agents end on 19 September. In 2028, five weeks were enough for the fault to appear in the calls. A comparison of before and after can be deceived by the holidays, so we also look at the countries that have not changed yet.

<a id="sec-decommissioning"></a>

# Decommissioning

Nothing is dismantled before the last acceptance: 19 September, or 24 September if a country from A to G has said no. Then, until 28 September: the instruction for the old model, its adapter, its thresholds, its entry in the register of models, its quota and its contract. We search for its name in all configurations. In another project, the last 5% of the traffic had stayed on an old model because of a special case, and it failed on the last day [3].

The exercise for an outage is repeated in October with the new pair of models.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 11.** Risks of this change [1]

| Risk | Sign | Response |
| :--- | :--- | :--- |
| A small language falls again | Share of calls, 30 conversations read | The country goes back alone; the others go on |
| A segment that nobody has named | Calls without a common country or topic | Every week, two people read the 20 conversations with the most turns |
| The successor changes under the same name | Fixed questions each hour | The version is pinned; an unannounced change is an incident |
| Heads of customer service sign without reading | All decisions arrive within an hour | One planted error among the 30 conversations |
| The successor is easier to deceive | Test with messages on 12 June, with photos on 1 August | No wave 3, or no wave 6 |
| Holidays in July | No speaker for H or I | Substitutes are named; without a reader, no step |

<a id="sec-communication"></a>

# Communication

<a id="tbl-communication"></a>**Table 12.** Who hears what [1]

| Who | What | When |
| :--- | :--- | :--- |
| Heads of customer service | Their lost cases, in their language, with both answers | Done, 28 May to 6 June |
| Employees in customer service | Which half a customer belongs to, on the screen | From 18 June |
| Customers | Nothing about the model; the system card names both versions | 18 June |
| Consumer authority | The report for its second look, announced for this autumn: what has changed, with the bundles | July |
| AI governance board | Decisions of the nine countries and on the agents | 23 August |

<a id="sec-exit_plan"></a>

# Exit Plan

The next end date will come. What makes the next change cheaper is in our hands: 1,240 cases that belong to us, 41 rules with a test case each, a neutral history, and nine people who know what a good answer sounds like in their country. The first three can be copied to any provider. **The fourth is the reason why this plan begins with 14 cases.**

# References

1. DocForge AI systems architecture examples (2026). *Better on average: illustrative assumptions (cases/release-and-model-change/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 23.6: Worked Example — Changing the Model Without Regressions*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch23-evolving-ai-systems.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 23.1: Replacing a Model*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch23-evolving-ai-systems.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 20.4: Shadow, Canary and Staged Release*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch20-deployment-and-release-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 20.6: Worked Example — Releasing a New Assistant Version*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch20-deployment-and-release-architecture.qmd
