---
title: Our best figures were our worst weeks
summary: A forecast for fresh food reaches 60 stores with less waste and a smaller error every month, while the bread is sold out by four in the afternoon. Three documents show how a system learned from the shelves it had emptied, and what has to be measured beside success.
source:
  title: AI Systems Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch09-predictive-ml-solutions.qmd
  section: "5.4, 9.1, 9.4, 9.6"
---
# Our best figures were our worst weeks

This is the brief the solution architect of the fresh-food forecast works from. Facts marked
*(handbook 9.6)* or similar come from the section of the *AI Systems Architecture Handbook* named in
brackets, and *(governance 7.5)* from the *Enterprise AI Governance Handbook*. Figures marked
*(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs about 220 stores, 180 of its own and 40 from an acquired chain. It orders
about 2,000 fresh products for each of them every day *(handbook 9.6)*. Forecasting is one of three capabilities that its AI strategy chose to redesign
with a model of its own. The AI governance case
[Twelve uses and one budget](https://github.com/cesarcastrocuba/docforge-enterprise-ai-governance/blob/main/cases/portfolio-funding/case.md)
tells how the use was funded. This case follows the system from October 2025 to October 2027.

## 2. Business context and drivers

- **Waste.** Fresh food worth 7.8% of sales is thrown away *(handbook 9.6)*.
- **Work.** Fourteen planners prepare the quantities with spreadsheets *(handbook 9.6)*.
- **A gap that nobody measures.** Empty shelves are estimated and appear in no report
  *(handbook 9.6)*. The brief said so in one line, and the first versions of the
  evaluation and of the business case passed over it.

## 3. Current state

| Area | October 2025 |
| --- | --- |
| Error of the planners' quantities | 22% *(handbook 9.6)* |
| Data complete, orders sent | 02:00 and 05:00 *(handbook 9.6)* |
| Bakeries | Firm order at 22:00, change of up to 10% at midnight *(governance 7.4)* |
| Data on promotions | Kept by merchandising for its own reports; no agreement on their meaning *(assumed)* |

## 4. The problem

*How do you judge a forecast whose orders decide what can be sold?* Sales are the only record of
demand that a store keeps, and they end at the last loaf.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| A better quantity | Forecast error, first day | 22% | 15% *(target from the governance examples)* |
| Less waste | Waste as a share of sales | 7.8% | 6.5% at first, 6.0% since September 2027 *(targets assumed)* |
| Full shelves | Share of opening hours with goods available | Not measured | None until July 2027, then 95% *(assumed)* |
| Time for exceptions | Planners' time on routine orders | 70% | Under a third *(baseline governance 8.3; target assumed)* |

The third line was added in July 2027. Its absence is the subject of this case.

## 6. Scope

**In scope:** forecast and order quantities for fresh food in the 180 own stores, from the choice of
the method to the last step of the introduction. The 40 acquired stores have used the group's tills
only since 2026, and the forecast needs three years of sales. They join after the benefits check of
January 2028 *(assumed)*.

**Out of scope:** the order proposals that employees confirm and the store agents that followed them.
Both have read this forecast in 24 other stores. Their stories are told in the governance examples.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of supply chain | Less waste, full shelves | Sponsor; signs targets (A) |
| Investment committee | A return that finance can confirm | Releases the money (A) |
| Solution architect of the forecast | A system that can be judged | Authors the documents (R) |
| Forecasting team | Clean data, time for one method | Builds and operates (R) |
| Demand planning lead | Exceptions that a planner can handle | Decides quantities above the limit (R) |
| Head of store operations | No complaint about empty shelves | May stop a step (C, veto) |
| Finance partner | Benefits that appear in the accounts | Confirms the calculation (C) |

## 8. Requirements

1. Choose a method with evidence from our own data and against a simple benchmark.
2. State what the forecast is worth, including what it can cost.
3. Decide step by step which stores follow the forecast, and when they stop following it.

## 9. Constraints

- Orders leave by 05:00, whatever happens to the calculation *(handbook 9.6)*.
- An own model on rented infrastructure *(handbook 9.6)*.
- No change to live systems from mid-November to early January *(assumed)*.
- Totals per store only, no data on employees or customers *(handbook 5.6)*.

## 10. Assumptions and open questions

The calendar, the results by product group, the sales figures behind the money and the details of the
review are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architect

1. A **technology evaluation** of the forecasting methods.
2. A **business case** for the introduction.
3. A **readiness review** before the step to 120 stores.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Technology evaluation | Requirement 1 | 14 November 2025 | 20 August 2027 |
| Business case | Requirement 2 | 22 January 2027 | 3 September 2027 |
| Readiness review | Requirement 3 | 10 September 2027 | 10 September 2027 |

## Trade-offs accepted

- The measured error rises from 13% to 16%, because it now includes people who left without bread
  *(handbook 9.6)*.
- Waste settles at 6.0% and not at 5.4% *(handbook 9.6)*.
- In 2% of the combinations of store and product, the system orders slightly more at random. That
  costs some waste and buys the only look at demand beyond the last piece *(handbook 9.6)*.
- The steps after 60 stores came three months later than planned, and twelve stores wait until January 2028
  so that a comparison remains *(assumed)*.

## What happened

- **January to September 2026.** The forecast ran beside the planners. Its error was 17%, two points
  more than in the comparison. The comparison had used promotions as they finally took place, and the
  nightly run knew them only as planned *(17% from the governance examples; cause assumed)*.
- **October 2026 to January 2027.** Twelve stores ordered by the forecast. Waste fell from 7.8% to
  6.1%, with an error of 15% *(handbook 9.6)*.
- **February to May 2027.** Sixty stores. Waste fell to 5.4% and the error to 13%, and the project was
  considered the best in the portfolio *(handbook 9.6)*.
- **1 June 2027.** A store manager wrote about rye bread. The forecast was 22 and the sales were 22
  *(handbook 9.6; date assumed)*.
- **5 July 2027.** Three corrections went live. Availability rose from 88% to 95%, and the forecast
  "was better than ever" with a larger error *(handbook 9.6; date assumed)*. Between the letter and that day,
  planners set the critical quantities by hand *(assumed)*.
- **Afterwards.** The step to 120 stores began on 13 September 2027 and the step to 168 on 18 October.
  Twelve stores kept the planners' quantities as a comparison through the winter. The simulation with
  price cuts had passed at the second attempt, the simple method had kept 94% available in its four test
  stores and passed, and the comparison with a newer model had changed nothing *(all assumed)*. Planners now spend
  20% of their time on routine orders *(governance 8.3)*. The report to the board of directors showed an error of 15% after 17% *(governance examples)*,
  still against sales and without the note that the readiness review had asked for *(assumed)*. In its own quarterly report the team wrote: "Our best figures were our worst weeks"
  *(handbook 9.6)*.

## Provenance

The facts come from Sections 5.4, 5.6, 9.1, 9.4 and 9.6 of the *AI Systems Architecture
Handbook* and from Sections 7.4, 7.5, 8.3, 12.6, 17.2 and 19.6 of the *Enterprise AI Governance Handbook*.
Funding, dates of release and the figures of the board report agree with the AI governance examples.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [One view of stock, from strategy to code](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/stock-visibility/index.html)
- *Data architecture cases*: [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html)
