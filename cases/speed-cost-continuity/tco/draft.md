---
title: "Total Cost of Ownership: One Conversation of the Order Assistant"
subtitle: "Four designs for 45,000 conversations a month, calculated again after the invoice for February"
doc_type: "tco"
currency: "EUR"
horizon_years: 3
discount_rate: 3.5
scenarios:
  - "Process of 2026"
  - "Small model"
  - "Revised process"
  - "Reserved capacity"
language: "en"
date: "2027-06-04"
diagram_style: classic
data:
  costs: "data/costs.csv"
  benefits: "data/benefits.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Finance partner of customer operations"
  reviewers:
    - "Solution architect of customer service"
    - "AI platform team"
    - "Head of customer service"
  approvers:
    - "Head of customer operations"
  history:
    - version: "1.0.0"
      date: "2026-09-11"
      author: "Finance partner and solution architect"
      changes: "Four designs before the start in two more countries; revised process chosen"
    - version: "1.1.0"
      date: "2027-06-04"
      author: "Finance partner and solution architect"
      changes: "Real cost since January; the 11,600 euros of February; limit for the case, new report and alert; 7.4 cents in place of 7.2"
---

# Executive Summary {#sec-executive_summary}

A conversation of the order assistant cost 14 cents for models and search. With 45,000 conversations a month in place of 30,000, the finance partner asked for at most 8 cents without loss of quality. It now costs **7.4 cents** [@scc-handbook-18-6].

We confirm the revised process. Over three years it costs about 211,000 euros and saves employees contacts worth about 2.36 million euros. The cheapest design on the invoice, a small model for every answer, costs 41,000 euros less and saves 201,000 euros less [@scc-assumptions]. **The lowest invoice belongs to a design that is worth less than the one we had.**

This version exists because of one invoice. In February, 500 of 45,000 conversations cost 11,600 euros, and all others together 3,300 [@scc-handbook-18-6]. Version 1.0 was right about the ordinary conversation. It had no line for an extraordinary one.

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The calculation covers models, search and tools of the order assistant, and our own work on evaluation and upkeep, for three years from November 2026. All countries in which the assistant runs are included. It leaves out the gateway and the order system, which are the same in all four designs. It also leaves out returns, which are counted apart from the 45,000 conversations [@scc-assumptions]. They have their own process, their own agent and their own calculation.

| Assumption | Value | Source |
| :--- | :--- | :--- |
| Conversations | 45,000 a month, 540,000 a year | Plan for the two countries [@scc-handbook-18-6] |
| Cost of one conversation | 14.0, 5.8, 7.4 and 11.9 cents | Measured or tested [@scc-handbook-18-6] |
| Conversations solved without an employee | 46%, 43%, 47% and 46% | 46% before the change [@scc-assumptions]; differences from the handbook [@scc-handbook-18-6] |
| A contact that an employee handles | 3.10 euros of avoidable work | Finance [@scc-handbook-18-6] |
| A day of internal work | 640 euros | Finance [@scc-assumptions] |
| Upkeep and evaluation | 24 days a year; 30 for the revised process and 36 for the small model | Estimate of the team [@scc-assumptions] |
| Discount rate | 3.5% | As in our other cases [@scc-assumptions] |

: Assumptions {#tbl-assumptions}

"Solved" means that the customer does not contact us again on the same matter within seven days. A conversation that is still open counts as not solved. Until February it counted as "in progress", in a column that nobody read.

The 3.10 euros are time and not money in the bank. They become a saving when customer service plans fewer hours or answers other customers with them. @sec-sensitivity_and_risks shows what remains at half the value.

# Cost Model {#sec-cost_model}

Most of the cost had been caused by reading. Each turn of a conversation sent the complete history, all tool descriptions and up to 20 passages [@scc-handbook-18-6].

| Step, cents for each conversation | 2026 | Revised | What changed |
| :--- | ---: | ---: | :--- |
| Reading by the main model | 5.6 | 1.9 | Shorter history, fewer tools and passages |
| Writing the answers | 2.9 | 1.6 | Status and dates come from fields |
| Checks | 1.4 | 0.5 | Code first, then a small model |
| Search and ranking | 1.3 | 0.9 | No search when the order is known |
| Rewriting and classification | 1.0 | 0.6 | Small model |
| Tools, traces, evaluation | 1.8 | 1.7 | Hardly anything |
| **Total, revised process in January 2027** | **14.0** | **7.2** | |
| Limits and alert since March 2027 | | 0.2 | @tbl-limits |
| **Today** | | **7.4** | |

: Cost by step; amounts from the handbook [@scc-handbook-18-6], reasons partly assumed [@scc-assumptions] {#tbl-steps}

The model for the answers is the same as before. The team first removed what nobody needed and only then asked whether a smaller model would do. For the checks and for rewriting and classification it does.

**The new agent for difficult cases,** such as lost parcels, has worked since November and is included in the 7.4 cents with about 0.4, mostly in reading and tools. The 14.0, 5.8 and 11.9 cents were measured or tested before it existed. The other designs would need it too, so the comparison is a little unfair to the revised process. A run of the agent may cost 60 cents. It is the only part of the assistant that can start itself again.

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

The benefit in the table is the number of solved conversations times 3.10 euros. "NPV" is the present value of the cost alone, and "Payback" is counted in whole years.

**The return on investment (ROI) misleads here.** It puts the small model first, because it divides by a small cost. We do not own many copies of this assistant between which we could divide the money. There is one, and the question is which design leaves most. After cost, the revised process leaves 2.15 million euros in three years without discounting, reserved capacity 2.07, the process of 2026 2.04 and the small model 1.99 million [@scc-assumptions].

The revised process carries three single costs: 31 days for the change, four days for the correction in March, and the 11,600 euros of February [@scc-handbook-18-6]. We leave the last one in the comparison, although the other designs never had to go through a February. They would have had the same gap.

**The same comparison for one conversation** shows where the money is:

| Design | Invoice | Upkeep | Employees finish the rest | Together | For each solved one |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Process of 2026 | 14.0 | 2.8 | 167.4 | 184.2 | 401 |
| Small model | **5.8** | 4.3 | 176.7 | 186.8 | 434 |
| **Revised process** | 7.4 | 3.6 | **164.3** | **175.3** | **373** |
| Reserved capacity | 11.9 | 2.8 | 167.4 | 182.1 | 396 |

: Cents for each conversation at 3.10 euros a contact, without single costs [@scc-assumptions] {#tbl-unit}

The invoice is about 4% of the total, and 94% are the conversations that an employee finishes. **One part is missing:** conversations that we count as solved and that gave a wrong answer. We have no figure for each design yet. It would hardly favour the small model.

A solved conversation costs more than the 3.10 euros of a contact with an employee, because it carries the unsolved ones. The fair comparison is one conversation: 310 cents without an assistant, and 175 with it. Three points fewer solved conversations cost 9.3 cents, more than the 8.2 cents that the small model saves [@scc-handbook-18-6].

```diagram
type: stats
id: fig-solved
title: "What one solved conversation costs"
alt: "Cost of a solved conversation, with upkeep and the work of employees on the unsolved ones: process of 2026 4.01 euros, small model 4.34 euros, revised process 3.73 euros, reserved capacity 3.96 euros."
items:
  - {value: "3.73 €", label: "Revised process", text: "Second on the invoice, first in total"}
  - {value: "3.96 €", label: "Reserved capacity", text: "Discount on a wasteful process"}
  - {value: "4.01 €", label: "Process of 2026", text: "Where we started"}
  - {value: "4.34 €", label: "Small model", text: "First on the invoice, last in total"}
```

# Benefits and ROI {#sec-benefits_and_roi}

After the single costs of the first year, the revised process brings about 728,000 euros a year. The process of 2026 would bring 679,000 and the small model 665,000 [@scc-assumptions]. The advantage over the old process, about 48,500 euros a year, consists of 36,000 on the invoice and 17,000 from one more point of solved conversations, less 4,000 for upkeep.

The change of the process cost 22,400 euros of work together with the correction. Without February it would have paid for itself in less than six months. With February it needs less than nine.

**What we do not count.** The 500 customers of February had asked where their parcel was, and none of them received an answer [@scc-handbook-18-6]. At 3.10 euros each, that is 1,550 euros. The head of customer service regards this as the worst figure in the document, and the amount says nothing about it.

# Sensitivity and Risks {#sec-sensitivity_and_risks}

**What happened in February.** A carrier had changed the wording of its status in the last week of January. The agent asked, received "status pending", and asked again. At 60 cents the run ended, as intended. The frame saw an open task and started a new run, also as intended. This happened 39 times on average in each of 500 conversations. The dearest one cost 410 euros and lasted nine days, and its customer had closed the window after four minutes [@scc-handbook-18-6].

The dashboard showed the median of a conversation and the average of a call. Both were the same as in January. The invoice arrived on 6 March.

```diagram
type: steps
id: fig-loop
orientation: portrait
title: "A limit that worked 39 times"
alt: "Step 1: the agent asks the carrier for the status. Step 2: the answer is status pending, and it asks again. Step 3: at 60 cents the run ends at its limit. Step 4: the frame sees an open task and starts a new run, which begins at step 1 with a new 60 cents."
items:
  - {label: "Ask", text: "Agent asks the carrier for the status"}
  - {label: "Ask again", text: "The answer is \"status pending\""}
  - {label: "Limit", text: "The run ends at 60 cents"}
  - {label: "New run", text: "An open task gets a new run and a new 60 cents"}
```

**There is now a limit on each level that can repeat itself.**

| Level | Limit | What happens then | Since |
| :--- | :--- | :--- | :--- |
| Call | 800 tokens | The answer ends | 2026 |
| Run of the agent | 20 steps, 60 cents | Interim result | November 2026 |
| Same result three times | No further call | The case is stored; a message from the carrier or a fixed time wakes it, without a model | March 2027 |
| **Case, over all runs** | **1.50 euros** | **A person takes over** | **March 2027** |
| Customer has left | One more run | Result by email | March 2027 |
| Customer and day | 5 euros | A person takes over | March 2027 |
| Assistant and hour | Twice the same hour of the week before | Alert to the person on call, with a switch | March 2027 |
| Assistant and day | 1.5 times the day that the forecast for the season expects | New runs of the agent stop until a person decides | March 2027 |

: Limits and their consequences [@scc-handbook-18-4] [@scc-handbook-18-6]; dates, reactions and the hourly value partly assumed [@scc-assumptions] {#tbl-limits}

The counter of the case is stored with the case. A restart does not set it back. The limits apply to the agent for lost parcels and other difficult orders. The returns agent has a mandate of its own, with 60 cents for the whole case.

**The report has changed too.** The median is gone. In its place stand the cost of a solved case, the value for the most expensive 1% and their share of the total. This share has been between 6% and 9% since March [@scc-handbook-18-6]. In February, 1.1% of the conversations caused 78%. Cases without progress for 24 hours have a line of their own, and an employee calls these customers.

The hourly alert has come twice. The first time, a new version sent pictures twice. The second time it was Mother's Day [@scc-handbook-18-6].

| Yearly result after the first year, thousand euros | Revised | Small model | 2026 | Reserved |
| :--- | ---: | ---: | ---: | ---: |
| As calculated | **728** | 665 | 679 | 690 |
| A contact is worth 1.55 euros and not 3.10 | **334** | 306 | 294 | 305 |
| Models and search cost twice as much | **688** | 634 | 603 | 626 |
| Models and search cost half as much | **748** | 681 | 717 | 723 |
| The small model solves as many as the old process, 46% | 728 | 716 | 679 | 690 |
| Small model for the answers inside the revised process, 44% solved | | 689 | | |
| 30,000 conversations a month | **479** | 436 | 448 | 434 |
| 60,000 conversations a month | **977** | 895 | 911 | 922 |
| A February in every month, no limit for the case | **588** | | | |

: Sensitivity [@scc-assumptions] {#tbl-sensitivity}

The revised process stays first in every line that compares the designs, and only the second place changes. The last line tests something else: the missing limit, which would raise the cost of every design. The fifth and the sixth line are the ones to watch. The small model inside the revised process would cost 4.5 cents, with the agent and the limits. If it lost less than about 0.7 points of solved conversations, **it would come first.** In September 2026 it lost three. In the latest test, on 11 May 2027, the present small model lost 2.5 points in 2,000 conversations judged in pairs, with a range of 1.3 to 3.7 [@scc-assumptions]. We repeat the test each quarter. A measured loss below 0.7 points starts a larger one with 6,000 pairs, because 2,000 cannot resolve so small a difference, and its range decides. The last line is the price of a missing limit. It would have cost 139,000 euros a year, almost four times what the revision saves on the invoice.

**Reserved capacity stays postponed.** A discount of 15% needs a promise about the volume. If we used less than 85% of it, we would pay more than without a contract. At 30,000 conversations a month, it would be the worst of the four designs. We have five months with all countries, one of them the February of the loops, and the only Christmas fell into the weeks after their start. Reserved capacity can also be combined with the revised process. At the present volume it would then bring at most 6,000 euros a year.

# Recommendation {#sec-recommendation}

1. **Keep the revised process** with the present model, and the limits of @tbl-limits. The budget is 45,000 euros a year for models and search, against a calculated use of 40,000.
2. **Judge the assistant by the cost of a solved case.** The target for 2027/28 is at most 3.80 euros, against 3.73 today, with the share of the most expensive 1% below 15%.
3. **Start a loop on purpose twice a year,** in the test environment, and see whether the limit of the case and the alert respond. In the first test on 18 May, 20 cases looped at once. With the same answer each time, they stopped at the third. With an answer that varied, they stopped after 1.50 euros. The alert, set to the usual hour of the test environment, came after 50 minutes [@scc-assumptions].
4. **Look at reserved capacity again in February 2028,** with the figures of a complete year.

For every new agent, the finance partner will ask one question before the start: **what can repeat itself here, and what counts the repetitions?**
