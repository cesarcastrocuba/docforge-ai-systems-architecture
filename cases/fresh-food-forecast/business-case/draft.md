---
title: "Business Case: The Fresh-Food Forecast"
subtitle: "A return that was reported in May, a loss that was found in June, and the case for 180 own stores calculated again"
doc_type: "business-case"
proposal: "Let the orders of all 180 own stores follow the fresh-food forecast, with availability measured beside waste"
stage: "fbc"
sponsor: "Head of supply chain"
currency: "EUR thousand"
discount_rate: 3.5
version: "1.1.0"
status: "Approved"
owner: "Solution architect of the forecast"
language: "en"
date: "2027-09-03"
diagram_style: classic
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Solution architect of the forecast"
  reviewers:
    - "Finance partner"
    - "Head of store operations"
    - "Demand planning lead"
  approvers:
    - "Investment committee"
  history:
    - version: "1.0.0"
      date: "2027-01-22"
      author: "Solution architect of the forecast"
      changes: "Introduction in all stores after the pilot in twelve; waste as the only benefit"
    - version: "1.1.0"
      date: "2027-09-03"
      author: "Solution architect of the forecast and finance partner"
      changes: "Written again after the letter of 1 June 2027: lost sales counted, availability as an objective, comparison with stores that planners supply, a level at which the introduction ends. Replaces version 1.0.0, whose figures stand in Section 2"
---

# Executive Summary {#sec-executive_summary}

The committee is asked to continue the introduction of the fresh-food forecast from 60 to all 180 own stores, for **100,000 euros once** and **302,000 euros a year**.

You approved this in January. We ask again because that case was wrong. It counted the waste that we avoid and not the sales that we lose. In the first four months, 60 stores avoided waste worth 240,000 euros and lost a margin of 340,000 [@fresh-handbook-9-6] [@fresh-assumptions]. **What we reported in May as the best project of the portfolio had cost us money.**

The cause is known and corrected since 5 July. Waste now stands at 6.0% of sales against 7.8% before, and goods are available in 95% of the opening hours, against 88% in spring [@fresh-handbook-9-6]. The stores of the planners reach 94% [@fresh-assumptions].

On these figures, the forecast brings about **1.6 million euros a year**, or 1.3 million after its running cost. Its value over the five years after the start is about 5.5 million. The estimate for availability is the weak part, so we count only half of its gain. Without any gain, 4.5 million would remain. For the 24 stores with store agents, we count nothing yet.

The average has exceptions. Four of the 60 stores, all of them small, were below 90% availability in the eight weeks since July. The readiness review decides how they are supplied.

**One figure can end this:** if a region falls below 92% availability for two weeks, it leaves the forecast. It returns to the planners' quantities, and to the simple method as soon as this has proved itself. At this level, nearly all of the benefit is gone (@sec-edge).

<!-- standards -->

# Strategic Case {#sec-strategic_case}

Forecasting is one of three capabilities that the AI strategy chose to redesign. Development cost 520,000 euros in the first year [@fresh-handbook-9-6]. That money is spent and plays no part in the decision below.

## What version 1.0.0 said {#sec-first}

In the pilot of 12 stores, waste fell from 7.8% to 6.1% of sales. The error of the forecast was 15%, against 22% for the planners [@fresh-handbook-9-6]. In January we applied the 1.7 points to all stores.

| | January 2027 | First four months, 60 stores | This version |
| :--- | :--- | :--- | :--- |
| Waste, share of sales | 6.1% expected | 5.4% | 6.0% |
| Error of the forecast | 15% | 13% | 16%, against estimated demand |
| Availability | "Not measured", in a footnote | 88%, found in June | 95% |
| Yearly benefit | 1,530 in 180 stores | **−900** at that rate in 180 stores | 1,625 in 156 stores |

: Three views of the same system, money in thousand euros; the shares are the handbook's [@fresh-handbook-9-6], the money ours [@fresh-assumptions] {#tbl-three}

Three reviewers and this committee read the footnote. The head of store operations asked how empty shelves would be noticed. The minutes record the answer: "Store managers will tell us." The manager who wrote in June had raised the quantity by hand several times. The system had lowered it again the week after, and nobody counted that as telling us [@fresh-handbook-9-6] [@fresh-assumptions].

## Why good figures got better {#sec-loop}

The forecast learned from sales. On a strong day, 30 loaves were available and 38 people wanted one. The record said "demand: 30". On a weaker day 26 were sold, the average fell, and so did the next order [@fresh-handbook-9-6].

```diagram
type: cycle
id: fig-loop
title: "How a forecast makes itself come true"
alt: "Cycle in four steps: fewer loaves are ordered; the shelf is empty by four in the afternoon; the record shows sales equal to the order; the average falls and the next order is smaller. Waste and error fall in every round."
items:
  - {label: "Order", text: "A little below demand"}
  - {label: "Shelf", text: "Empty by four in the afternoon"}
  - {label: "Record", text: "Sold: exactly the forecast"}
  - {label: "Learning", text: "Average falls, next order is smaller"}
```

In each round of @fig-loop, waste falls and the error falls. Both are also what a success looks like. Only a measure from outside the circle can tell the difference.

## What we want to achieve {#sec-objectives}

<!-- spending-objectives -->

The second objective guards the first. The third guards both, because the forecast must not become good by ordering for few products only.

**In scope:** order quantities for about 2,000 fresh products in the 180 own stores. **Out of scope:** the store agents in 24 stores, which read the forecast and have a mandate and a budget of their own [@fresh-governance-19-6]. Also out of scope are the 40 acquired stores, which lack three years of sales on the group's tills. They join after the benefits check of January 2028, with a calculation of their own [@fresh-assumptions].

**Dependencies:** the list of promotions, closed at 18:00; the time of each sale from the tills; the readiness review before each step.

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

<!-- options-longlist -->

The short list holds the two benchmarks, doing nothing and doing the minimum, and the option that meets all five factors. We keep O-3 on it although it fails the first factor, because the careful choice deserves a calculation.

## What a point is worth {#sec-points}

The goods in the forecast have sales of about 150 million euros a year. They are bought for 60% of their price [@fresh-assumptions].

| | Calculation | A year, 180 stores | A year, 156 stores |
| :--- | :--- | ---: | ---: |
| One point of waste | 1% of 150 million, at the purchase price of 60% | 900 | 780 |
| One point of availability | 340 for six points in 60 stores and four months, times nine | 510 | 442 |

: Value of one percentage point in thousand euros [@fresh-assumptions] {#tbl-points}

The six points are the distance between 88% in the stores with the forecast and 94% in the 96 stores that planners supply. The 24 stores with store agents belong to neither group. The 48 stores that joined in February had also stood at 94% in January, reconstructed from the times of the last sale. **The twelve pilot stores had already fallen to 91% by then** [@fresh-assumptions].

A point of availability is worth less than a point of sales, because the shelf is mostly empty in the evening and some customers take another product. This value is an estimate. The one for waste comes from the ledger.

## The preferred option {#sec-preferred}

**The 24 stores with store agents count as zero.** Their agents place the orders and will go on doing so. Today they read version 1 of the forecast. On 18 October they change to the corrected version. Their waste is already 12% lower than before the agents came [@fresh-assumptions]. What the corrected forecast adds there, nobody knows before the joint simulation. The benefit below is that of the other 156 stores.

| Benefit in 156 stores | Points | Full value | Counted |
| :--- | ---: | ---: | ---: |
| Waste, 7.8% to 6.0% | 1.8 | 1,404 | 1,404 |
| Availability, 94% to 95% | 1.0 | 442 | 221 |
| **Total a year** | | **1,846** | **1,625** |

: Yearly benefit in thousand euros [@fresh-assumptions] {#tbl-benefit}

The finance partner made the rule: a **gain** that rests on an estimate counts half, and a **loss** that rests on an estimate counts in full.

| Recurring cost | Euros a year |
| :--- | ---: |
| Technical operation, 6,000 a month | 72,000 |
| Two and a half people for data and model | 230,000 |
| **Total** | **302,000** |

: Recurring cost; the operation is the handbook's figure [@fresh-handbook-9-6], the people are ours [@fresh-assumptions] {#tbl-cost}

The cost hardly depends on the number of stores; at 60 stores it would be 290,000 euros. That is why staying at 60 stores is the weaker choice, although it is the more careful one.

Three planners have moved to other tasks, and the remaining eleven treat the exceptions [@fresh-handbook-9-6]. **We claim no saving for this.** The three still work for us. The eleven found more errors in promotions than fourteen did before, since they have time to look [@fresh-governance-8-3].

In the first year, October 2027 to September 2028, the benefit is 80,000 euros smaller. A store brings about 10,400 euros a year. Twelve stores wait for four months, which costs about 40,000 euros. The other 40,000 are the days before 18 October and a month in which each new store reaches only half of the effect. The twelve are the only way to know in winter what the forecast is worth.

The simple method needs the estimate of demand as well, since it also reads sales. We give it 100,000 euros a year for this and for its operation. We assume that it keeps shelves as full as the planners do. The readiness review is asked to test this for several weeks.

<!-- economic-appraisal -->

The discount rate of 3.5% is the one of our earlier business cases. The appraisal adds 20% to every cost of the three active options, because our first case was too sure of itself. We add nothing for the benefits there. They rest on eight summer weeks in 60 stores, and @sec-edge shows what happens if they turn out smaller.

The simple method is no straw man. It earns 0.8 million at a third of the cost, and it is what each store falls back to.

## Where the case breaks {#sec-edge}

| If this happens in the 156 stores | Yearly net | Judgement |
| :--- | ---: | :--- |
| As expected | 1,323 | |
| Availability only equal to the planners', 94% | 1,102 | Still good |
| Waste improves by 1.0 point and not by 1.8; availability as the planners' | 478 | Still pays |
| Store agents take over 60 more stores, and 96 remain | 698 | Still pays; see @tbl-risks |
| Availability at **92%**, waste as expected | 218 | As much as the simple method, 212 |
| Availability at 91.5% | 0 | Nothing is left |
| As in spring 2027: 88%, with waste at 5.4% | −1,082 | Worse than doing nothing |

: The case under other results, thousand euros a year [@fresh-assumptions] {#tbl-edge}

**Why the limit is 92%.** If all stores returned, the simple method would earn as much from this level on. If a single region returns, its running cost remains. The forecast then equals the simple method at about 91.5%, and the planners' quantities at about 90.8%. The limit is therefore set above both on purpose. It leaves room for a value that we only estimate, and customers notice empty shelves before finance does.

**The simple method has a limit too, and it is higher.** It saves less waste, so it can afford fewer empty shelves. Against the planners its gain of 312,000 euros a year is used up at 93.3%. It has kept 94% so far, in a small test. Below 93.3% a region is better off with the planners.

The last line describes the state that our reports called the best. Its waste is the lowest in the table.

# Commercial Case {#sec-commercial_case}

Little is bought. Computing time comes from the existing cloud agreement and is paid by use. The weather data have a yearly contract, now with a promise on the age of each delivery. The foundation model for new products runs in our own environment and causes no fee per call [@fresh-assumptions].

Two agreements are inside the company. Merchandising closes the list of promotions at 18:00 and announces changes to nine fields three weeks ahead [@fresh-governance-17-2]. The bakeries receive a firm order at 22:00 and may decline the change of up to 10% at midnight [@fresh-governance-7-4]. For bread the forecast of the night before must therefore be good enough.

# Financial Case {#sec-financial_case}

| Budget year | Cost | Paid by |
| :--- | ---: | :--- |
| 2026/27, September | 100 | AI budget, remainder of the introduction |
| From 2027/28 | 302 a year | Supply chain |

: Cost by year and payer, thousand euros [@fresh-assumptions] {#tbl-payers}

The 100,000 euros pay for training in 120 stores, the connection of their tills and the simulation with the store agents.

**A correction in the accounts.** Finance had confirmed 240,000 euros of avoided waste for February to May. That was right, as a figure about waste. Since July the lost margin stands beside it, marked as an estimate.

| Period, 60 stores | Avoided waste | Lost margin | Result |
| :--- | ---: | ---: | ---: |
| 1 February to 31 May | 240 | −340 | −100 |
| 1 June to 4 July | 40 | −50 | −10 |
| **Before the correction** | **280** | **−390** | **−110** |

: The benefit before the correction, thousand euros, without running cost [@fresh-assumptions] {#tbl-accounts}

From 9 June to 4 July, planners set the quantities by hand for the 9% of combinations that had sold out early. This brought availability to 92% within a week and cost the eleven planners almost all their time for exceptions [@fresh-assumptions].

# Management Case {#sec-management_case}

| Role | Person responsible | Answers for |
| :--- | :--- | :--- |
| Sponsor | Head of supply chain | The result: waste **and** availability |
| Benefits owner | Head of store operations | Confirms availability; may stop a step |
| System owner | Forecasting team lead | Quality, nightly run, correction for empty shelves |
| Exceptions | Demand planning lead | Quantities that differ by more than 20% |
| Calculation | Finance partner | The rule on gains and losses |

: Who answers for what [@fresh-assumptions] {#tbl-roles}

The first two lines are new. In January one person answered for waste, and nobody for the shelf.

| When | What | Condition |
| :--- | :--- | :--- |
| 10 September 2027 | Readiness review for the step to 120 stores | Conditions of the review |
| 13 September 2027 | 60 more stores | No region below 92% availability |
| 18 October 2027 | 48 more stores, among them the 24 with store agents | Joint simulation passed |
| Mid-November to early January | No change | |
| 28 January 2028 | Benefits check with this committee, then the last twelve stores, drawn by lot | @tbl-three and @tbl-edge with new figures |

: Plan [@fresh-assumptions] {#tbl-plan}

| Risk | Response |
| :--- | :--- |
| The estimate of demand is wrong | Compared every week with the 2% of combinations in which slightly more is ordered at random |
| Stores differ: a good average hides a small store | Availability per store; the ten weakest are named in each report |
| Store agents take over more stores, which then leave this calculation | At 96 stores the case still pays (@tbl-edge); each request for more agent stores names what it takes from this benefit |
| The next blind measure | Each report answers one question: which failure would also improve this figure? |
| Attention fades after the last step | The benefits check stays on the committee's agenda until January 2029 |

: Main risks [@fresh-assumptions] {#tbl-risks}

**What we would do differently.** The pilot had twelve stores with the forecast and 168 without. The comparison we needed was there from the first day, and in January it would have shown 91% against 94%. It would have taken an analyst two days, and we asked for it only when the letter had arrived [@fresh-assumptions].
