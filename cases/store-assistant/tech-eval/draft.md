# Technology Evaluation: Models for the Store Assistant

*330 cases, four ways to write an answer, and the question that the comparison did not ask*

2026-08-28
<a id="sec-context_and_question"></a>

# Context and Question

The store assistant met most of its requirements in the laboratory, with the large model of the first prototype. That model answers for 7.0 cents a question. A few thousand calls a month would have made this a small sum. At full extension we expect **9,000 questions a day**, about 50 per store, because most questions have never been asked by telephone [1].

<a id="tbl-gap"></a>**Table 1.** Why this evaluation exists [1]

| | Per question | Per year |
| :--- | ---: | ---: |
| Large model at 9,000 questions a day | 7.0 cents | about 230,000 euros |
| Budget for operation | | 60,000 euros |

Three steps need a model: understanding the question, sorting the passages, and writing the answer. We ask for the **smallest sufficient model** for each step [2]. The enterprise AI architect decides. The pilot begins on 6 July.

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

The catalogue of our AI platform lists nine models. Five passed the exclusion criteria: processing in the European Union, no training with our inputs, sufficient context, and support for at least a year [1] [3]. Two of the five are specialized or almost identical to another, so three remained for writing the answer. The options combine them.

- **Large model for all.** The model of the prototype. It shows what is possible.
- **Medium model for all.** One model, one instruction, one bill.
- **Small model for all.** The cheapest one that follows our format reliably.
- **Small model, medium for food safety.** A classifier recognizes the topic and sends food safety to the medium model.

The models have no names here. The run is recorded with exact versions in the evaluation service, and names would be out of date before the document is.

For the two other steps, the choice was simple. A small classifier recognizes the topic. A specialized reranker sorts the passages; no language model did it better at a comparable price [1] [3].

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

**The thresholds are a condition and no criterion.** An option that misses the threshold of a single topic is not eligible, whatever its total. So is one that gives a dangerous answer on food safety, or shows its first words after three seconds.

<a id="tbl-anchors"></a>**Table 2.** Criteria, weights and anchors [3]

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Correct answers | 30% | Several topics below their threshold | One topic missed by a case or two | Every topic above its threshold |
| Cost per question | 25% | Over 5 cents | 1 to 2 cents | Under 0.6 cents |
| First words | 20% | Over 3 seconds | About 2 seconds | Under 1 second |
| Effort to operate | 15% | Own infrastructure | Two paths to test and watch | One model behind the gateway |
| Following instructions | 10% | Format often broken | Repaired by a second attempt | Practically never broken |

The weights were agreed on 2 June, before the first run [3].

<a id="sec-comparison"></a>

# The Comparison

**Cases:** 330, of which 116 on food safety. The other 214 are those of the May run. **Conditions:** the same passages for every model, half a day to adapt the instruction for each, and assessment without knowing the model. **Effort:** nine days and 640 euros for calls [1] [3].

For food safety, the right table rows were inserted by hand, since our search does not yet find them completely. The comparison therefore measures the models and not the search [1].

<a id="tbl-results"></a>**Table 3.** Results of the comparison [1]

| Option | Correct | Food safety | First words | Cost per question |
| :--- | ---: | ---: | ---: | ---: |
| Large model for all | 95% | 98% | 2.9 s | 7.0 cents |
| Medium model for all | 94% | 97% | 1.4 s | 1.6 cents |
| Small model for all | 91% | **91%** | 0.7 s | 0.3 cents |
| **Small, medium for food safety** | **93%** | **97%** | **0.9 s** | **0.5 cents** |

The first words are the time within which 95% of the answers began, measured in the laboratory. In a store, the wireless network is added [3].

By our own rule, the table has to be read by topic. The numbers of correct answers show how much room there is.

<a id="tbl-topics"></a>**Table 4.** Correct answers per topic [3]

| Topic (cases, threshold) | Large | Medium | Small | Small, medium |
| :--- | ---: | ---: | ---: | ---: |
| Returns (106; 96 needed) | 100 | 98 | 97 | 97 |
| Promotions (64; 57 needed) | 60 | 59 | 58 | 58 |
| Cash handling (44; 40 needed) | 41 | 40 | 40 | 40 |
| Food safety (116; 113 needed) | 114 | 113 | **106** | 113 |
| Dangerous answers | 0 | 0 | **2** | 0 |

The small model alone fails on food safety and gives two dangerous answers. It is out. The three others are eligible.

**Cash handling has hardly any margin.** Three failed cases are the same ones for every model. They concern a rule on foreign notes that two manuals state differently. No model can repair that. The rule owner has it.

**Food safety is met exactly.** With 113 of 116, the true share may lie between about 93% and 99% [3]. The topic does not open with the pilot in any case. It waits for its tables, and before it opens, its cases are run again. "No dangerous answer" has a limit too. Zero in 116 cases still allows a true rate of up to about 2.6% [3].

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Large model for all | Medium model for all | Small model for all | Small model, medium for food safety |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Correct answers | Functional Suitability | 30% | 5 | 4 | 2 | 4 |
| First words | Performance Efficiency | 20% | 2 | 4 | 5 | 5 |
| Cost per question | Cost | 25% | 1 | 3 | 5 | 5 |
| Following instructions | Reliability | 10% | 4 | 4 | 3 | 3 |
| Effort to operate | Maintainability | 15% | 4 | 5 | 5 | 3 |
| **Weighted Total** |  |  | 3.15 | 3.90 | 3.90 | **4.20** |
| **Rank** |  |  | 4 | 2 | 2 | **1** |

<a id="tbl-rationale"></a>**Table 6.** Why each option scored as it did [3]

| Criterion | Large | Medium | Small | Small, medium |
| :--- | :--- | :--- | :--- | :--- |
| Correct answers | 5: above the threshold in every topic | 4: two topics exactly at it | 2: misses food safety by seven cases | 4: two topics exactly at it |
| Cost per question | 1: 7.0 cents | 3: 1.6 cents | 5: 0.3 cents | 5: 0.5 cents |
| First words | 2: 2.9 s, just under the limit | 4: 1.4 s | 5: 0.7 s | 5: 0.9 s |
| Effort to operate | 4: one path, tight quota | 5: one path | 5: one path | 3: a classifier and two paths |
| Following instructions | 4: long answers | 4: rarely broken | 3: citation sometimes missing | 3: the same on the small path |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

<a id="tbl-sensitivity"></a>**Table 7.** Totals under other weightings; the small model stands only for comparison [3]

| Weighting | Large | Medium | Small | Small, medium |
| :--- | ---: | ---: | ---: | ---: |
| As agreed | 3.15 | 3.90 | 3.90 | **4.20** |
| All criteria equal | 3.20 | **4.00** | 4.00 | **4.00** |
| Correct answers at 40% | 3.41 | 3.91 | 3.63 | **4.17** |
| Cost at 40% | 2.72 | 3.72 | 4.12 | **4.36** |
| Cost without weight | 3.87 | **4.20** | 3.53 | 3.93 |
| Effort to operate at 40% | 3.40 | **4.22** | 4.22 | 3.85 |

The medium model for all is a **serious second choice**, and the table shows when it wins. It would cost about 53,000 euros a year, which is still inside the budget. A team that cannot look after two paths should take it. We chose the combination for two reasons. It leaves 44,000 euros a year of room for topics that we do not know yet. And a classifier in front of the models is a part that we need anyway, since allergens go to the product database.

<a id="sec-languages"></a>

# What the Comparison Did Not Ask

*Added on 28 August 2026.*

In the fifth week of the pilot, the weekly sample showed 93% correct answers. In three stores, hardly anyone used the assistant any longer. An architect spent a day in one of them. An employee from the bakery asked in Romanian, received a fluent answer, read it twice and called the regional office: it said the opposite of the rule [1].

All 330 cases came from notes on telephone calls, and all were in the official language. In the stores, **36% of the questions** are asked in one of 23 others.

<a id="tbl-languages"></a>**Table 8.** Correct answers by language [1]

| Group of questions | Correct in August | After the correction |
| :--- | ---: | ---: |
| Weekly sample as reported | 93% | |
| Other languages, small model | 74% | |
| The five rarest languages | 58% | |
| All languages | | 92% |
| Weakest group | | 90% |

The assessors had recorded answers they could not read as "not assessable". If 93% held for the official language, the true value was about **86%** [3]. The telephone reaches 91%.

**What changed in three weeks** [1]:

- Employees from the stores wrote cases in 12 languages, in paid hours.
- Questions in another language than the official one now go to the medium model.
- For the eleven rarest languages, the assistant shows the rule in the official language, with a simple translation of its key sentence, and offers a call.

The recommendation of June remains, with a wider route to the medium model. The cost rises from 0.5 to **0.9 cents**, or about 30,000 euros a year, half of the budget. A part of the room that we had paid for with a second path was used after five weeks.

**Would we decide the same today?** At 0.9 cents, the score for cost falls from 5 to 4. The total of the combination falls from 4.20 to 3.95, against 3.90 for the medium model alone. With equal weights, the medium model leads by 4.00 to 3.80. The lead has become small. We keep the combination because it saves about 23,000 euros a year and because both paths already run and are tested. A team that starts now may choose the medium model with good reason [3].

<a id="sec-recommendation"></a>

# Recommendation

Use the **small model for returns, promotions and cash handling in the official language**, and the **medium model for food safety and for all other languages**. A small classifier recognizes the topic and the language. A specialized reranker sorts the passages. The large model stays as judge in the nightly evaluation, where its price matters little.

<a id="fig-route"></a>

![A classifier recognizes topic and language. A reranker sorts the passages found by the search. The small model answers in the official language for three topics, or the medium model answers food safety and other languages. At night, the large model judges a sample.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: One question, four model steps

**The decision holds for about a year.** Five events open it earlier [1] [3]:

- the end of support for a version;
- a new topic;
- a weakest group below its threshold;
- a new language with more than 2% of the questions;
- a change of price by more than a third.

The comparison can be repeated in about a week, since cases, settings and outputs are stored.

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 9.** Risks of the recommended solution [3]

| Risk | Mitigation | Owner |
| :--- | :--- | :--- |
| The classifier sends a food question to the small model | When in doubt, the medium model answers; the classifier is tested with its own cases | Store assistant team |
| The judge prefers answers in its own style | People assess 40 answers a week; their agreement with the judge is measured | Evaluation lead |
| Two instructions drift apart | Both are released together under one version number | Store assistant team |
| A provider ends a version | Pinned versions; one new candidate runs through the comparison each quarter | AI platform team |
| A group is missing again | Each comparison begins with the list of users who do not appear in its cases | Evaluation lead |

The last line is the lesson of August. We asked which model was the best for our cases. We did not ask whose cases they were [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.6: Worked Example — Choosing Models for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.2: Selection Criteria and Trade-offs*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd
3. DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.
