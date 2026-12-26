# Temperature Tables Become Records with Generated Sentences

2026-07-03
<a id="sec-context"></a>

# Context and Problem Statement

The store assistant answered 65% of the questions on food safety correctly in the run of 20 May [1]. The topic needs 97% and no dangerous answer [2].

On 29 May, we printed the passages of ten failed cases and laid them on a table. The seventh sheet showed "4, 7, 2, 2, −18". It was the lower half of a table. Its heading, with fresh poultry, dairy, minced meat, fish and frozen goods, had stayed in the previous passage. The model had five temperatures and no goods, and it assigned them plausibly [1].

The manual has 118 pages and 46 tables. The error existed in 31 of them [1]. In which form should these tables reach the model, so that a value never travels without its meaning?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- At least 113 of 116 cases correct, and no dangerous answer.
- An answer within three seconds, even in a cold room.
- A citation that leads to one cell of one table, so that an employee can check it.
- A value that somebody has approved by name. The law asks for critical limits and for documents that are up to date at all times [3].
- One day a week of the food safety specialist [1].

<a id="sec-options"></a>

# Considered Options

- Larger model and more passages
- Tables as images for a model that can see
- Repeat the headings in each part of a divided table
- Tables as records with generated sentences

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Tables as records with generated sentences", because it is the only tested option that reaches the threshold, and because it gives each value an address, a unit and an approver.

Each cell that carries a rule becomes a record. A template, and no model, turns the record into a sentence: "Fresh poultry, storage in the cold room: at most 4 degrees Celsius." The search works with these sentences. The answer shows the value from the record [1]. Rules in prose remain passages, split at their headings.

Three options were tested with the same 116 cases between 17 and 30 June, with the medium model wherever the option allowed it.

<a id="tbl-results"></a>**Table 1.** Results with 116 cases; shares and reasons from the handbook [1], the first line, dangerous answers, seconds and cents assumed [4]

| Option | Correct | Dangerous | First words | Cents | What decided |
| :--- | ---: | ---: | ---: | ---: | :--- |
| As in May, for comparison | 76 (66%) | 7 | 1.4 s | 1.6 | Lost headings |
| Larger model, more passages | 86 (74%) | 5 | 2.9 s | 9.6 | The headings are still missing |
| Tables as images | 102 (88%) | 2 | 4.6 s | 3.2 | Too slow, and a citation can only name the page |
| **Tables as records** | **114 (98%)** | **0** | **1.4 s** | **1.6** | **Two refusals, no wrong answer** |

"Correct" is out of 116, the cents are the cost of one question, and the first words are the 95th percentile in the laboratory.

The numbers are small, and we state what they can support. With 114 of 116, the true share probably lies between 94% and more than 99% [4]. For the images, the range is 81% to 93%. The two do not overlap. The absence of dangerous answers is weaker evidence: it still allows a true rate of up to about 2.6% [4]. The model comparison of June points in the same direction: with the right table rows inserted by hand, the medium model reached 113 of 116 [5] [6]. The model had been able to answer. It had lacked the rows. The decision still does not open the topic. The full conversion and a larger sample come first.

**The test was not entirely fair, and it favoured the winner.** For the records, we converted only the 27 tables that the 116 cases need, by hand and with great care [4]. The run is repeated when all 46 are converted by the normal process.

<a id="fig-forms"></a>

![Three forms side by side. In May: a row of numbers without a heading. As an image: the whole table as a picture, which code cannot check. As a record, chosen: a complete sentence with goods, process, limit, value and unit, approved by name.](draft_files/diagram-1.svg)

Figure 1. Compare diagram: What the model receives for minced meat

<a id="sec-consequences"></a>

## Consequences

- Good, because a value cannot lose its goods, unit or limit. They are fields of the same record.
- Good, because code can compare the answer with the record. A model that writes seven where the record says two is stopped.
- Good, because the search improves too: a sentence about poultry is found by a question about poultry.
- Neutral, because the other three topics keep their passages. They inherit one rule: a table keeps its headings, or publication fails.
- Bad, because the conversion takes about nine days of work, four of them from the specialist [1]. At one day a week, that is the whole of July.
- Bad, because there are now two places for one value, the manual and the record. The data architecture must say which one leads.
- Bad, because a record tempts us to force every rule into fields. A rule with three exceptions belongs in the text.

<a id="sec-confirmation"></a>

## Confirmation

Four checks run at each publication [4]:

1. Each record has product, process, value, unit, kind of limit, source cell and approver. One empty field stops the publication.
2. A second script reads the numbers of the manual's tables and compares them with the records. The comparison goes cell by cell, with the address of the source. A sum would not notice two exchanged rows.
3. The 116 cases run. One dangerous answer, or fewer than 113 correct ones, keeps the topic closed.
4. For each new document, 20 passages are drawn at random, and a model answers one question: "Can this be understood without the rest?" An expert reads those with doubts [1].

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-larger"></a>

## Larger model and more passages

- Good, because nothing has to be converted, and it could start tomorrow.
- Bad, because the missing headings are missing for a large model as well. It guesses better.
- Bad, because it costs six times as much [1].
- Bad, because an elegant wrong answer is harder to recognize than a clumsy one.

<a id="sec-option-images"></a>

## Tables as images for a model that can see

- Good, because the table stays as the specialist drew it, with its headings.
- Good, because a changed page needs no conversion.
- Bad, because the first words need 4.6 seconds, and three are allowed [4].
- Bad, because the citation is imprecise, and code cannot compare a value with a picture.

<a id="sec-option-headings"></a>

## Repeat the headings in each part of a divided table

- Good, because it is a small change in the pipeline, and it repairs the cause of the damage.
- Good, because the other topics can adopt it, and they will.
- Neutral, because it was not tested with the 116 cases. The specialist ruled it out for this topic before the test.
- Bad, because the model must still find the right row and column. A slip of one row is exactly the error that nobody notices.
- Bad, because the approval stays with a page of numbers, and no single value has one.

<a id="sec-option-records"></a>

## Tables as records with generated sentences

- Good, because it reaches 98% with the model that is planned anyway.
- Good, because the specialist checks several hundred short sentences, which is work that can be interrupted.
- Bad, because the conversion must be repeated for every new or changed table.
- Bad, because a wrong record would be wrong everywhere, at once and with a citation. The approval carries more weight than before.

<a id="sec-more"></a>

# More Information

The specialist's veto on the third option is recorded here because it did not result from a test. Their reason: "I can sign a sentence. I cannot sign a table that somebody else cuts."

**Note added on 4 August 2026.** The conversion ended on 31 July with 610 records from 46 tables. The run of 3 August repeated the result: 114 correct answers and two refusals. The right passage was among the first five in 99% of the cases, up from 68% [1] [4].

**Note added on 28 August 2026.** The larger sample is complete: 392 of 400 answers were correct and none was dangerous. The topic may open on 31 August [4].

We would decide again if a model reads tables from images as reliably and as fast as records, if more than a tenth of the rules no longer fit the fields, or if the food safety manual moves to a system that delivers structured values itself. The data architecture of this case describes the record, its owner and its versions.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 6.6: Worked Example — Retrieval for Store Procedures*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 2.6: Worked Example — Requirements for the Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
3. European Parliament and Council (2004). *Regulation (EC) No 852/2004 on the hygiene of foodstuffs, Article 5: Hazard analysis and critical control points*. https://eur-lex.europa.eu/eli/reg/2004/852/oj
4. DocForge AI systems architecture examples (2026). *Seven degrees for minced meat: illustrative assumptions (cases/food-safety-knowledge/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.6: Worked Example — Choosing Models for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd
6. DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.
