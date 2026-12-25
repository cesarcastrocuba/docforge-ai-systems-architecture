---
title: "Data Architecture: Knowledge on Food Safety"
doc_type: data-architecture
subtitle: "From a cell in a manual to an answer in a cold room, and back"
organisation: "Quillmere Retail Group, store assistant"
language: en
date: "2026-08-14"
diagram_style: classic
data:
  entities: "data/entities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Knowledge architect"
  reviewers:
    - "Data team"
    - "Evaluation lead"
    - "Data protection officer"
    - "Works council"
  approvers:
    - "Food safety specialist"
    - "Enterprise AI architect"
  history:
    - version: "1.0.0"
      date: "2026-07-17"
      author: "Knowledge architect"
      changes: "Record, approval, owners and data flow, during the conversion"
    - version: "1.1.0"
      date: "2026-08-14"
      author: "Knowledge architect"
      changes: "Results of the full conversion; check of 20 passages after 58 damaged ones were found; wall between knowledge and evaluation; the record register leads from October"
---

# Scope {#sec-scope}

This document describes the data with which the store assistant answers questions on food safety: 118 pages of the manual, the 610 records made from its 46 tables, the approvals, the cases that test the answers and the traces that explain them [@fsk-handbook-6-6]. Decision record 0001 explains why tables became records.

**Allergens are not in this document, on purpose.** They come from the product database at the moment of the question and are never copied. Passages about allergens stay out of the index.

It is written for the people who change a rule, those who run the pipeline and those who must explain an answer three weeks later.

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Four domains share the data. **Knowledge** says what is true in a store. **Reference** says what things are called. **Evaluation** says whether the assistant is right. **Operation** records what it did. Every data set has exactly one of these roles. A record of a conversation may help us to find a gap, and it does not become knowledge by being correct once.

<!-- data-ownership -->

The food safety specialist owns the content and has one day a week for it [@fsk-handbook-6-6]. Two deputies may approve and withdraw records on the other days. The data team runs the pipeline and never changes a value [@fsk-assumptions].

# Conceptual Model {#sec-conceptual_model}

The centre is the **table record**. It carries one rule and everything needed to understand it alone. An **approval** names a person and a date, and it can be revoked. A **manual page** contains tables and prose; prose becomes **rule passages** along the headings, and the owner approves it with the page. A **citation** in an answer points to one version of a record or a passage. An **expected source** names what a correct answer must use. A case without one expects a refusal.

```diagram
type: er-diagram
id: fig-record-model
title: "One value and what it needs"
alt: "A manual page contains table records and rule passages. A table record names one product group and has no, one or several approvals over time. Citations point to a record or a passage. An evaluation case has no, one or several expected sources, and each points to a record or a passage."
entities:
  - {id: page, name: manual_page, attributes: ["PK page_id", "PK version", "owner, language", "approver, approved_at", "valid_from", "valid_to [0..1]"], at: [0, 1]}
  - {id: term, name: product_group, attributes: ["PK group_id", "name", "synonyms per language"], at: [0, 0]}
  - {id: rec, name: table_record, attributes: ["PK record_id", "PK version", "FK page_id, page version", "FK group_id", "process, country", "limit, value, unit", "condition [0..1]", "source cell", "state", "valid from, to [0..1]", "withdrawn_at [0..1]", "sentence (generated)"], at: [1, 1]}
  - {id: appr, name: approval, attributes: ["PK approval_id", "FK record_id, version", "approver", "approved_at", "revoked_at [0..1]", "reason"], at: [1, 0]}
  - {id: pass, name: rule_passage, attributes: ["PK passage_id", "FK page_id, version", "heading path", "country, language", "state"], at: [1, 2]}
  - {id: cite, name: citation, attributes: ["PK trace_id, position", "FK record_id [0..1]", "FK passage_id [0..1]", "version"], at: [2, 2]}
  - {id: exp, name: expected_source, attributes: ["PK case_id, position", "FK record_id [0..1]", "FK passage_id [0..1]", "version"], at: [2, 1]}
  - {id: ecase, name: evaluation_case, attributes: ["PK case_id", "question", "language", "expects refusal"], at: [2, 0]}
relations:
  - {from: page, to: rec, from_cardinality: one, to_cardinality: zero-or-many, label: contains, identifying: false}
  - {from: page, to: pass, from_cardinality: one, to_cardinality: zero-or-many, label: is divided into, identifying: false}
  - {from: term, to: rec, from_cardinality: one, to_cardinality: zero-or-many, label: is named by, identifying: false}
  - {from: rec, to: appr, from_cardinality: one, to_cardinality: zero-or-many, label: is approved by, identifying: false}
  - {from: rec, to: cite, from_cardinality: zero-or-one, to_cardinality: zero-or-many, label: supports, identifying: false}
  - {from: pass, to: cite, from_cardinality: zero-or-one, to_cardinality: zero-or-many, label: supports, identifying: false}
  - {from: rec, to: exp, from_cardinality: zero-or-one, to_cardinality: zero-or-many, label: is expected in, identifying: false}
  - {from: pass, to: exp, from_cardinality: zero-or-one, to_cardinality: zero-or-many, label: is expected in, identifying: false}
  - {from: ecase, to: exp, from_cardinality: one, to_cardinality: zero-or-many, label: requires}
```

A record looks like this:

| Field | Example |
| :--- | :--- |
| Product group | Minced meat |
| Process | Storage in the cold room |
| Limit, value, unit | At most, 2, degrees Celsius |
| Condition | None |
| Source cell | Manual, table 7, row 3, column 2 |
| Approval | Food safety specialist, 15 July 2026 |
| Sentence | "Minced meat, storage in the cold room: at most 2 degrees Celsius." |

: A record with its generated sentence; values from the handbook [@fsk-handbook-6-6], identifiers assumed [@fsk-assumptions] {#tbl-record}

**Two limits for one action are two records.** "Heat to at least 70 degrees, then keep for at most two hours" would otherwise lose one half in the answer. Both carry the same process, and the answer check demands both [@fsk-assumptions].

## Volumes {#sec-volumes}

| Kind of rule | Records |
| :--- | ---: |
| Storage temperature | 206 |
| Holding time | 174 |
| Storage period | 138 |
| Core temperature | 92 |
| **Total from 46 tables** | **610** |

: Records by kind; the total is the handbook's [@fsk-handbook-6-6], the division assumed [@fsk-assumptions] {#tbl-volumes}

There are also about 480 passages of prose [@fsk-assumptions]. These volumes are tiny. The effort goes into the correctness of each line, and no component was chosen for size.

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

```diagram
type: dataflow
id: fig-flow
title: "From the manual to an answer, with a wall before the test"
orientation: portrait
alt: "The food safety specialist changes the manual and gives approvals to the record register. The conversion reads the manual and writes draft records and withdrawn marks to the record register. The publication reads approved records and the prose of the manual, runs the checks and fills the knowledge index. The answer service receives questions from the store employee, reads the index, returns an answer with its source and writes traces. Evaluation reads the evaluation cases, asks the answer service and receives its answers. The publication compares new passages with the evaluation cases and stops if they resemble each other. A separate withdrawal process removes withdrawn records from the index and waits for no check."
elements:
  - {id: emp, kind: external, label: "Store employee", at: [3, 0]}
  - {id: spec, kind: external, label: "Food safety specialist", at: [0, 0]}
  - {id: man, kind: store, label: "D0 Food safety manual", at: [0, 1]}
  - {id: conv, kind: process, label: "1. Conversion", at: [0, 2]}
  - {id: reg, kind: store, label: "D1 Record register", at: [1, 2]}
  - {id: pub, kind: process, label: "2. Publication", at: [1, 1]}
  - {id: idx, kind: store, label: "D2 Knowledge index", at: [2, 1]}
  - {id: ans, kind: process, label: "3. Answer service", at: [3, 1]}
  - {id: cases, kind: store, label: "D3 Evaluation cases", at: [1, 0]}
  - {id: wd, kind: process, label: "5. Withdrawal", at: [2, 2]}
  - {id: eval, kind: process, label: "4. Evaluation", at: [2, 0]}
  - {id: tr, kind: store, label: "D4 Traces", at: [3, 2]}
relations:
  - {from: spec, to: man, label: "changed page"}
  - {from: man, to: conv, label: "tables"}
  - {from: man, to: pub, label: "prose"}
  - {from: conv, to: reg, label: "drafts, withdrawn marks"}
  - {from: spec, to: reg, label: "approvals"}
  - {from: emp, to: ans, label: "question"}
  - {from: ans, to: emp, label: "answer"}
  - {from: ans, to: eval, label: "answer"}
  - {from: reg, to: pub, label: "approved records"}
  - {from: pub, to: idx, label: "sentences, passages"}
  - {from: reg, to: wd, label: "withdrawn"}
  - {from: wd, to: idx, label: "removal"}
  - {from: idx, to: ans, label: "five best"}
  - {from: ans, to: tr, label: "citations, versions"}
  - {from: cases, to: eval, label: "questions"}
  - {from: cases, to: pub, label: "similarity only"}
  - {from: eval, to: ans, label: "test question"}
```

## Lineage in both directions {#sec-lineage}

**Backwards**, from an answer: trace, citation, version of the record, source cell, approval. **Forwards**, from a value: which answers of the last 30 days used it, and which stores received them? Both questions are queries, and we rehearsed the second one. The topic is not open yet, so we used test questions under the codes of the twelve pilot stores. For one withdrawn record, the list of 41 answers in nine stores was ready after six minutes [@fsk-assumptions].

There is a limit that belongs to the design. A trace names the store and no person, and it is deleted after 30 days. We can warn a store and never an individual.

## The wall before the test {#sec-wall}

The team of the order assistant had added 1,200 confirmed answers to its index. Its test rose from 88% to 97%, and nothing improved for customers. Of its 1,100 test cases, 760 stood in the index with their answers [@fsk-handbook-5-6].

We had the same plan for the stores [@fsk-assumptions]. Store employees confirm answers every day, and the best of them would have become passages. We dropped it, and three rules replace it:

1. Each data set carries its role as an attribute. The publication accepts only the role "knowledge".
2. The publication compares each new passage with all evaluation cases. If one resembles a case too closely, it stops, and a person decides.
3. A confirmed answer that shows a gap goes to the specialist as a hint. If they agree, they write a rule.

A record and its case may use the same words, since both speak about poultry in the cold room. The check therefore looks for the **question together with its answer** and not for the value alone [@fsk-assumptions].

# Master and Reference Data {#sec-master_and_reference_data}

**Which one leads, the manual or the record?** Two masters would drift apart with the first correction. We decided in two steps:

| Period | Master | Source of a value | What withdraws a record | How the other one follows |
| :--- | :--- | :--- | :--- | :--- |
| Until 30 September 2026 | Manual | Cell of a table | A changed cell, or an error reported | The conversion drafts a new record |
| From 1 October 2026 | Record register | Document that sets the limit | The specialist or a deputy, in the register | The tables of the manual are generated |

: Master per period [@fsk-assumptions] {#tbl-master}

The second step is the better one, because the specialist then approves once and in one place. It has a price. The script that compares records with the manual would then compare the register with its own output and always agree. From that day it only tests the generation, and a new control takes its place: a second person approves each new or changed value against the origin of the limit, which is a law, a supplier's specification or a measurement of our own. The values in this document are company limits, and this case does not claim that a law sets them. The step was not possible before the opening. The manual is printed for inspections, and its layout needs a template.

**Names.** Employees ask in their words, and the assistant receives questions in 24 languages. The product database owns the 73 product groups, and our list adds synonyms for each language. "Mince", "ground meat" and "Hackfleisch" lead to the same group. A question that fits two groups is answered with a clarifying question.

**Contradictions.** If a passage and a record disagree, the record wins and the passage is reported. If two records are valid for the same group, process, kind of limit, unit, condition and country, the publication stops. Without the kind of limit and the unit in this key, every pair of limits from @sec-conceptual_model would be reported. The first conversion found five such contradictions, and in all five the manual disagreed with itself on two pages [@fsk-assumptions].

# Data Quality {#sec-data_quality}

The routine check of the spring counted documents, passages and characters. All counts were right, and 31 tables were broken [@fsk-handbook-6-6]. The checks below ask for meaning.

| Dimension | Check | Threshold | If it fails |
| :--- | :--- | :--- | :--- |
| Completeness | All mandatory fields of a record are filled; every numeric cell of a table has a record or a stated reason | 100% | Publication stops |
| Accuracy | Second script compares each value with its source cell in the manual (from October: second approval against the origin of the limit) | No difference | Publication stops |
| Accuracy | Sentence read and approved by the specialist or a deputy | 100% | Record stays a draft |
| Understandable alone | 20 random passages per new document; an expert reads the doubtful ones | None unclear | Passages are repaired, and 20 more are drawn |
| Plausibility | Value within the usual range of its process, for example −30 to 8 degrees for storage | None outside | Specialist confirms or corrects |
| Usefulness | 116 cases | 113 correct, none dangerous | Topic stays closed |

: Checks at each publication [@fsk-handbook-6-6] [@fsk-assumptions] {#tbl-quality}

The fourth check has existed since 10 August. In its first run across all areas, it found **58 damaged passages** that no other check had seen. One was the bonus table for returns [@fsk-handbook-6-6], which twelve pilot stores had been using for five weeks. We told the owners of the topic on the same day, and examined the 38 answers that the traces of 30 days still showed. Five had been wrong, all of them in favour of the customer [@fsk-assumptions]. We had known the pattern since the end of May and had looked for it only in food safety. The other topics had passed their thresholds, and that was reason enough for us not to look.

The plausibility check would not have helped in May. Seven degrees for minced meat lies within the usual range. A range finds typing errors, and only a person finds a wrong line.

# Metadata {#sec-metadata}

Every record and passage carries owner, version, validity, country, language and source, or inherits them from its page. Three of these are **filters before the search**: country, validity and the state "valid". A passage receives this state from the approval of its page, a record from its own. Similarity knows no dates and no borders [@fsk-handbook-6-1]. A rule that begins on 1 January is found from 1 January, without a run on New Year's Eve.

The number of the index state stands in every trace, beside the number of the release. An answer can therefore be repeated with the knowledge of its day.

# Security and Classification {#sec-security_and_classification}

The content is internal and not secret. **The risk is a wrong value, and the protection aims at changes.**

| Role | Records | Approvals | Evaluation cases | Traces |
| :--- | :--- | :--- | :--- | :--- |
| Food safety specialist, two deputies | Draft, withdraw | Give, revoke | Read | Read own topic |
| Knowledge architect | Draft | None | Read | Read |
| Data team | Operate the pipeline, no access to values | None | None | None |
| Pipeline (own identity) | Write drafts, read approved, set to withdrawn | Read | Compare only | None |
| Store assistant team | Read | None | Propose | Read, administer |
| Evaluation lead | Read | None | Write | Read |
| Answer service | Read approved ones | None | None | Write |

: Rights by role [@fsk-assumptions] {#tbl-rights}

Nobody can draft and approve the same record. When the specialist drafts, a deputy approves. Text from outside, such as a supplier's leaflet, never becomes a record on its own. Until September it has to pass through the manual, and from October through a draft with its origin and two people.

The law asks for documents and records on critical limits [@fsk-reg-852]. It does not ask for names. We record them by our own choice, because a value with a name is checked more carefully. The three people know about it, and the assistant never shows them.

# Retention and Lifecycle {#sec-retention_and_lifecycle}

```diagram
type: state-machine
id: fig-lifecycle
title: "The life of a record"
alt: "A record starts as a draft. An approval makes it valid from its date. A changed cell or a report withdraws it. A corrected version starts as a new draft. A withdrawn record that is not corrected, or a valid one that is replaced, expires and is kept for five years."
states:
  - {id: start, kind: start, at: [0, 0]}
  - {id: draft, label: "Draft", at: [0, 1]}
  - {id: valid, label: "Valid", at: [0, 2]}
  - {id: out, label: "Withdrawn", at: [1, 2]}
  - {id: old, label: "Expired", at: [0, 3]}
  - {id: end, kind: end, at: [1, 3]}
transitions:
  - {from: start, to: draft, label: "cell converted"}
  - {from: draft, to: valid, label: "approved"}
  - {from: valid, to: out, label: "cell changed or error reported"}
  - {from: out, to: draft, label: "corrected"}
  - {from: valid, to: old, label: "replaced"}
  - {from: out, to: old, label: "not needed"}
  - {from: old, to: end, label: "after five years"}
```

**Withdrawal is fast, and return is slow.** A changed cell takes its record out of the search within ten minutes. This path is separate from the publication and waits for none of its checks. Otherwise, a failed check would keep an old limit in the stores. The new value waits for an approval, on most days for a few hours. In between, the assistant says that this rule is being changed and offers the telephone. A change with a future date is the exception: the present value stays valid until that day, and the new one is approved in advance. A gap is an inconvenience. An old limit may be a danger.

**Test cases of withdrawn records** expect a refusal until the record returns, and the report counts them apart. The threshold applies to the others: 97%, none dangerous. If more than six of the 116 cases wait in this way, the specialist decides whether the topic stays open [@fsk-assumptions].

A page that contains no tables follows the usual path: within 60 minutes, the new text is in the answers [@fsk-handbook-2-6].

# Integration and Interoperability {#sec-integration_and_interoperability}

| Partner | Contract | If it is broken |
| :--- | :--- | :--- |
| Food safety manual | Event for each changed page; tables with a heading row; two weeks' notice before a new layout | Topic closes after 60 minutes without a sign of life from the manual |
| Product database | Product groups each night by 04:30; notice before a group is divided | Synonyms of the previous day |
| Common data platform | Checks, lineage and contracts as for the other AI systems | Publication waits |
| Evaluation service | Cases by topic and language, in versions | Publication waits |

: Contracts [@fsk-assumptions] {#tbl-contracts}

We took contracts, checks and lineage from the data platform. For two other systems, this common part replaced 22 weeks of separate work with 14 [@fsk-handbook-5-6]. Only the conversion of tables is our own.

**Open points.** All 180 stores work with one set of values. The field for the country exists for the day on which a national rule differs. The template for the printed manual is due on 30 September. Food questions in languages without their own cases receive the approved record and no generated text.
