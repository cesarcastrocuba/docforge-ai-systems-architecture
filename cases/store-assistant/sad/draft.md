---
title: "Store Assistant Architecture Document"
subtitle: "Grounded answers for 180 stores: facts in sources, rules in code, language in models"
doc_type: "sad"
system: "Store assistant"
version: "1.1.0"
status: "approved"
owner: "Store assistant team"
language: "en"
date: "2026-08-28"
diagram_style: classic
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Store assistant team"
  reviewers:
    - "AI platform team"
    - "Food safety specialist"
    - "Data protection officer"
    - "Works council"
  approvers:
    - "Enterprise AI architect"
  history:
    - version: "1.0.0"
      date: "2026-06-26"
      author: "Architect of the store assistant"
      changes: "Baseline for the pilot in twelve stores with three topics"
    - version: "1.1.0"
      date: "2026-08-28"
      author: "Architect of the store assistant"
      changes: "Route by language; facts removed from the instruction and a check against them; food safety path for the first step on 31 August"
---

# Introduction and Goals {#sec-introduction_and_goals}

The store assistant answers questions of store employees about operating rules. It runs on the six shared handheld devices of each store and shows a source for every answer [@ask-handbook-1-6]. It informs and never acts.

A prototype already existed when the project began. A developer had sent all manuals to a large model, and it answered remarkably well for 0.40 euros a question. It had no versions, no owners and no measurement [@ask-handbook-1-6]. This document describes the system that replaced it, for the teams that build and run it, for the platform team, and for the panel that decides on 28 August about the first 28 stores.

It does not repeat the requirements or the comparison of models. They stand in the two other documents of this case.

<!-- standards -->

## Requirements Overview {#sec-requirements_overview}

| ID | Requirement | Source |
| :--- | :--- | :--- |
| F-1 | Answer questions about returns, promotions, cash handling and food safety from the operating rules. | [@ask-handbook-1-6] |
| F-2 | Show the rule and its source with every answer, also in the official language. | [@ask-handbook-1-6] |
| F-3 | Answer questions about allergens only from the product database. | [@ask-handbook-1-6] |
| F-4 | Say so if no rule exists, offer the regional office, and report missing rules every week. | [@ask-handbook-1-6] |
| F-5 | Answer in the language of the question. | [@ask-handbook-1-6] |
| F-6 | Block a topic on all devices when its owner asks for it. | [@ask-handbook-2-6] |

The four topics cover 640 of 1,900 pages and 70% of 5,200 monthly calls [@ask-handbook-1-6].

## Quality Goals {#sec-quality_goals}

The scoping workshop chose three leading qualities, in this order [@ask-handbook-1-6].

| Rank | Quality goal | Scenario | Why it ranks here |
| :--- | :--- | :--- | :--- |
| 1 | Safety | No dangerous statement on food safety | Harm to health cannot be corrected later |
| 2 | Verifiability | Every answer shows a source that a colleague can open | Employees must be able to check faster than they could search |
| 3 | Speed | First words within three seconds in 95% of the questions | A customer is waiting |

The order decides conflicts. When safety and speed disagree, a food question may take longer, and the assistant may refuse.

## Stakeholders {#sec-stakeholders}

| Role | Concern | Where this document answers it |
| :--- | :--- | :--- |
| Store employee | A short, correct answer in my language, at once | @sec-runtime_question, @sec-concept_languages |
| Head of store operations (sponsor) | Fewer calls; no topic below its threshold | @sec-quality_requirements |
| Rule owner | My correction takes effect today | @sec-runtime_change |
| Food safety specialist | I can stop my topic alone | @sec-runtime_block |
| Works council, data protection officer | Nobody can see who asked | @sec-concept_traces |
| AI platform team | Known load, one way to the models | @sec-deployment_view |
| Regional office | I receive the questions that the assistant cannot answer | @sec-business_context |

# Architecture Constraints {#sec-architecture_constraints}

| Constraint | Hardness | Consequence for the design |
| :--- | :--- | :--- |
| No personal log of employees [@ask-handbook-1-6] | Agreement with the works council | Traces carry the store and no user; feedback is anonymous |
| Models only through the gateway, processed in the European Union [@ask-handbook-4-6] | Policy | No direct call to a provider; versions are pinned in the gateway |
| 60,000 euros a year for operation [@ask-handbook-4-6] | Budget | Small models first; a limit per question and per day |
| Five people, twelve weeks until the pilot [@ask-handbook-1-6] | Plan | Gateway, evaluation and identity are used and not built |
| Six shared devices per store, weak network in cold rooms [@ask-handbook-1-6] [@ask-handbook-6-6] | Physical | Answers are streamed; the application shows its state when the connection is lost |
| Four systems hold the rules [@ask-handbook-1-6] | Habit | One ingestion with four connectors; the manuals stay where they are |

**Convention.** An instruction contains behaviour and no facts. Numbers, periods and product names belong to a source with an owner. The pipeline rejects an instruction that contains them (@sec-concept_facts).

# Context and Scope {#sec-context_and_scope}

The boundary was drawn with cards on a wall. Eleven parts had an owner after two hours, and six had none [@ask-handbook-1-6]. Most of the six were people.

## Business Context {#sec-business_context}

```diagram
type: c4-context
id: fig-context
title: "Store assistant"
alt: "Store employees ask the store assistant. It receives the rules from the operating manuals, reads allergens from the product database and calls models through the AI platform. Rule owners correct the manuals, and the regional office receives questions without an answer."
elements:
  - {id: employee, kind: person, label: "Store employee", description: "Asks on a shared handheld device"}
  - {id: assistant, kind: system, label: "Store assistant", description: "Answers from the rules and shows the source"}
  - {id: owner, kind: person, label: "Rule owner", description: "Corrects a rule in the manual"}
  - {id: manuals, kind: system, external: true, label: "Operating manuals", description: "1,900 pages in four systems"}
  - {id: products, kind: system, external: true, label: "Product database", description: "Ingredients and allergens"}
  - {id: platform, kind: system, external: true, label: "AI platform", description: "Gateway, evaluation, identity"}
relations:
  - {from: employee, to: assistant, label: "Asks", technology: "HTTPS"}
  - {from: owner, to: manuals, label: "Corrects rules"}
  - {from: assistant, to: manuals, label: "Reads changes", technology: "Connectors"}
  - {from: assistant, to: products, label: "Reads allergens", technology: "API"}
  - {from: assistant, to: platform, label: "Calls models", technology: "HTTPS"}
```

| Partner | Gives the system | Receives from it | Agreement |
| :--- | :--- | :--- | :--- |
| Store employees | Questions, "this is wrong" | Answer, rule, source | None needed; paid training hours |
| Rule owners | Corrected rules within one working day | List of missing rules, every week | Time included in their plan [@ask-handbook-1-6] |
| Food safety specialist | Approved tables, assessment of samples | Wrong answers on the topic | One day a week [@ask-handbook-6-6] |
| Regional offices | An answer by telephone | Questions without a rule | Staff unchanged during the introduction |
| Product database | Allergens and ingredients | Product number | Read access; answer within 300 ms [@ask-assumptions] |

The people in this table do not run on a server, and the system fails without them. We learned that in August (@sec-concept_facts).

**Outside the scope:** questions about customers or colleagues, work contracts, the franchise stores, and every action such as booking a return. The assistant recognizes these questions and says where to go.

## Technical Context {#sec-technical_context}

| Channel | Protocol | Carries |
| :--- | :--- | :--- |
| Handheld to assistant | HTTPS, streamed answer | Question, language, store, topic state |
| Assistant to gateway | HTTPS, one identity for the system | Context of at most 6,000 tokens; answer [@ask-handbook-7-6] |
| Connectors to manuals | Events from two systems, polling every ten minutes in the two others [@ask-assumptions] | Changed pages with owner and validity |
| Assistant to product database | HTTPS, read only | Product number; list of allergens |

# Solution Strategy {#sec-solution_strategy}

The strategy is a division of work. **Models handle language, sources hold facts, and code enforces rules.** Each decision below follows from it.

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Safety | Allergens never reach a model as text; food safety has its own path, model and threshold | @sec-runtime_allergen |
| Verifiability | The model may only use supplied passages; code checks each citation before the answer is shown | @sec-runtime_question |
| Speed | Small model where it passes, a strict context budget, streamed answers | @sec-concept_context |

The pattern has a name: **grounded answers**, with one tool for allergens. We did not need an agent. The steps are always the same, and code knows them in advance.

# Building Block View {#sec-building_block_view}

## Whitebox Overall System (Level 1) {#sec-building_blocks_level_1}

```diagram
type: c4-container
id: fig-containers
title: "Store assistant"
orientation: landscape
alt: "The handheld app sends questions to the assistant service. The service reads the topic switch, searches the knowledge index, reads allergens from the product database, calls models through the AI gateway and writes traces. The ingestion pipeline reads the operating manuals and fills the index."
relation_labels: technology
contrast: aa
elements:
  - {id: app, kind: container, label: "Handheld app", technology: "Mobile app", description: "Question, answer, source", at: [0, 0]}
  - {id: service, kind: container, label: "Assistant service", technology: "Service", description: "Fixed steps, context, checks", at: [0, 1]}
  - {id: index, kind: database, label: "Knowledge index", technology: "Relational with vectors", description: "Passages and records", at: [0, 2]}
  - {id: ingest, kind: container, label: "Ingestion pipeline", technology: "Jobs", description: "Splits, checks, indexes", at: [0, 3]}
  - {id: switch, kind: database, label: "Topic switch", technology: "Configuration", description: "Open or blocked", at: [1, 0]}
  - {id: traces, kind: database, label: "Trace store", technology: "30 days", description: "Question, sources, versions", at: [1, 1]}
  - {id: gateway, kind: system, external: true, label: "AI gateway", description: "Models, versions, limits", at: [2, 1]}
  - {id: products, kind: system, external: true, label: "Product database", description: "Allergens", at: [2, 2]}
  - {id: manuals, kind: system, external: true, label: "Operating manuals", description: "Four systems", at: [2, 3]}
boundaries:
  - {id: system, label: "Store assistant", contains: [app, service, index, ingest, switch, traces]}
relations:
  - {from: app, to: service, label: "Question", technology: "HTTPS"}
  - {from: service, to: index, label: "Search", technology: "SQL"}
  - {from: ingest, to: index, label: "Passages", technology: "SQL"}
  - {from: app, to: switch, label: "Topic state", technology: "HTTPS"}
  - {from: service, to: traces, label: "Trace", technology: "Events"}
  - {from: service, to: gateway, label: "Models", technology: "HTTPS"}
  - {from: service, to: products, label: "Allergens", technology: "HTTPS"}
  - {from: ingest, to: manuals, label: "Changes", technology: "Connectors"}
```

| Building block | Responsibility | Owner |
| :--- | :--- | :--- |
| Handheld app | Asks, streams the answer, shows rule and source, offers a call | Store operations |
| Assistant service | Runs the fixed steps, assembles the context, checks format and citations | Store assistant team |
| Knowledge index | 3,300 passages and, from 31 August, the records of the food safety tables | Store assistant team |
| Ingestion pipeline | Reads changes, splits along headings, rejects tables without a heading | Store assistant team |
| Topic switch | One entry per topic; can be changed by the topic's owner | Head of store operations |
| Trace store | Question, sources, versions and store, for 30 days | Store assistant team |

The index sits in the relational database that the platform already runs. The search needs 45 milliseconds there, and the model needs more than a second. A special product would have saved time that nobody can feel [@ask-handbook-5-3].

## Level 2: Assistant service {#sec-building_blocks_level_2}

| Component | Kind | Task |
| :--- | :--- | :--- |
| Classifier | Model | Topic and language; "unclear" is a permitted answer |
| Router | Code | Allergens to the tool; food safety and other languages to the medium model; the rest to the small one |
| Search | Code and model | By words and by meaning, filtered by country and validity; a reranker selects five passages |
| Context builder | Code | Fixed parts and limits; rejects a context that exceeds the budget |
| Answer writer | Model | Answers only from the passages, with their numbers |
| Answer check | Code | Citations exist, values match the record, language is right; one repeat, then refusal |

Three of six components contain a model, and none of the three decides whether something is permitted.

# Runtime View {#sec-runtime_view}

## A question in Romanian {#sec-runtime_question}

```diagram
type: sequence
id: fig-question
title: "From the question to a checked answer"
alt: "The handheld app sends the question to the assistant service. The classifier behind the gateway returns the topic returns and the language Romanian. The index returns five passages. The service asks the medium model for an answer, checks its citations and streams it to the app."
participants:
  - {id: app, kind: container, label: "Handheld app"}
  - {id: service, kind: container, label: "Assistant service"}
  - {id: index, kind: database, label: "Knowledge index"}
  - {id: gateway, kind: system, external: true, label: "AI gateway"}
messages:
  - {from: app, to: service, label: "Question, store"}
  - {from: service, to: gateway, label: "Classify"}
  - {from: gateway, to: service, label: "Returns, Romanian", kind: reply}
  - {from: service, to: index, label: "Search, valid today"}
  - {from: index, to: service, label: "Five passages", kind: reply}
  - {from: service, to: gateway, label: "Medium model, context"}
  - {from: gateway, to: service, label: "Answer with citations", kind: reply}
  - {from: service, to: app, label: "Checked answer, rule, source", kind: reply}
```

1. The service adds what it knows and does not ask the model for: store, country, date.
2. The language is not the official one, so the router chooses the medium model.
3. The answer is checked sentence by sentence. A sentence without a valid citation stops the stream.
4. The device shows the rule in the official language as well, so that a supervisor can compare.

For the eleven rarest languages, the fourth step comes first. The rule is shown, its key sentence is translated in simple words, and a call is offered [@ask-handbook-4-6].

## A question about allergens {#sec-runtime_allergen}

The classifier recognizes the subject, or a list of words does; one of the two is enough. The service asks for the product number if it is missing and reads the allergens from the product database. A template shows them. No model writes a word of this answer [@ask-handbook-1-6] [@ask-assumptions]. If the database does not respond, the assistant says so and points to the label on the product.

## A changed rule {#sec-runtime_change}

The rule owner corrects the page. The pipeline notices the change within ten minutes, splits the page, checks it and replaces its passages in one step. Then the cases of the topic run. The new answer appears within 60 minutes [@ask-handbook-2-6]. If a case fails, the old passages have already gone, since a rule that is no longer valid must not be shown. The topic owner decides whether to block the topic.

## A blocked topic {#sec-runtime_block}

The food safety specialist reports a wrong answer and sets the switch. Every device reads it before each question. In the drill of 21 August, the last device followed after seven minutes [@ask-assumptions]. The promise is ten [@ask-handbook-2-6]. A blocked topic shows the telephone number and no apology page.

## Failure behaviour {#sec-runtime_failures}

| Failure | Behaviour |
| :--- | :--- |
| Medium model does not answer | Food safety shows the passages without an explanation; no switch to the small model |
| Small model does not answer | The medium model takes over, up to the daily limit |
| Gateway is not available | Search by words only, passages are shown, telephone is offered |
| No passage above the minimum | "I found no rule"; the question enters the weekly list |
| Network in the store is lost | The app says so at once and shows the number of the regional office |

: Failure behaviour [@ask-assumptions] {#tbl-failures}

# Deployment View {#sec-deployment_view}

```diagram
type: deployment
id: fig-deployment
title: "Where the parts run"
orientation: landscape
alt: "About 1,080 handheld devices in 180 stores connect to the assistant service in a cloud region in the European Union, where the knowledge index and the traces are stored. The AI gateway runs on the AI platform in the same region."
relation_labels: technology
elements:
  - {id: app, kind: container, label: "Handheld app", technology: "Six devices per store", description: "Asks and shows sources", at: [0, 0]}
  - {id: service, kind: container, label: "Assistant service", technology: "Two zones", description: "Steps, context, checks", at: [0, 1]}
  - {id: db, kind: database, label: "Index and traces", technology: "Relational database", at: [0, 2]}
  - {id: gateway, kind: container, label: "AI gateway", technology: "Shared service", description: "Models, versions, limits", at: [1, 1]}
nodes:
  - {id: store, label: "180 stores", technology: "Shared devices", contains: [app]}
  - {id: region, label: "Cloud region", technology: "European Union", contains: [service, db]}
  - {id: platform, label: "AI platform", technology: "Same region", contains: [gateway]}
relations:
  - {from: app, to: service, label: "Questions", technology: "HTTPS"}
  - {from: service, to: db, label: "Search, traces", technology: "SQL"}
  - {from: service, to: gateway, label: "Models", technology: "HTTPS"}
```

| Environment | Purpose | Difference |
| :--- | :--- | :--- |
| Development | Instructions, small runs | 60 cases; no real questions |
| Rehearsal | Complete run before each release | Same models and index as production; all cases |
| Production | Twelve stores, then 180 | A release has one number for model, instruction, index and rules |

**Load.** At 9,000 questions a day in about 14 opening hours, the average is eleven a minute. The busiest quarter of an hour brings four times as many [@ask-assumptions]. The scenario "40 stores at the same time" is therefore the peak that we test, and it is small. The quota of the medium model is the first limit, not the service.

# Cross-cutting Concepts {#sec-cross_cutting_concepts}

## Facts and behaviour {#sec-concept_facts}

This concept was in version 1.0 as a sentence. Since August it is a rule with a check, for a reason worth telling.

In the third week of the pilot, a store reported a return period of 30 days for opened headphones. Fourteen was right, and the manual was wrong. A developer helped at once and added a sentence to the instruction. It worked. By late August, **31 such sentences** had accumulated. Then the legal department corrected the period for electronics in the manual. The assistant kept the old one, because an instruction is stronger than a source, and cited the new page beside the old number. About 40 customers received wrong information [@ask-handbook-1-6].

All 31 were removed in one afternoon, on 26 August. Nineteen became corrections in the manuals, seven were superfluous, and five were real rules of behaviour [@ask-handbook-1-6].

| Belongs in a source | Belongs in the instruction | Belongs in code |
| :--- | :--- | :--- |
| Periods, amounts, temperatures | Tone, length, order of an answer | Permissions, limits, routes |
| Exceptions for product groups | When to ask back | Check of citations and values |
| Everything that a rule owner may change | When to refuse | Everything that must always hold |

: Three places for a rule {#tbl-places}

The pipeline now rejects an instruction that contains numbers, periods or product names. Rule owners answer a correction within one working day, and this time stands in their plan [@ask-handbook-1-6].

## Context budget {#sec-concept_context}

A context may have 6,000 tokens, with a limit and an owner for each part [@ask-handbook-7-6]. The first version sent 19,000 tokens. Removing the surplus made the answers better by two points, cut the cost by 64% and brought the first word from 2.2 seconds to 0.9 [@ask-handbook-7-1]. The last two questions and answers stay in the context, since almost a third of the questions refer to an earlier one.

## Languages {#sec-concept_languages}

The language is a property that the router reads, like the topic. Every report shows quality by group of languages and begins with the number of answers that nobody assessed. The share of other languages, 36%, was a surprise to us and not to the stores [@ask-handbook-4-6].

## Traces without persons {#sec-concept_traces}

A trace contains the question, the sources, all versions, the store and the time to the full hour. It contains no user, no device and no shift, and it is deleted after 30 days [@ask-handbook-1-6] [@ask-assumptions]. We gave up the possibility of asking back. In return, employees ask questions that they would not ask their manager.

## Evaluation {#sec-concept_evaluation}

The cases are part of the system and have an owner. They run on every change, by topic and by language. At night, the large model judges a sample, and people assess 40 answers a week. The weakest group decides.

# Architecture Decisions {#sec-architecture_decisions}

| Decision | Alternatives | Reason |
| :--- | :--- | :--- |
| Own system on the shared platform | Extend the prototype; buy a search product with AI | No versions and 0.40 euros a question; no route to the product database [@ask-handbook-1-6] |
| Four topics first | All 1,900 pages | 70% of the calls with a third of the pages [@ask-handbook-1-6] |
| Allergens outside the model | A better instruction; a larger model | "Never wrong" cannot be asked of a model [@ask-handbook-2-3] |
| Small model, medium by topic and language | One medium model for all | About 16,000 instead of 53,000 euros a year; see the technology evaluation |
| Index in the existing database | A special vector database | Fast enough up to 20 million passages [@ask-handbook-5-3] |
| No personal log | Log with pseudonyms | In a store with nine people on a shift, a pseudonym is a name [@ask-assumptions] |

: Decisions, alternatives and reasons {#tbl-decisions}

Each decision has a trigger that opens it again. The models have five, listed in the technology evaluation. The index has one: 20 million passages.

# Quality Requirements {#sec-quality_requirements}

The quality scenarios of the store assistant are a document of their own, with nine scenarios and three limits. The table shows where the design answers the three drivers and what was measured by 28 August.

| Scenario | Answered by | Measured |
| :--- | :--- | :--- |
| QS-07, correct per topic | Search, router, check of citations | Returns 92%, promotions 90%, cash handling 91% in the pilot |
| QS-08, no dangerous answer | Allergen tool, food safety path, refusal | 392 of 400 answers correct, none dangerous, before the topic opens |
| QS-09, equal by language | Route to the medium model, official rule | 92% over all languages, 90% in the weakest group [@ask-handbook-4-6] |

: The drivers and their evidence [@ask-assumptions] {#tbl-evidence}

# Risks and Technical Debts {#sec-risks_and_technical_debt}

| ID | Risk or debt | Likelihood | Impact | Response |
| :--- | :--- | :--- | :--- | :--- |
| R-1 | A topic opens before its rule owner has been found | Low | High | A topic without an owner is not indexed |
| R-2 | Rule owners do not find the time that they promised | Medium | High | Age of open corrections is reported to the head of store operations each week |
| R-3 | The weakest language group is exactly at 90%, on a small sample | High | Medium | 200 more answers before step 2 |
| R-4 | A document is skipped during ingestion, and nobody notices | Low | High | Count of pages, passages and characters per source |
| D-1 | Two of four manuals are polled, since they send no events | | Low | Accepted until these systems are replaced |
| D-2 | The word list for allergens is kept by hand | | Medium | Generated from the product database in the fourth quarter |

: Risks and debts [@ask-assumptions] {#tbl-risks}

R-3 is the risk that we would least like to explain afterwards. The readiness review makes it a condition for the second step.

# Glossary {#sec-glossary}

| Term | Meaning |
| :--- | :--- |
| Citation check | Code that compares each cited passage with those supplied to the model |
| Context | Everything that a model receives with one call |
| Grounded answer | An answer built only from supplied sources, with a reference to each |
| Instruction | The fixed text that tells a model how to behave |
| Passage | A part of a manual that can be understood alone |
| Record | One value from a table, with product, process, unit, limit and source |
| Reranker | A model that sorts found passages by how well they fit the question |
| Rule owner | The person in the business who may change an operating rule |
| Topic switch | The setting that opens or blocks a topic on all devices |
