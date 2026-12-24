---
title: "Migration Plan: A New Model for the Order Assistant"
subtitle: "Fourteen lost cases on the first page, and the average on the third"
doc_type: "migration-plan"
program: "Model change 2029 of the order assistant"
version: "1.1.0"
status: "Approved"
owner: "Solution architect of customer service"
start: "2029-04-16"
end: "2029-09-28"
language: "en"
date: "2029-06-08"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Solution architect of customer service"
  reviewers:
    - "Heads of customer service in nine countries"
    - "AI platform team"
    - "Evaluation lead"
    - "Order services team"
  approvers:
    - "Head of customer operations"
  history:
    - version: "1.0.0"
      date: "2029-04-27"
      author: "Solution architect of customer service"
      changes: "Plan after the provider's notice of 3 April; candidates, segments, waves"
    - version: "1.1.0"
      date: "2029-06-08"
      author: "Solution architect of customer service"
      changes: "Results of the evaluation; decisions of the owners on 14 lost cases; two of them repaired; waves confirmed"
---

# Context and Scope {#sec-context_and_scope}

The model of the order assistant ends on 30 September 2029. The provider told us on 3 April, with 180 days' notice [@rel-assumptions]. The assistant has 45,000 conversations a month in nine countries [@rel-handbook-23-6].

**What we lose comes first.** In 1,240 test cases, the successor answers 14 wrongly that the present model answers correctly. Each of the 14 has an owner in the business, who has read it and decided:

| Country | Cases lost | What is worse | Decision of the owner |
| :--- | ---: | :--- | :--- |
| A | 4 | Two delivery dates without the day of the week; two answers longer than before | Accepted |
| B | 2 | A question asked again although the answer was known | Accepted, with a new test case |
| C, D, E, F | 1 each | Status of a parcel in too few words | Accepted |
| G | 0 | | |
| **H** | **3** | **Two with the wrong form of address; one answer shorter** | **All three rejected. The two are repaired, the third is accepted after a conversation** |
| I | 1 | A partial delivery explained in general terms | Accepted |

: The 14 lost cases and who decided [@rel-handbook-23-6] [@rel-assumptions] {#tbl-lost}

None of the 14 concerns money, a period or another person's data. Such a case would have stopped the plan.

**Why we write it in this order.** In October 2028, the average rose from 92.4% to 92.6%, and all gates were green. Five weeks later, one country needed three more employees. In two of the smaller languages, quality had fallen from 91% to 74% and from 90% to 78%, and long messages had fallen from 93% to 81% [@rel-handbook-23-6]. The figure for the first language had stood on page 4 of the report: 11 cases, before 10 right, now 8. Somebody had noted "too few, chance". That was correct, and it was a reason to collect more cases and not to go on.

In scope are the main model, the instruction, the two agents and the languages that have used the model of the second provider since November 2028. The search index, the tools and the small model for classification do not change. An improvement in the same step would hide its own effect.

<!-- standards -->

# Baseline {#sec-baseline}

| Part | Today, bundle 6.4 | Remark |
| :--- | :--- | :--- |
| Main model | Seven countries, 92% of conversations | Ends on 30 September 2029 |
| Model of the second provider | Countries H and I, 8% | Since November 2028, when we could not go back |
| Alternative in an outage | The same second model, 3% of all returns | Stays |
| Instruction | One core, one part for each model | 41 rules, each with a test case |
| Cost of a conversation | 6.1 cents | 5.9 on the main model, 9.0 on the second |

: The assistant in June 2029; 5.9 cents from the handbook [@rel-handbook-23-6], the rest assumed [@rel-assumptions] {#tbl-baseline}

**The lesson about the way back.** In 2028, the old model was cancelled ten days after the change, to save its reserved capacity [@rel-handbook-23-6]. When the calls from the small countries came, there was nothing to return to. We had bought a month of capacity back for the price of a way out.

# Target {#sec-target}

One bundle with one main model in all nine countries, if each country agrees. **Different countries may keep different models.** The gateway can do this, and a common model is a wish of the platform team and not of a customer [@rel-handbook-23-6].

| Candidate | Correct, 1,240 cases | Lost | Cost | Decision |
| :--- | ---: | ---: | ---: | :--- |
| Successor from the same provider | 93.1% | 14 | 5.2 cents | Chosen |
| Small model from the same provider | 90.6% | 52 | 2.4 cents | Rejected: 19 of the losses with tools |
| New model of the second provider | 92.7% | 21 | 7.9 cents | Alternative; compared again in autumn |
| Present model | 92.0% | | 6.1 cents | Ends |

: Three candidates, as our rule demands [@rel-handbook-23-1] [@rel-assumptions] {#tbl-candidates}

**The change does not pay for itself, and it does not have to.** It saves 0.9 cents a conversation, about 4,900 euros a year, and costs 26 days of work, or 16,600 euros [@rel-assumptions]. It is the price of using somebody else's model. The change of 2028 took 24 days [@rel-handbook-23-6].

**The result for each country:**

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

: Correct answers before the repair; "Today" is the model that each country uses now [@rel-assumptions] {#tbl-countries}

The average rises by 1.1 points [@rel-handbook-23-6], from 92.0% to 93.1%. It stands here, on the third page, because it decides nothing. The gate looks at the weakest line, and that is H.

**What 60 cases can show and what they cannot.** Each country has at least 40 cases, although the small ones are then over-represented. With 60 cases, a fall like that of 2028 is visible: from 54 to about 44. A fall of five points is not. We therefore do not claim that H and I are safe. The first wave has to show it.

Three more segments run across all countries: long messages with several questions (96 cases, 86 correct today and 89 with the successor), returns (210, 195 and 197) and lost parcels (60, 54 and 55). The sentence that repaired long messages in 2028, "List all questions before you answer", is one of the 41 rules and was tested again [@rel-handbook-23-6] [@rel-assumptions].

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

**The instruction was moved in three steps:** first run unchanged, then remove, then add [@rel-handbook-23-1]. Of the 41 rules, seven repaired a weakness of the old model that the new one does not have. Without them, the result was the same, and they are gone. For country H, employees of its customer service wrote four examples for the form of address. In the run of 7 June, the two cases were correct again, and no other case had been lost [@rel-assumptions].

**The judge was tested too.** The model that assesses the daily sample was calibrated on the style of the old one. Two people assessed 120 answers of the successor. The judge agreed in 112, against 114 of 120 for the present model. It may stay [@rel-assumptions].

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

**The small countries go first, and with half of their customers.** In 2028, 5% of the customers meant 40 conversations a week in a small country [@rel-handbook-23-6]. That was a step for the calendar and not for the measurement. Now one half stays with the present model and the other half receives the successor.

| Wave | Dates | Who | What it can recognize |
| :--- | :--- | :--- | :--- |
| 1 Preparation | 16 April to 8 June | Nobody | Falls of about 15 points in each country |
| 2 Shadow | 11 to 15 June | Nobody; answers are not sent | Errors in format, tools, time |
| 3 Small countries | 18 June to 6 July | Half of the customers in G, H and I | Five to seven points in each country |
| 4 Larger countries | 9 to 20 July | A quarter in A to D, half in E and F | Three to seven points in each; about two for all |
| 5 Everyone | From 23 July, one country a day | All customers | Repeated contact and calls |
| 6 Cleaning up | 17 to 28 September | | |

: Waves and their power, for a false alarm in 5% and a discovery in 80% of cases [@rel-handbook-20-4] [@rel-assumptions] {#tbl-waves}

**The calculation for country I:** 40 conversations a day, half of them for 19 days, give 380 in each group. To recognize five points, 690 are needed, and for seven points about 350 [@rel-handbook-20-4] [@rel-assumptions]. We tell the head of customer service this number, and not that "nothing was noticed".

A customer stays with one model for the whole time. A conversation ends with the model with which it began.

# Dependencies {#sec-dependencies}

- **Quota.** The successor needs the quota of the present model beside it, from 11 June on. It was granted on 21 May.
- **Speakers.** H and I each give one employee for two hours a day in wave 3, to read 30 conversations of each group.
- **The other uses.** The agents' copilot changes the same model in August. It takes over our cases on tools and not our result.
- **Freeze.** Everything is finished two months before the middle of November.

# Data Migration {#sec-data_migration}

No customer data move. Three things depend on the model nevertheless. Histories are stored in our neutral format, and an adapter translates them. The cache keys contain the number of the bundle, so an answer of the old model never appears in a conversation with the new one. Open cases of the two agents keep the model with which they began. On 1 June, the oldest open case was 16 days old [@rel-assumptions].

# Cutover {#sec-cutover}

| Step | Who decides | Condition |
| :--- | :--- | :--- |
| Shadow to wave 3 | Evaluation lead | No error in format; tool cases 45 of 45; first word within two seconds |
| Wave 3 to wave 4 | **Heads of customer service in G, H and I, each for their country** | Comparison of the two halves; 30 conversations read; share of calls |
| Wave 4 to wave 5 | The other six heads, each for their country | The same |
| Each country in wave 5 | Release lead | The country before has been quiet for a day; no step on a Friday |
| Switching off the old model | Head of customer operations | @sec-decommissioning |

: Decisions between the waves [@rel-assumptions] {#tbl-cutover}

**The share of calls is a gate of its own.** In 2028, the evaluation was green while the share of conversations that ended with a call rose from 19% to 34% in one country [@rel-handbook-23-6]. We compare it each day between the halves. A difference of more than five points, confirmed on three days in a row, stops the wave in that country.

If a head of customer service says no, the country keeps the present model until September, and we work on the cases. If it is still no on 3 September, the country receives the new model of the second provider. Its results are in the file, 55 of 60 for H and 54 of 60 for I.

# Rollback {#sec-rollback}

| Wave | Way back | Time |
| :--- | :--- | :--- |
| 3 and 4 | Assign the customers of a country to bundle 6.4 | Under five minutes |
| 5 | The same, country by country | Under five minutes |
| After 28 September | No way back to the old model. The second provider's model takes over | Under two minutes, at 7.9 cents |

: The way back in each wave [@rel-assumptions] {#tbl-rollback}

**The present model stays until 28 September,** two days before its end and almost two months after the last country has changed. Its reserved capacity costs 900 euros a month, and we pay it for August and September on purpose. In 2028 the fault became visible after five weeks. The return was practised on 5 June, with 3 minutes 20 seconds.

# Validation and Acceptance {#sec-validation_and_acceptance}

The change is accepted when all of these hold:

1. Each country is on a model that its head of customer service has signed for.
2. No case about money, periods or other persons is lost.
3. The present model, compared with its own week before, has not moved by more than three points during the waves [@rel-handbook-20-4].
4. Eight weeks after its change, no country has a higher share of calls than before, by more than two points.
5. The evidence file of the new bundle has been created, and the statements on purpose, limits and supervision are confirmed.

The first four look at the customers. Only the fifth looks at us.

# Decommissioning {#sec-decommissioning}

Between 17 and 28 September: the instruction for the old model, its adapter, its thresholds, its entry in the register of models, its quota and its contract. We search for its name in all configurations. In another project, the last 5% of the traffic had stayed on an old model because of a special case, and it failed on the last day [@rel-handbook-23-1].

The exercise for an outage is repeated in October with the new pair of models.

# Risks {#sec-risks}

| Risk | Sign | Response |
| :--- | :--- | :--- |
| A small language falls again | Share of calls, 30 conversations read | The country goes back alone; the others go on |
| A segment that nobody has named | Calls without a common country or topic | Every week, two people read the 20 conversations with the most turns |
| The successor changes under the same name | Fixed questions each hour | The version is pinned; an unannounced change is an incident |
| Heads of customer service sign without reading | All decisions arrive within an hour | One planted error among the 30 conversations |
| Holidays in July | No speaker for H or I | Substitutes are named; without a reader, no step |

: Risks of this change [@rel-assumptions] {#tbl-risks}

# Communication {#sec-communication}

| Who | What | When |
| :--- | :--- | :--- |
| Heads of customer service | Their lost cases, in their language, with both answers | Done, 28 May to 6 June |
| Employees in customer service | Which half a customer belongs to, on the screen | From 18 June |
| Customers | Nothing about the model; the system card names the new version | 23 July |
| Consumer authority | The report promised for this summer: what has changed, with the bundles | July |
| AI governance board | Decisions of the nine countries | 26 July |

: Who hears what [@rel-assumptions] {#tbl-communication}

# Exit Plan {#sec-exit_plan}

The next end date will come. What makes the next change cheaper is in our hands: 1,240 cases that belong to us, 41 rules with a test case each, a neutral history, and nine people who know what a good answer sounds like in their country. The first three can be copied to any provider. **The fourth is the reason why this plan begins with 14 cases.**
