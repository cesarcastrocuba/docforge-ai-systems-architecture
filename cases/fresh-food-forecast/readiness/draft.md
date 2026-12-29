---
title: "Production Readiness Review: Fresh-Food Forecast"
subtitle: "From 60 stores to 120, with one new question in every pillar: which failure would make this figure look better?"
doc_type: "readiness"
service: "Fresh-food forecast 2.0: nightly quantities and orders for about 2,000 products"
review_date: "2027-09-10"
launch_date: "2027-09-13"
decision: "go-with-conditions"
reviewers:
  - "Head of store operations"
  - "Demand planning lead"
  - "Forecasting team lead"
  - "AI platform team"
  - "Finance partner"
  - "Two store managers, one of them the author of the letter"
language: "en"
date: "2027-09-10"
diagram_style: classic
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Solution architect of the forecast"
  reviewers:
    - "Evaluation lead"
  approvers:
    - "Head of supply chain"
  history:
    - version: "1.0.0"
      date: "2027-09-10"
      author: "Solution architect of the forecast"
      changes: "Review for the step to 120 stores; conditions for the step of 18 October"
---

# Summary and Decision {#sec-summary_and_decision}

**Go, with conditions, for 60 more stores on Monday, 13 September 2027.** The step of 18 October, to 168 stores, is not approved today. The last twelve stores wait until January.

The forecast has ordered fresh food for 60 stores since February. In its first four months it made shelves emptier, and all its own measures improved [@fresh-handbook-9-6]. Version 2.0, live since 5 July, recognizes sold-out periods, estimates the demand behind them and orders slightly more at random in 2% of the combinations. In the eight weeks to 29 August, goods were available in 95% of the opening hours, and waste was 6.0% of sales [@fresh-handbook-9-6] [@fresh-assumptions].

Four things are not finished. Four small stores are still below 90% availability. The effect of the store agents' price cuts on the new estimate has not been tested. The report to the board of directors still measures the forecast against sales. And the simple method, to which a store returns, has supplied real stores for one day only.

<!-- standards -->

# Scope and Service Description {#sec-scope_and_service}

| | |
| :--- | :--- |
| **What it decides** | Quantities for three days, for about 2,000 products per store; the orders of the next day leave at 05:00 [@fresh-handbook-9-6] |
| **What it leaves to people** | Every quantity that differs from the usual one by more than 20%, with a reason [@fresh-handbook-9-6] |
| **Size** | 1.1 million quantities a night, calculated for all 180 own stores since January 2026; orders follow them in 60. The 40 acquired stores follow after January 2028, with 1.3 million quantities in all [@fresh-handbook-9-6] [@fresh-assumptions] |
| **Data** | Three years of sales, weather and promotions; totals per store, no personal data [@fresh-handbook-5-6] |
| **Substitute** | Same weekday, corrected; for weeks with a public holiday, the same day of the year before [@fresh-governance-7-5] |
| **Store agents** | In 24 stores, agents place the orders. They still read version 1 of this forecast and change to version 2.0 with the step of 18 October [@fresh-assumptions] |
| **Not part of this review** | The mandates of the store agents; staff planning |

: The service in seven lines {#tbl-service}

@fig-night shows the parts. The estimate of demand stands between the tills and the forecast. The substitute reads the same estimate, because a simple method also learns from empty shelves.

```diagram
type: dataflow
id: fig-night
orientation: portrait
title: "What a quantity depends on"
alt: "Tills send the times of each sale to the check of data. Merchandising sends promotions and the weather service sends the forecast. The check passes data to the demand estimate, which marks sold-out periods and stores estimated demand. The nightly forecast reads estimated demand and sends quantities to the order rules. The rules send orders to suppliers and deviations above 20 percent to planners, who send back their decision."
elements:
  - {id: tills, kind: external, label: "Tills", at: [0, 1]}
  - {id: merch, kind: external, label: "Merchandising", at: [0, 0]}
  - {id: weather, kind: external, label: "Weather service", at: [0, 2]}
  - {id: check, kind: process, label: "Check of data", at: [1, 1]}
  - {id: estimate, kind: process, label: "Demand estimate", at: [2, 0]}
  - {id: demand, kind: store, label: "Estimated demand", at: [2, 1]}
  - {id: forecast, kind: process, label: "Nightly forecast", at: [2, 2]}
  - {id: rules, kind: process, label: "Order rules", at: [3, 1]}
  - {id: planner, kind: external, label: "Planner", at: [3, 0]}
  - {id: supplier, kind: external, label: "Suppliers", at: [3, 2]}
relations:
  - {from: tills, to: check, label: "Each sale with its time"}
  - {from: merch, to: check, label: "Promotions, 18:00"}
  - {from: weather, to: check, label: "Three days"}
  - {from: check, to: estimate, label: "Checked data"}
  - {from: estimate, to: demand, label: "Demand"}
  - {from: demand, to: forecast, label: "Three years"}
  - {from: forecast, to: rules, label: "Three quantiles"}
  - {from: rules, to: planner, label: "Above 20%"}
  - {from: planner, to: rules, label: "Decision"}
  - {from: rules, to: supplier, label: "Orders, 05:00"}
```

# Review Method {#sec-review_method}

The panel met on 8 and 10 September. It read the results of eight weeks and stood at two bakery counters at five in the afternoon. On 7 September, it followed the day on which one region ordered by the simple method. It asked for one night to be repeated from the stored inputs. The six pillars of the Well-Architected Framework give the order. For each measure, the panel asked one additional question: **which failure would also improve it?**

| Measure | A failure that improves it | Measure that stands beside it |
| :--- | :--- | :--- |
| Waste | Empty shelves | Availability |
| Forecast error | A forecast that limits what can be sold | Error where slightly more was ordered |
| Availability | Ordering far too much | Waste |
| Few interventions by planners | Planners who have given up | Share of interventions that helped |
| Few complaints by stores | Managers who no longer write | Five calls a week to stores that did not write |

: Every measure has a flattering failure [@fresh-assumptions] {#tbl-flattering}

No single line of @tbl-flattering is new to anybody on the panel. In May, we had only the left column of the first two.

## Results since 5 July {#sec-results}

| | 96 stores of the planners | 60 stores, February to May | 60 stores, 5 July to 29 August |
| :--- | ---: | ---: | ---: |
| Waste, share of sales | 7.8% | 5.4% | **6.0%** |
| Error against sales | 22% | 13% | 14% |
| Error against estimated demand | | | **16%** |
| Availability | 94% | 88% | **95%** |
| Combinations regularly sold out before 17:00 | 4% | 9% | 3% |

: Results; the figures of the 60 stores except the second and the last cell of the last column are the handbook's [@fresh-handbook-9-6], the others ours [@fresh-assumptions] {#tbl-results}

The 24 stores with store agents are in no column, because their agents place orders themselves. Availability is reconstructed from the times of the last sale in the same way for all stores.

| Region (stores) | Availability | Waste |
| :--- | ---: | ---: |
| A (14) | 96% | 5.8% |
| B (12) | 95% | 6.1% |
| C (13) | 95% | 5.9% |
| D (11) | 95% | 6.0% |
| E (10) | 94% | 6.3% |

: The 60 stores by region, 5 July to 29 August; every region is above the 92% that the business case demands [@fresh-assumptions] {#tbl-regions}

Eight weeks in summer are a short time. Strawberries and barbecue meat behave differently from soup vegetables. After the step of 13 September, 36 stores without forecast and without agents remain with the planners. They are the comparison until 18 October. Four of them test the simple method (condition 4). Twelve others, drawn by lot, keep the planners' quantities until the benefits check on 28 January 2028. We will not lose the comparison before the first winter again.

## The stores behind the average {#sec-stores}

| Availability, eight weeks | Stores | Remark |
| :--- | ---: | :--- |
| 95% and more | 41 | |
| 92% to under 95% | 11 | |
| 90% to under 92% | 4 | Fish counters with two deliveries a week |
| Under 90% | **4** | Small stores in towns, few pieces per product |

: The 60 stores by availability [@fresh-assumptions] {#tbl-stores}

In a store that sells three pieces of a product a day, one piece more is a third more. The rule on package sizes then decides, and not the forecast. For these four stores, planners set the smallest order by hand until a rule for small packages exists.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

**Reliability** passes with evidence from two real days. On Tuesday, 25 May, the forecast was switched off in one region, and only the regional manager knew. After forty minutes a store called. The planners used the values of last week, and nobody had thought of the public holiday on Thursday. The stores had 6% more waste on that day, and the substitute has had a rule for holidays since [@fresh-governance-7-5] [@fresh-assumptions].

On Tuesday, 7 September, the same region ordered by the simple method on purpose, for the first time with estimated demand. The orders left at 04:35. Availability was 94% and waste 7.2% [@fresh-assumptions]. One day in one region proves that the switch works. It does not prove that this method keeps shelves full in the long run.

**What the estimate still hides.** Until August, the estimate of demand was 4% too low, measured where slightly more had been ordered. A forecast that lay 1% below this estimate therefore lay at least 5% below real demand. "At least", because one in nine of the larger orders was sold out as well. The estimate is now raised every week from this sample, and the distance was 2% in the last week. The order itself lies higher, at the quantile of its product group.

**Operational excellence** depends on a contract that has already failed once. In March 2026, merchandising recorded promotions with the day of planning. All checks passed, and the forecast became worse by a third [@fresh-governance-17-2]. Meaning now belongs to the contract. The check of distributions has also proved itself: it found 14 stores with a doubled share of days without bread sales, where a bakery was being renovated [@fresh-handbook-5-4].

**Security** asks a question that we once forgot: who else reads the numbers? In spring 2026, regional offices had planned working hours with them in 96 stores. In bad weather the forecast was too low, and employees lost hours. That use was stopped and examined on its own [@fresh-governance-12-6]. The panel wants the list of readers before each step.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

The panel attaches four conditions. The last one covers two items:

1. **PE-03, small stores.** In stores with fewer than five pieces a day for most products, planners set the smallest order. The step of 13 September contains nine such stores, and they start with this rule. In the four weak stores it has been in force since 31 August and brought availability to 91% in ten days. A lasting rule for small packages is due on 29 October, from the forecasting team.
2. **OE-04, price cuts.** Goods sold out after a price cut must not look like high demand. In May, two store agents built exactly this loop with salmon [@fresh-governance-19-6]. Sales at reduced prices have been marked since June. Whether the new estimate respects the mark is tested in a simulation with six months of data, **before 18 October**. The 24 stores with agents belong to the last step for this reason.
3. **PE-05, the board's figure.** The quarterly report compares the calculated quantities with sales in all 180 own stores, also where planners or agents place the orders. For July and August it already shows an improvement from 17% to 15%, and we cannot explain it. In our 60 stores, the same figure rose from 13% to 14%. The forecasting team explains the difference by 29 October. The panel asks the AI governance office for a note in the October report, by 6 October, and for availability beside the error from the next quarter on.
4. **RE-04 and RE-05, the way back.** Four of the stores that wait order by the simple method from 13 September on, for four weeks. They must keep at least 93.3% available, the point at which this method loses its advantage over the planners. Until their result is known, a region that goes back receives the planners' quantities. On 9 September, planners supplied the ten stores of region E from one night to the next. They can do this for one region. A second one at the same time would receive the simple method.

One item belongs to another document. The evaluation of the methods misses a newer foundation model. The forecasting team tests it from 27 September, and the result is on the table on 14 October.

**An objection on the record.** The store manager who had written the letter asked for four more weeks, until autumn goods are on the shelves. The panel did not follow. In the stores that wait, the planners' quantities cause more waste each week, and no more availability. We answer the objection with the comparison group and with a lower barrier for stopping.

# When a Store Goes Back {#sec-steps}

```diagram
type: steps
id: fig-steps
orientation: portrait
title: "Four steps, and what each one had to show"
alt: "Step 1, October 2026, 12 stores: error and waste. Step 2, February 2027, 60 stores: error and waste, and this was not enough. Step 3, 13 September 2027, 120 stores: waste and availability in every region. Step 4, 18 October 2027, 168 stores: the same, and the simulation with price cuts; the last twelve stores follow after the benefits check in January 2028."
items:
  - {label: "October 2026", text: "12 stores. Asked for error and waste"}
  - {label: "February 2027", text: "60 stores. Asked for the same two"}
  - {label: "13 September", text: "120 stores. Waste and availability"}
  - {label: "18 October", text: "168 stores. Also the test with price cuts; twelve wait"}
```

| Signal | Level | What happens | Who decides |
| :--- | :--- | :--- | :--- |
| Availability in a region | Under 92% for two weeks | The region goes back from the next night | Head of store operations |
| Availability in a store | Under 90% for four weeks | Planners set the quantities | Demand planning lead |
| Waste in a region | Over 7.0% for two weeks | Step stops, cause within a week | Head of supply chain |
| Middle of the forecast below demand, in the 2% sample | More than 3% in a product group for four weeks | Learning stops, cause within a week | Forecasting team lead |
| Error of the demand estimate | Over 10% where slightly more was ordered | Learning stops, last good model stays | Forecasting team lead |
| Forecast against the simple method | Less than three points better for four weeks | Review of the method | Solution architect |
| Nightly run | No result at 04:20 | Simple method, automatically | Nobody; planners are informed |

: Signals and their consequences [@fresh-assumptions] {#tbl-signals}

The 92% is not a round number by accident. It is a limit with a margin. For a single region, the forecast is worth no more than the simple method at 91.5% and no more than the planners at 90.8%, by the figures of the business case.

**Rollback.** One switch per store, region or all. The change takes effect with the next run, and the planners' spreadsheets are kept in use for one product group each week [@fresh-governance-8-3] [@fresh-assumptions].

**What blocks a step.** An open item with high risk and the status "not met" is a no-go. One with the status "partial" needs a condition with a date.

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| Head of supply chain | Go for 120 stores; 18 October decided on 14 October |
| Head of store operations | Go; stops a region without asking anybody |
| Demand planning lead | Go; PE-03 and RE-05 owned |
| Forecasting team lead | Go; OE-04 and RE-04 owned |
| Finance partner | Go; gain in availability counted by half |
| AI platform team | Go; the technical switch works in both directions |
| Store managers | One go; one objection to the date, recorded above |

: Decisions on 10 September 2027 {#tbl-signoff}

The panel meets again on 14 October, with the same checklist and the results of the first weeks.
