---
title: "Technology Evaluation: Forecasting Fresh Food"
subtitle: "Four methods over 26 past weeks, a proven one chosen, and the yardstick that was wrong for all of them"
doc_type: tech-eval
question: "Which method should forecast three days of demand for 2,000 fresh products in 180 own stores, every night between 02:00 and 05:00?"
options:
  - "Same weekday, corrected"
  - "Foundation model for time series"
  - "Decision trees"
  - "Decision trees, foundation model for new products"
scale: "1-5"
recommendation: "Decision trees, foundation model for new products"
language: en
date: "2027-08-20"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Forecasting team"
  reviewers:
    - "Demand planning lead"
    - "AI platform team"
    - "Finance partner"
  approvers:
    - "Enterprise AI architect"
  history:
    - version: "1.0.0"
      date: "2025-11-14"
      author: "Forecasting team"
      changes: "Comparison over 26 past weeks, recommendation and triggers"
    - version: "1.1.0"
      date: "2027-08-20"
      author: "Solution architect of the forecast"
      changes: "Section 7 added: what the comparison could not see. In Sections 8 and 9, everything marked \"added\" is new. Sections 1 to 6 stay as approved in November 2025"
---

# Context and Question {#sec-context_and_question}

Every morning at 05:00, orders for about 2,000 fresh products leave for each of our 180 own stores. Fourteen planners prepare them with spreadsheets. Waste stands at 7.8% of sales [@fresh-handbook-9-6].

The AI strategy has decided that we build this forecast ourselves, on rented infrastructure. This document does not reopen that decision. It answers which **method** we build.

The question comes from the order and not from the model [@fresh-handbook-9-1]:

| The order needs | The forecast must |
| :--- | :--- |
| A quantity per store, product and day | Work at that level; a good total for a region is of no use |
| Goods for the next three days | Look three days ahead |
| Bread by 22:00 of the evening before | Be good enough one day earlier, from the run of the night before [@fresh-governance-7-4] |
| A decision at 05:00 on sales complete at 02:00 | Finish within three hours, with time for a second run |
| Fewer goods than demand on some days, more on others | Give a range and not one number |

: From the decision to the forecast [@fresh-handbook-9-1] [@fresh-handbook-9-6] {#tbl-decision}

That makes 2,000 products, 180 own stores and three days: about 1.1 million quantities a night. With the 40 acquired stores, it will be 1.3 million [@fresh-handbook-9-6].

<!-- standards -->

# Evaluated Options {#sec-options}

- **Same weekday, corrected.** Last week's sales of the same weekday, corrected for promotions. It costs almost nothing. It is the benchmark, and it will supply the quantities whenever a model fails.
- **Foundation model for time series.** A model trained by others on many series, used without training of our own. We tested one published in 2024 [@fresh-chronos]. It reads the series alone.
- **Decision trees.** One model over all stores and products, trained on three years of sales, weather and promotions. In the M5 competition with data of a large retailer, methods of this family won. Most teams there did not beat the best simple benchmark [@fresh-m5] [@fresh-handbook-9-1].
- **Decision trees, foundation model for new products.** The same, but a product without eight weeks of history gets its forecast from the foundation model.

Three families did not enter the comparison. A statistical model per series would mean 360,000 models to look after. **Neural networks** came within 0.6 points of the decision trees in an early experiment on bakery goods [@fresh-handbook-9-1] [@fresh-assumptions], and we have nobody with experience in operating them. A general language model is no calculator for quantities [@fresh-handbook-9-1].

# Criteria and Weights {#sec-criteria_and_weights}

**Two conditions come first.** An option must beat the planners. And a night must have room for two complete runs and the order rules before 05:00.

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Error in normal weeks | 30% | As the planners, 20% | About 16% | Under 12% |
| Error in promotion weeks | 25% | 35% and more | About 25% | Under 15% |
| New products | 10% | About 35% and more | About 30% | Under 20% |
| Cost and run time | 10% | No second run possible | Second run just possible | Minutes |
| Reason for a quantity | 10% | None | Influences can be listed | One sentence suffices |
| Effort to operate | 15% | Own research group | A shared specialist | None beyond a report |

: Criteria, weights and anchors [@fresh-assumptions] {#tbl-anchors}

The weights were agreed with the demand planning lead on 17 October 2025, before the first run [@fresh-assumptions].

# The Comparison {#sec-comparison}

**Period:** the 26 weeks from 21 April to 19 October 2025. For each week, a method was trained on what lay before it. **Measure:** the sum of all differences between forecast and sales, divided by all sales. Day 1 is the first day on which the ordered goods stand on the shelf. Days 2 and 3 and the range follow in @tbl-horizon. **Effort:** one week of calculation after four weeks of preparing data [@fresh-assumptions].

| Option | All weeks | Normal weeks | Promotion weeks | New products | Run |
| :--- | ---: | ---: | ---: | ---: | ---: |
| *Planners, for comparison* | *22%* | *20%* | *30%* | *36%* | |
| Same weekday, corrected | 21% | 19% | 31% | 38% | 4 min |
| Foundation model | 18% | 16% | 29% | 27% | 100 min |
| Decision trees | **15%** | 14% | 20% | 34% | 65 min |
| Trees, foundation model for new products | **15%** | 14% | 20% | 27% | 70 min |

: Results over 26 weeks. The errors for all weeks and the 70 minutes come from the handbook [@fresh-handbook-9-6], the rest is ours [@fresh-assumptions] {#tbl-results}

Promotion weeks make up about 17% of the quantities [@fresh-assumptions].

The benchmark deserves respect. A method with one line of arithmetic is one point better than fourteen people with spreadsheets. Whoever compares a model only with the planners would credit it with seven points. **Six of them belong to the model.**

| Product group (share of quantities) | Planners | Same weekday | Foundation | Trees |
| :--- | ---: | ---: | ---: | ---: |
| Fruit and vegetables (35%) | 21% | 20% | 17% | 14% |
| Dairy (25%) | 17% | 16% | 14% | 11% |
| Bakery (15%) | 22% | 24% | 20% | 17% |
| Meat (15%) | 26% | 23% | 20% | 17% |
| Fish (5%) | 32% | 30% | 27% | 22% |
| Ready meals (5%) | 32% | 28% | 24% | 20% |

: Error by product group; the bakery values except the foundation model are from the handbook [@fresh-handbook-9-1], the others ours [@fresh-assumptions] {#tbl-groups}

The order of the methods is the same in every group but one: in the bakery, the planners beat the simple method. They know which day a fair takes place.

The foundation model is weak on promotions [@fresh-handbook-9-6], because it does not see our calendar of promotions. It is the best choice where there is no series of our own.

| Option | Error on day 1 | Day 2 | Day 3 | Sales at or below the 50%, 65% and 80% quantile |
| :--- | ---: | ---: | ---: | :--- |
| Same weekday, corrected | 21% | 21% | 21% | No range |
| Foundation model | 18% | 19% | 20% | 48%, 60%, 72% |
| Trees, foundation model for new products | 15% | 16% | 17% | 51%, 64%, 78% |

: Three days and the range [@fresh-assumptions] {#tbl-horizon}

A good range is as important as a small error, because we order at a quantile. The trees come within two points of what they promise. The foundation model is too sure of itself: its 80% quantile suffices on 72% of days.

**Bread needs day 2.** Bakeries receive a firm order at 22:00, and may decline a change of up to 10% at midnight [@fresh-governance-7-4]. The quantity therefore comes from the run of the night before. The error for bakery goods is then 18% and not 17% [@fresh-assumptions].

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

| Criterion | Same weekday | Foundation | Trees | Trees and foundation |
| :--- | :--- | :--- | :--- | :--- |
| Normal weeks | 2: 19%, just better than the planners | 3: 16% | 4: 14% | 4: 14% |
| Promotions | 2: 31% | 2: 29% | 4: 20% | 4: 20% |
| New products | 1: 38% | 4: 27% | 1: 34% | 4: 27% |
| Cost and run time | 5: four minutes | 1: 100 minutes, no second run with the rules | 4: 65 minutes | 3: 70 minutes, two parts |
| Reason | 5: "as last Tuesday" | 2: no influences | 3: list of influences | 3: the same for almost all goods |
| Effort | 5: a report | 4: no training | 2: training, data checks | 2: the same and one interface more |

: Why each option scored as it did [@fresh-assumptions] {#tbl-rationale}

The foundation model misses the second condition. Two runs of 100 minutes and 20 minutes of rules do not fit between 02:00 and 05:00. It stays in the table as a comparison.

# Sensitivity Analysis {#sec-sensitivity_analysis}

| Weighting | Same weekday | Foundation | Trees | Trees and foundation |
| :--- | ---: | ---: | ---: | ---: |
| As agreed | 2.95 | 2.70 | 3.30 | **3.50** |
| All criteria equal | **3.33** | 2.67 | 3.00 | **3.33** |
| Promotions at 40% | 2.76 | 2.56 | 3.44 | **3.60** |
| Normal weeks at 45% | 2.75 | 2.76 | 3.45 | **3.61** |
| New products without weight | 3.17 | 2.56 | **3.56** | 3.44 |
| Effort at 30% | **3.31** | 2.93 | 3.07 | 3.24 |

: Totals under other weightings [@fresh-assumptions] {#tbl-sensitivity}

The table names the real opponent. It is not another model. If looking after a model weighs twice as much as we assumed, the **simple method wins**. A smaller retailer without a data team should take it, and spend the money on correct data about promotions.

The second part for new products is worth its interface as long as we list about 40 of them a month [@fresh-assumptions].

# What the Comparison Could Not See {#sec-blind}

*Added on 20 August 2027.*

Two things were wrong with our yardstick. We found the first in production within months and the second after a letter.

## Promotions as they were, not as they were known {#sec-leak}

In 2026 the forecast ran beside the planners with an error of 17% and not 15%. The reason was in our data. For the comparison we had taken promotions from the final records. At night, the system knows only the plan of that evening, and about a third of the promotions were still changed after it [@fresh-assumptions]. The test had used knowledge that did not exist at the time.

Merchandising now closes its list at 18:00. This correct data brought **2.4 points**, four times the difference between the two best families of models [@fresh-handbook-9-1]. In operation the error fell from 17% to 15% before the pilot. The 2.4 points come from the comparison, where every week had correct data.

## Sales are not demand {#sec-demand}

All methods were measured against sales. On 1 June 2027, a store manager wrote that there was no rye bread after four in the afternoon. The forecast for that store said 22, and 22 had been sold [@fresh-handbook-9-6].

For 9% of all combinations of store and product, the last piece had regularly been sold before 17:00, and the stores close at 21:00 [@fresh-handbook-9-6]. A forecast that causes an empty shelf is confirmed by it. **An error of zero can mean a perfect forecast or a shelf that was empty at noon.**

This was visible in 2025. The planners' shelves were also empty on some evenings, and the brief said that empty shelves were not measured. Nobody asked what that meant for the measure in @tbl-results.

We repeated the comparison for the 60 stores over the 26 weeks from 8 February to 8 August 2027, with promotions as known at 18:00. Each method was judged twice: against sales and against *estimated demand*. Where goods were sold out, demand is estimated from the course of comparable days [@fresh-handbook-9-6].

| Method, and what it learned from | Error against sales | Error against demand | Above or below demand | Days on which the 80% quantile sufficed |
| :--- | ---: | ---: | ---: | ---: |
| Same weekday, sales | 20% | 25% | −7% | |
| Same weekday, estimated demand | 21% | 23% | −1% | |
| Foundation model, sales | 17% | 21% | −6% | 61% |
| Trees and foundation model, sales | **13%** | 19% | **−8%** | 64% |
| Trees and foundation model, estimated demand | 14% | **16%** | −1% | 77% |

: The same weeks, stores and methods, with two yardsticks [@fresh-assumptions] {#tbl-demand}

The fourth line is the system of spring, and the fifth the system since July. They agree with the handbook's 13% and 16% in operation [@fresh-handbook-9-6].

**The fourth column would have warned us in February.** An error has no direction. A forecast that lies 8% below demand in every week does. The range was wrong in the same way: against demand, the 80% quantile sufficed on 64% of days and not on the 78% of @tbl-horizon.

The second column favours the system of spring. In these 60 stores, its own orders decided what could be sold. Only the third column compares the methods fairly.

**Would we decide the same today?** Yes, among the methods we tested. With estimated demand for both, the trees stay seven points ahead of the simple method. The estimated demand has a weakness that we state: it is itself a model. We check it where slightly more was ordered at random, in 2% of the combinations [@fresh-handbook-9-6]. There, the estimate was 4% too low on average, which flatters every line of @tbl-demand by about the same amount. Even this sample shows a lower limit, because one in nine of the larger orders sold out too. From 23 August, the estimate is raised each week from this sample [@fresh-assumptions].

The gain of 9% from the choice of the quantile (@sec-recommendation) was also calculated against sales. It is a lower limit, since a missing loaf left no trace in the data.

We also scored promotions again, since the first scores rested on the leak. With the list of 18:00, the error in promotion weeks is 23% for the trees, 31% for the foundation model and 33% for the simple method. Trees fall from 4 to 3 points on this criterion and the simple method from 2 to 1. The totals become 3.25 and 2.70, and the distance remains [@fresh-assumptions]. Normal weeks keep their scores, because goods sell out early mainly in promotions and before weekends, and the order of the methods against real demand is the same (@tbl-demand). For new products, nothing changed.

The choice of the method was not the problem. All four would have learned from the same empty shelves, the simple one included.

# Recommendation {#sec-recommendation}

Use **decision trees over all stores and products**, with a **foundation model for products under eight weeks of history**. Keep the corrected value of the same weekday as benchmark in every report and as substitute in every night.

```diagram
type: steps
id: fig-night
orientation: portrait
title: "One night, with room for a second run"
alt: "At 02:00 the sales of the day are complete. The forecast runs until 03:10. If it fails, a second run ends at 04:20; otherwise the value of the same weekday is used. The order rules take 20 minutes, and the orders leave at 05:00."
items:
  - {label: "02:00", text: "Sales complete, data checked"}
  - {label: "03:10", text: "1.1 million quantities, three quantiles each"}
  - {label: "04:20", text: "End of a second run, if needed; else the substitute"}
  - {label: "05:00", text: "Rules applied, orders sent"}
```

**The quantity to order is not the forecast.** For bread, one loaf too many costs 0.60 euros, and one too few 1.10 euros of margin. The best order is therefore the quantity that suffices on 65% of days: 1.10 divided by 1.70. This changed the result by a further 9% without touching the model [@fresh-handbook-9-1]. The three quantiles exist for this purpose, and each product group states its two costs.

**The decision holds for two years.** These events open it earlier [@fresh-assumptions]:

- the benchmark comes within three points of the model for four weeks;
- a third of the products is new within a year;
- a foundation model that can read our calendar of promotions becomes available for our environment;
- the time from complete sales to the order becomes shorter than two hours;
- *added in 2027:* a product group falls below 90% availability for four weeks;
- *added in 2027:* the estimate of demand is more than 10% wrong where slightly more was ordered.

*Added in 2027:* the third event had happened before this document was approved. A foundation model that accepts influences beside the series was published on 17 October 2025, before our first run [@fresh-chronos2]. We learned of it in spring 2026 and did not repeat the comparison, because the pilot had priority. That was a decision nobody took. The comparison with this model runs from 27 September to 8 October 2027, and its result is known before the step of 18 October [@fresh-assumptions].

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation | Owner |
| :--- | :--- | :--- |
| The run fails | Second run, then the same weekday; planners informed at 04:20 | Forecasting team |
| The weather service delivers an old forecast | Age checked before use; without weather, quantiles become wider | Forecasting team |
| Planners change what they do not understand | Each change needs a reason, and we measure whether it helped | Demand planning lead |
| *Added:* a field changes its meaning and all checks pass | Contract on the meaning of nine fields, three weeks' notice [@fresh-governance-17-2] | Merchandising |
| *Added:* the system learns from its own empty shelves | Sold-out periods marked; availability beside every error | Forecasting team |
| *Added:* goods sold out after a price cut look like high demand | Sales at reduced prices are marked and count less | Forecasting team |

: Risks of the recommended solution [@fresh-assumptions] {#tbl-risks}

*Added in 2027.* Of the planners' changes, 58% helped, and 81% of those with a stated reason [@fresh-handbook-9-1]. The field that changes its meaning is no invention. In March 2026, promotions were suddenly recorded with the day of planning and no longer with the day of start. Every field was filled correctly, the forecast worsened by a third, and it took five days to find the cause [@fresh-governance-17-2].
