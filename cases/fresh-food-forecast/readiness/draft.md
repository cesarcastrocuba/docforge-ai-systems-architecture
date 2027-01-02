# Production Readiness Review: Fresh-Food Forecast

*From 60 stores to 120, with one new question in every pillar: which failure would make this figure look better?*

2027-09-10
<a id="sec-summary_and_decision"></a>

# Summary and Decision

**Go, with conditions, for 60 more stores on Monday, 13 September 2027.** The step of 18 October, to 168 stores, is not approved today. The last twelve stores wait until January.

The forecast has ordered fresh food for 60 stores since February. In its first four months it made shelves emptier, and all its own measures improved [1]. Version 2.0, live since 5 July, recognizes sold-out periods, estimates the demand behind them and orders slightly more at random in 2% of the combinations. In the eight weeks to 29 August, goods were available in 95% of the opening hours, and waste was 6.0% of sales [1] [2].

Four things are not finished. Four small stores are still below 90% availability. The effect of the store agents' price cuts on the new estimate has not been tested. The report to the board of directors still measures the forecast against sales. And the simple method, to which a store returns, has supplied real stores for one day only.

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

<a id="tbl-service"></a>**Table 1.** The service in seven lines

| | |
| :--- | :--- |
| **What it decides** | Quantities for three days, for about 2,000 products per store; the orders of the next day leave at 05:00 [1] |
| **What it leaves to people** | Every quantity that differs from the usual one by more than 20%, with a reason [1] |
| **Size** | 1.1 million quantities a night, calculated for all 180 own stores since January 2026; orders follow them in 60. The 40 acquired stores follow after January 2028, with 1.3 million quantities in all [1] [2] |
| **Data** | Three years of sales, weather and promotions; totals per store, no personal data [3] |
| **Substitute** | Same weekday, corrected; for weeks with a public holiday, the same day of the year before [4] |
| **Store agents** | In 24 stores, agents place the orders. They still read version 1 of this forecast and change to version 2.0 with the step of 18 October [2] |
| **Not part of this review** | The mandates of the store agents; staff planning |

[Figure 1](#fig-night) shows the parts. The estimate of demand stands between the tills and the forecast. The substitute reads the same estimate, because a simple method also learns from empty shelves.

<a id="fig-night"></a>

![Tills send the times of each sale to the check of data. Merchandising sends promotions and the weather service sends the forecast. The check passes data to the demand estimate, which marks sold-out periods and stores estimated demand. The nightly forecast reads estimated demand and sends quantities to the order rules. The rules send orders to suppliers and deviations above 20 percent to planners, who send back their decision.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: What a quantity depends on

<a id="sec-review_method"></a>

# Review Method

The panel met on 8 and 10 September. It read the results of eight weeks and stood at two bakery counters at five in the afternoon. On 7 September, it followed the day on which one region ordered by the simple method. It asked for one night to be repeated from the stored inputs. The six pillars of the Well-Architected Framework give the order. For each measure, the panel asked one additional question: **which failure would also improve it?**

<a id="tbl-flattering"></a>**Table 2.** Every measure has a flattering failure [2]

| Measure | A failure that improves it | Measure that stands beside it |
| :--- | :--- | :--- |
| Waste | Empty shelves | Availability |
| Forecast error | A forecast that limits what can be sold | Error where slightly more was ordered |
| Availability | Ordering far too much | Waste |
| Few interventions by planners | Planners who have given up | Share of interventions that helped |
| Few complaints by stores | Managers who no longer write | Five calls a week to stores that did not write |

No single line of [Table 2](#tbl-flattering) is new to anybody on the panel. In May, we had only the left column of the first two.

<a id="sec-results"></a>

## Results since 5 July

<a id="tbl-results"></a>**Table 3.** Results; the figures of the 60 stores except the second and the last cell of the last column are the handbook's [1], the others ours [2]

| | 96 stores of the planners | 60 stores, February to May | 60 stores, 5 July to 29 August |
| :--- | ---: | ---: | ---: |
| Waste, share of sales | 7.8% | 5.4% | **6.0%** |
| Error against sales | 22% | 13% | 14% |
| Error against estimated demand | | | **16%** |
| Availability | 94% | 88% | **95%** |
| Combinations regularly sold out before 17:00 | 4% | 9% | 3% |

The 24 stores with store agents are in no column, because their agents place orders themselves. Availability is reconstructed from the times of the last sale in the same way for all stores.

<a id="tbl-regions"></a>**Table 4.** The 60 stores by region, 5 July to 29 August; every region is above the 92% that the business case demands [2]

| Region (stores) | Availability | Waste |
| :--- | ---: | ---: |
| A (14) | 96% | 5.8% |
| B (12) | 95% | 6.1% |
| C (13) | 95% | 5.9% |
| D (11) | 95% | 6.0% |
| E (10) | 94% | 6.3% |

Eight weeks in summer are a short time. Strawberries and barbecue meat behave differently from soup vegetables. After the step of 13 September, 36 stores without forecast and without agents remain with the planners. They are the comparison until 18 October. Four of them test the simple method (condition 4). Twelve others, drawn by lot, keep the planners' quantities until the benefits check on 28 January 2028. We will not lose the comparison before the first winter again.

<a id="sec-stores"></a>

## The stores behind the average

<a id="tbl-stores"></a>**Table 5.** The 60 stores by availability [2]

| Availability, eight weeks | Stores | Remark |
| :--- | ---: | :--- |
| 95% and more | 41 | |
| 92% to under 95% | 11 | |
| 90% to under 92% | 4 | Fish counters with two deliveries a week |
| Under 90% | **4** | Small stores in towns, few pieces per product |

In a store that sells three pieces of a product a day, one piece more is a third more. The rule on package sizes then decides, and not the forecast. For these four stores, planners set the smallest order by hand until a rule for small packages exists.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 6.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 6 | 5 | 1 | 0 | 83.3% |
| Security | 2 | 2 | 0 | 0 | 100.0% |
| Reliability | 5 | 3 | 2 | 0 | 60.0% |
| Performance efficiency | 7 | 5 | 2 | 0 | 71.4% |
| Cost optimization | 2 | 2 | 0 | 0 | 100.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **23** | **18** | **5** | **0** | **78.3%** |

**Reliability** passes with evidence from two real days. On Tuesday, 25 May, the forecast was switched off in one region, and only the regional manager knew. After forty minutes a store called. The planners used the values of last week, and nobody had thought of the public holiday on Thursday. The stores had 6% more waste on that day, and the substitute has had a rule for holidays since [4] [2].

On Tuesday, 7 September, the same region ordered by the simple method on purpose, for the first time with estimated demand. The orders left at 04:35. Availability was 94% and waste 7.2% [2]. One day in one region proves that the switch works. It does not prove that this method keeps shelves full in the long run.

**What the estimate still hides.** Until August, the estimate of demand was 4% too low, measured where slightly more had been ordered. A forecast that lay 1% below this estimate therefore lay at least 5% below real demand. "At least", because one in nine of the larger orders was sold out as well. The estimate is now raised every week from this sample, and the distance was 2% in the last week. The order itself lies higher, at the quantile of its product group.

**Operational excellence** depends on a contract that has already failed once. In March 2026, merchandising recorded promotions with the day of planning. All checks passed, and the forecast became worse by a third [5]. Meaning now belongs to the contract. The check of distributions has also proved itself: it found 14 stores with a doubled share of days without bread sales, where a bakery was being renovated [6].

**Security** asks a question that we once forgot: who else reads the numbers? In spring 2026, regional offices had planned working hours with them in 96 stores. In bad weather the forecast was too low, and employees lost hours. That use was stopped and examined on its own [7]. The panel wants the list of readers before each step.

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 7.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| OE-04 | Operational excellence | Does the demand estimate treat sales after a price cut correctly? | Partial | High | Forecasting team lead | 2027-10-13 |
| RE-05 | Reliability | Can planners supply a whole region from the next night? | Partial | High | Demand planning lead | 2027-10-13 |
| PE-03 | Performance efficiency | Is every store above 90% availability? | Partial | High | Demand planning lead | 2027-09-13 |
| RE-04 | Reliability | Has the substitute supplied real stores since it reads estimated demand? | Partial | Medium | Forecasting team lead | 2027-10-13 |
| PE-05 | Performance efficiency | Does every report show the forecast error together with availability? | Partial | Medium | AI governance office | 2027-10-06 |

The panel attaches four conditions. The last one covers two items:

1. **PE-03, small stores.** In stores with fewer than five pieces a day for most products, planners set the smallest order. The step of 13 September contains nine such stores, and they start with this rule. In the four weak stores it has been in force since 31 August and brought availability to 91% in ten days. A lasting rule for small packages is due on 29 October, from the forecasting team.
2. **OE-04, price cuts.** Goods sold out after a price cut must not look like high demand. In May, two store agents built exactly this loop with salmon [8]. Sales at reduced prices have been marked since June. Whether the new estimate respects the mark is tested in a simulation with six months of data, **before 18 October**. The 24 stores with agents belong to the last step for this reason.
3. **PE-05, the board's figure.** The quarterly report compares the calculated quantities with sales in all 180 own stores, also where planners or agents place the orders. For July and August it already shows an improvement from 17% to 15%, and we cannot explain it. In our 60 stores, the same figure rose from 13% to 14%. The forecasting team explains the difference by 29 October. The panel asks the AI governance office for a note in the October report, by 6 October, and for availability beside the error from the next quarter on.
4. **RE-04 and RE-05, the way back.** Four of the stores that wait order by the simple method from 13 September on, for four weeks. They must keep at least 93.3% available, the point at which this method loses its advantage over the planners. Until their result is known, a region that goes back receives the planners' quantities. On 9 September, planners supplied the ten stores of region E from one night to the next. They can do this for one region. A second one at the same time would receive the simple method.

One item belongs to another document. The evaluation of the methods misses a newer foundation model. The forecasting team tests it from 27 September, and the result is on the table on 14 October.

**An objection on the record.** The store manager who had written the letter asked for four more weeks, until autumn goods are on the shelves. The panel did not follow. In the stores that wait, the planners' quantities cause more waste each week, and no more availability. We answer the objection with the comparison group and with a lower barrier for stopping.

<a id="sec-steps"></a>

# When a Store Goes Back

<a id="fig-steps"></a>

![Step 1, October 2026, 12 stores: error and waste. Step 2, February 2027, 60 stores: error and waste, and this was not enough. Step 3, 13 September 2027, 120 stores: waste and availability in every region. Step 4, 18 October 2027, 168 stores: the same, and the simulation with price cuts; the last twelve stores follow after the benefits check in January 2028.](draft_files/diagram-2.svg)

Figure 2. Steps diagram: Four steps, and what each one had to show

<a id="tbl-signals"></a>**Table 8.** Signals and their consequences [2]

| Signal | Level | What happens | Who decides |
| :--- | :--- | :--- | :--- |
| Availability in a region | Under 92% for two weeks | The region goes back from the next night | Head of store operations |
| Availability in a store | Under 90% for four weeks | Planners set the quantities | Demand planning lead |
| Waste in a region | Over 7.0% for two weeks | Step stops, cause within a week | Head of supply chain |
| Middle of the forecast below demand, in the 2% sample | More than 3% in a product group for four weeks | Learning stops, cause within a week | Forecasting team lead |
| Error of the demand estimate | Over 10% where slightly more was ordered | Learning stops, last good model stays | Forecasting team lead |
| Forecast against the simple method | Less than three points better for four weeks | Review of the method | Solution architect |
| Nightly run | No result at 04:20 | Simple method, automatically | Nobody; planners are informed |

The 92% is not a round number by accident. It is a limit with a margin. For a single region, the forecast is worth no more than the simple method at 91.5% and no more than the planners at 90.8%, by the figures of the business case.

**Rollback.** One switch per store, region or all. The change takes effect with the next run, and the planners' spreadsheets are kept in use for one product group each week [9] [2].

**What blocks a step.** An open item with high risk and the status "not met" is a no-go. One with the status "partial" needs a condition with a date.

<a id="sec-sign_off"></a>

# Sign-off

<a id="tbl-signoff"></a>**Table 9.** Decisions on 10 September 2027

| Role | Decision |
| :--- | :--- |
| Head of supply chain | Go for 120 stores; 18 October decided on 14 October |
| Head of store operations | Go; stops a region without asking anybody |
| Demand planning lead | Go; PE-03 and RE-05 owned |
| Forecasting team lead | Go; OE-04 and RE-04 owned |
| Finance partner | Go; gain in availability counted by half |
| AI platform team | Go; the technical switch works in both directions |
| Store managers | One go; one objection to the date, recorded above |

The panel meets again on 14 October, with the same checklist and the results of the first weeks.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 9.6: Worked Example — Demand Forecasting for Fresh Food*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch09-predictive-ml-solutions.qmd
2. DocForge AI systems architecture examples (2026). *Our best figures were our worst weeks: illustrative assumptions (cases/fresh-food-forecast/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 5.6: Worked Example — The Data Flows of Two AI Systems*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch05-data-architecture-for-ai-systems.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 7.5: Business Continuity Without AI*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 17.2: Data Products and Data Contracts*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch17-data-and-knowledge-foundations.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 5.4: Data Quality, Lineage and Versioning*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch05-data-architecture-for-ai-systems.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 12.6: Worked Example — Classifying Forty-Seven AI Uses*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch12-ai-inventory-and-risk-tiering.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.6: Worked Example — Registering the First Store Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 8.3: Task and Job Redesign*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch08-workforce-skills-and-change.qmd
