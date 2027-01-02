# Store Assistant Architecture Document

*Grounded answers for 220 stores: facts in sources, rules in code, language in models*

2026-08-28
<a id="sec-introduction_and_goals"></a>

# Introduction and Goals

The store assistant answers questions of store employees about operating rules. It runs on the six shared handheld devices of each store and shows a source for every answer [1]. It informs and never acts.

A prototype already existed when the project began. A developer had sent all manuals to a large model, and it answered remarkably well for 0.40 euros a question. It had no versions, no owners and no measurement [1]. This document describes the system that replaced it, for the teams that build and run it, for the platform team, and for the panel that decides on 28 August about the first 28 stores.

It does not repeat the requirements or the comparison of models. They stand in the two other documents of this case.

This document follows [arc42 9.1](https://arc42.org), [C4 model](https://c4model.com) and ISO/IEC/IEEE 42010:2022 (viewpoints annex). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-requirements_overview"></a>

## Requirements Overview

| ID | Requirement | Source |
| :--- | :--- | :--- |
| F-1 | Answer questions about returns, promotions, cash handling and food safety from the operating rules. | [1] |
| F-2 | Show the rule and its source with every answer, also in the official language. | [1] |
| F-3 | Answer questions about allergens only from the product database. | [1] |
| F-4 | Say so if no rule exists, offer the regional office, and report missing rules every week. | [1] |
| F-5 | Answer in the language of the question. | [1] |
| F-6 | Block a topic on all devices when its owner asks for it. | [2] |

The four topics cover 640 of 1,900 pages and 70% of 5,200 monthly calls [1].

<a id="sec-quality_goals"></a>

## Quality Goals

The scoping workshop chose three leading qualities, in this order [1].

| Rank | Quality goal | Scenario | Why it ranks here |
| :--- | :--- | :--- | :--- |
| 1 | Safety | No dangerous statement on food safety | Harm to health cannot be corrected later |
| 2 | Verifiability | Every answer shows a source that a colleague can open | Employees must be able to check faster than they could search |
| 3 | Speed | First words within three seconds in 95% of the questions | A customer is waiting |

The order decides conflicts. When safety and speed disagree, a food question may take longer, and the assistant may refuse.

<a id="sec-stakeholders"></a>

## Stakeholders

| Role | Concern | Where this document answers it |
| :--- | :--- | :--- |
| Store employee | A short, correct answer in my language, at once | [A question in Romanian](#sec-runtime_question), [Languages](#sec-concept_languages) |
| Head of store operations (sponsor) | Fewer calls; no topic below its threshold | [Quality Requirements](#sec-quality_requirements) |
| Rule owner | My correction takes effect today | [A changed rule](#sec-runtime_change) |
| Food safety specialist | I can stop my topic alone | [A blocked topic](#sec-runtime_block) |
| Works council, data protection officer | Nobody can see who asked | [Traces without persons](#sec-concept_traces) |
| Security team | A text in a manual cannot steer the system | [Security](#sec-concept_security) |
| AI platform team | Known load, one way to the models | [Deployment View](#sec-deployment_view) |
| Regional office | I receive the questions that the assistant cannot answer | [Business Context](#sec-business_context) |

<a id="sec-architecture_constraints"></a>

# Architecture Constraints

| Constraint | Hardness | Consequence for the design |
| :--- | :--- | :--- |
| No personal log of employees [1] | Agreement with the works council | Traces carry the store and no user; feedback is anonymous |
| Models only through the gateway, processed in the European Union [3] | Policy | No direct call to a provider; versions are pinned in the gateway |
| 60,000 euros a year for operation [3] | Budget | Small models first; a limit per question and per day |
| Five people, twelve weeks until the pilot [1] | Plan | Gateway, evaluation and identity are used and not built |
| Six shared devices per store, weak network in cold rooms [1] [4] | Physical | Answers appear sentence by sentence; the application shows its state when the connection is lost |
| Four systems hold the rules [1] | Habit | One ingestion with four connectors; the manuals stay where they are |

**Convention.** An instruction contains behaviour and no facts. Numbers, periods and product names belong to a source with an owner. The pipeline rejects an instruction that contains them ([Facts and behaviour](#sec-concept_facts)).

<a id="sec-context_and_scope"></a>

# Context and Scope

The boundary was drawn with cards on a wall. Eleven parts had an owner after two hours, and six had none [1].

<a id="sec-business_context"></a>

## Business Context

<a id="fig-context"></a>

![Store employees ask the store assistant. It receives the rules from the operating manuals, reads allergens from the product database and calls models through the AI platform. Rule owners correct the manuals, and the regional office receives questions without an answer.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Store assistant

| Partner | Gives the system | Receives from it | Agreement |
| :--- | :--- | :--- | :--- |
| Store employees | Questions, "this is wrong" | Answer, rule, source | None needed; paid training hours |
| Rule owners | Corrected rules within one working day | List of missing rules, every week | Time included in their plan [1] |
| Food safety specialist | Approved tables, assessment of samples | Wrong answers on the topic | One day a week [4] |
| Regional offices | An answer by telephone | Questions without a rule | Staff unchanged during the introduction |
| Product database | Allergens and ingredients | Product number | Read access; answer within 300 ms [5] |

The people in this table do not run on a server, and the system fails without them. We learned that in August ([Facts and behaviour](#sec-concept_facts)).

**Outside the scope:** questions about customers or colleagues, work contracts, the franchise stores, and every action such as booking a return. The assistant recognizes these questions and says where to go.

<a id="sec-technical_context"></a>

## Technical Context

| Channel | Protocol | Carries |
| :--- | :--- | :--- |
| Handheld to assistant | HTTPS, answer in checked parts | Question, language, store, topic state |
| Assistant to gateway | HTTPS, one identity for the system | Context of at most 6,000 tokens; answer [6] |
| Connectors to manuals | Events from two systems, polling every ten minutes in the two others [5] | Changed pages with owner and validity |
| Assistant to product database | HTTPS, read only | Product number; list of allergens |

<a id="sec-solution_strategy"></a>

# Solution Strategy

The strategy is a division of work. **Models handle language, sources hold facts, and code enforces rules.** Each decision below follows from it.

| Quality goal | Approach | Where |
| :--- | :--- | :--- |
| Safety | Texts about allergens are kept out of the index; food safety has its own path, model and threshold | [A question about allergens](#sec-runtime_allergen) |
| Verifiability | The model may only use supplied passages; code checks each citation before the answer is shown | [A question in Romanian](#sec-runtime_question) |
| Speed | Small model where it passes, a strict context budget, the rule before the explanation | [Context budget](#sec-concept_context) |

The pattern has a name: **grounded answers**, with one tool for allergens. We did not need an agent. The steps are always the same, and code knows them in advance.

<a id="sec-building_block_view"></a>

# Building Block View

<a id="sec-building_blocks_level_1"></a>

## Whitebox Overall System (Level 1)

<a id="fig-containers"></a>

![The handheld app sends questions to the assistant service. The service reads the topic switch before every question, searches the knowledge index, reads allergens from the product database, calls models through the AI gateway and writes traces. The ingestion pipeline reads the operating manuals and fills the index.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Store assistant

| Building block | Responsibility | Owner |
| :--- | :--- | :--- |
| Handheld app | Asks, shows rule, source and checked answer, offers a call | Store operations |
| Assistant service | Runs the fixed steps, assembles the context, checks format and citations | Store assistant team |
| Knowledge index | 3,300 passages [7] and, from 31 August, the records of the food safety tables | Store assistant team |
| Ingestion pipeline | Reads changes, splits along headings, rejects tables without a heading, keeps allergen texts out, flags text that addresses a model | Store assistant team |
| Topic switch | One entry per topic; can be changed by the topic's owner with a personal sign-in | Head of store operations |
| Trace store | Question, sources, versions and store, for 30 days | Store assistant team |

The index sits in the relational database that the platform already runs. The search needs 45 milliseconds there, and the model needs more than a second. A special product would have saved time that nobody can feel [8].

<a id="sec-building_blocks_level_2"></a>

## Level 2: Assistant service

| Component | Kind | Task |
| :--- | :--- | :--- |
| Classifier | Model | Topic and language; "unclear" is a permitted answer |
| Router | Code | Allergens to the tool; food safety and other languages to the medium model; the rest to the small one |
| Search | Code and model | By words and by meaning, filtered by country and validity; a reranker selects five passages |
| Context builder | Code | Fixed parts and limits; rejects a context that exceeds the budget |
| Answer writer | Model | Answers only from the passages, with their numbers |
| Answer check | Code | Checks each sentence: citation exists, values match the record, language is right; one repeat, then the rule alone |

Three of six components contain a model, and none of the three decides whether something is permitted.

<a id="sec-runtime_view"></a>

# Runtime View

<a id="sec-runtime_question"></a>

## A question in Romanian

<a id="fig-question"></a>

![The handheld app sends the question to the assistant service. The classifier behind the gateway returns the topic returns and the language Romanian. The index returns five passages. The service asks the medium model for an answer, checks each sentence and sends it to the app.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: From the question to a checked answer

1. The service adds what it knows and does not ask the model for: store, country, date.
2. The language is not the official one, so the router chooses the medium model.
3. The device shows the rule and its source first, in the official language. A supervisor can compare, and the employee can already read.
4. Each sentence of the explanation is checked and appears only after its check. If one fails twice, the device removes the generated text, keeps the rule and offers a call.

Food safety does not appear in parts. The approved record is shown at once, and the explanation follows complete or not at all.

For the eleven rarest languages, there is no free explanation. The rule is shown, its key sentence is translated in simple words, and a call is offered [3]. Food safety is stricter: until a language group has its own cases, it receives the approved record and the offer of a call [5].

<a id="sec-runtime_allergen"></a>

## A question about allergens

The classifier recognizes the subject, or a list of words does; one of the two is enough. The service asks for the product number if it is missing and reads the allergens from the product database. A template shows them. No model writes a word of this answer [1] [5]. Some questions will slip past both checks, such as "can my customer with a nut problem eat this?". The pipeline therefore keeps passages about allergens out of the index. Such a question finds no rule and ends in a refusal. If the database does not respond, the assistant says so and points to the label on the product.

<a id="sec-runtime_change"></a>

## A changed rule

The rule owner corrects the page. The pipeline notices the change within ten minutes, splits the page, checks it and replaces its passages in one step. Then the cases of the topic run. The new answer appears within 60 minutes [2]. If a case fails, the old passages have already gone, since a rule that is no longer valid must not be shown. Food safety then closes automatically if an answer is dangerous or fewer than 97% are correct. For the other topics, the topic owner is called and decides.

<a id="sec-runtime_block"></a>

## A blocked topic

The food safety specialist reports a wrong answer and sets the switch. The service reads it before every question, so no new answer leaves after that moment. The devices refresh their display on their own. In the drill of 20 August in the twelve pilot stores, the last device followed after seven minutes [5]. The promise is ten [2]. A blocked topic shows the telephone number and no apology page.

<a id="sec-runtime_failures"></a>

## Failure behaviour

<a id="tbl-failures"></a>**Table 10.** Failure behaviour [5]

| Failure | Behaviour |
| :--- | :--- |
| Medium model does not answer | Food safety shows the passages without an explanation; no switch to the small model |
| Small model does not answer | The medium model takes over, up to the daily limit |
| Gateway is not available | Search by words only, passages are shown, telephone is offered |
| No passage above the minimum | "I found no rule"; the question enters the weekly list |
| Network in the store is lost | The app says so at once and shows the number of the regional office |

<a id="sec-deployment_view"></a>

# Deployment View

<a id="fig-deployment"></a>

![About 1,320 shared handheld devices, six in each of 220 stores and part of their 2,900 handhelds, connect to the assistant service in a cloud region in the European Union, where the knowledge index and the traces are stored. The AI gateway runs on the AI platform in the same region.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: Where the parts run

| Environment | Purpose | Difference |
| :--- | :--- | :--- |
| Development | Instructions, small runs | 60 cases; no real questions |
| Rehearsal | Complete run before each release | Same models and index as production; all cases |
| Production | Twelve stores, then 220 | A release has one number for models, instruction and code |

The index changes several times a day, whenever a manual does. It therefore has a number of its own, and every trace carries both.

**Return.** The previous release stays installed. The team on duty can restore it within 15 minutes, without a new build. A step back in the index restores the passages of one source and never an expired rule [5].

**Load.** At 9,000 questions a day in about 14 opening hours, the average is eleven a minute. The busiest quarter of an hour brings four times as many [5]. The scenario "40 stores at the same time" is therefore the peak that we test, and it is small. The quota of the medium model is the first limit, not the service.

<a id="sec-cross_cutting_concepts"></a>

# Cross-cutting Concepts

<a id="sec-concept_facts"></a>

## Facts and behaviour

This concept was in version 1.0 as a sentence. Since August it is a rule with a check, for a reason worth telling.

In the third week of the pilot, a store reported a return period of 30 days for opened headphones. Fourteen was right, and the manual was wrong. A developer helped at once and added a sentence to the instruction. It worked. By late August, **31 such sentences** had accumulated. Then the legal department corrected the period for electronics in the manual. The assistant kept the old one, because an instruction is stronger than a source, and cited the new page beside the old number. About 40 customers received wrong information [1].

All 31 were removed in one afternoon, on 26 August. Nineteen became corrections in the manuals, seven were superfluous, and five were real rules of behaviour [1].

<a id="tbl-places"></a>**Table 12.** Three places for a rule

| Belongs in a source | Belongs in the instruction | Belongs in code |
| :--- | :--- | :--- |
| Periods, amounts, temperatures | Tone, length, order of an answer | Permissions, limits, routes |
| Exceptions for product groups | When to ask back | Check of citations and values |
| Everything that a rule owner may change | When to refuse | Everything that must always hold |

The pipeline now rejects an instruction that contains numbers, periods or product names. Rule owners answer a correction within one working day, and this time stands in their plan [1].

<a id="sec-concept_context"></a>

## Context budget

A context may have 6,000 tokens, with a limit and an owner for each part [6]. The first version sent 19,000 tokens. Removing the surplus made the answers better by two points, cut the cost by 64% and brought the first word from 2.2 seconds to 0.9 [9]. The last two questions and answers stay in the context, since almost a third of the questions refer to an earlier one.

<a id="sec-concept_languages"></a>

## Languages

The language is a property that the router reads, like the topic. Every report shows quality by group of languages and begins with the number of answers that nobody assessed. The share of other languages, 36%, was a surprise to us and not to the stores [3].

<a id="sec-concept_traces"></a>

## Traces without persons

A trace contains the question, the sources, all versions, the store, the time to the minute and a random number for the conversation. The number changes when the history ends, and no table connects it with a device or a shift. A trace contains no user, and it is deleted after 30 days [1] [5]. The works council agreed to the minute, since a wrong answer cannot be matched with a release without it. In return, traces are never compared with shift plans. We gave up the possibility of asking back. In return, employees ask questions that they would not ask their manager.

<a id="sec-concept_evaluation"></a>

## Evaluation

The cases are part of the system and have an owner. They run on every change, by topic and by language. At night, the large model judges a sample, and people assess 40 answers a week. The weakest group decides.

A clean test does not prove safety. No dangerous answer in 400 still allows a true rate of up to about 0.75%. At full extension, with about 990 food questions a day, that would be seven answers a day [5]. The weekly sample of the food safety specialist and the topic switch are therefore parts of the design and no extras.

<a id="sec-concept_security"></a>

## Security

Manuals and questions are untrusted text. A supplier's leaflet that somebody copies into a manual can contain a sentence for a model, and so can a question.

- **No tools for the answer writer.** It receives passages and returns text. The worst that a hidden sentence can cause is a wrong text, and the answer check compares that with the source.
- **Flagged passages.** The pipeline stops a passage that addresses a model, and the rule owner decides about it. QS-10 tests this with 40 planted pages.
- **A named person at the switch.** Only the owners of a topic and their deputies may open or close it, with a personal sign-in. Each change is logged with its reason.
- **One identity for the service.** It may read the index and the product database, and write traces. Nothing else.

The rule against a personal log does not cover the switch. It protects employees who ask, and the switch belongs to people who decide.

<a id="sec-concept_operation"></a>

## Operation and alerts

<a id="tbl-alerts"></a>**Table 13.** Alerts and their owners [5]

| Signal | Alert | Who reacts |
| :--- | :--- | :--- |
| Refusals per topic | Twice the usual share within an hour | Store assistant team |
| Failed answer checks | Over 5% within an hour | Store assistant team |
| First checked sentence | Over 3 seconds in more than 5% of questions | AI platform team |
| A case fails after a change | At once; food safety closes by itself below its threshold | Topic owner |
| Cost per day | Over 120 euros | Store assistant team |

The third column matters most. An alert without a name is a statistic.

<a id="sec-concept_accessibility"></a>

## Accessibility

The app is used in cold rooms, with gloves, and by people with low vision. It follows WCAG 2.2 at level AA, stays complete at a text size of 200% and works with a screen reader. Every target can be hit with a glove (QS-12).

<a id="sec-architecture_decisions"></a>

# Architecture Decisions

<a id="tbl-decisions"></a>**Table 14.** Decisions, alternatives and reasons

| Decision | Alternatives | Reason |
| :--- | :--- | :--- |
| Own system on the shared platform | Extend the prototype; buy a search product with AI | No versions and 0.40 euros a question; no route to the product database [1] |
| Four topics first | All 1,900 pages | 70% of the calls with a third of the pages [1] |
| Allergens outside the model | A better instruction; a larger model | "Never wrong" cannot be asked of a model [10] |
| Small model, medium by topic and language | One medium model for all | About 30,000 instead of 53,000 euros a year; see the technology evaluation |
| Index in the existing database | A special vector database | Fast enough at 1.4 million passages; examined again at 20 million [8] |
| No personal log | Log with pseudonyms | In a store with nine people on a shift, a pseudonym is a name [5] |

Each decision has a trigger that opens it again. The models have five, listed in the technology evaluation. The index has one: 20 million passages.

<a id="sec-quality_requirements"></a>

# Quality Requirements

The quality scenarios of the store assistant are a document of their own, with twelve scenarios and three limits. The table shows where the design answers the three drivers and the speed, and what was measured by 28 August.

<a id="tbl-evidence"></a>**Table 15.** The drivers and their evidence [5]

| Scenario | Answered by | Measured |
| :--- | :--- | :--- |
| QS-07, correct per topic | Search, router, check of citations | Returns 92%, promotions 90%, cash handling 91% in the pilot |
| QS-08, no dangerous answer | Allergen tool, food safety path, refusal | 392 of 400 answers correct and none dangerous, before the topic opens; other languages wait for their own cases |
| QS-02, first reaction | Small model, context budget, rule first | 95% of the questions within 2.6 seconds in the pilot stores |
| QS-09, equal by language | Route to the medium model, official rule | 92% over all languages, 90% in the weakest group [3] |

<a id="sec-risks_and_technical_debt"></a>

# Risks and Technical Debts

<a id="tbl-risks"></a>**Table 16.** Risks and debts [5]

| ID | Risk or debt | Likelihood | Impact | Response |
| :--- | :--- | :--- | :--- | :--- |
| R-1 | A topic opens before its rule owner has been found | Low | High | A topic without an owner is not indexed |
| R-2 | Rule owners do not find the time that they promised | Medium | High | Age of open corrections is reported to the head of store operations each week |
| R-3 | The weakest language group is exactly at 90%, on a small sample | High | Medium | 200 more answers before step 2 |
| R-4 | A document is skipped during ingestion, and nobody notices | Low | High | Count of pages, passages and characters per source |
| R-5 | A dangerous answer in a food question that no case covers | Medium | High | Weekly sample, topic switch, record shown first |
| D-1 | Two of four manuals are polled, since they send no events | | Low | Accepted until these systems are replaced |
| D-2 | The word list for allergens is kept by hand | | Medium | Generated from the product database in the fourth quarter |

R-3 is the risk that we would least like to explain afterwards. The readiness review makes it a condition for the second step.

<a id="sec-glossary"></a>

# Glossary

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

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 1.6: Worked Example — Scoping the Store Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch01-ai-systems-architecture-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 2.6: Worked Example — Requirements for the Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.6: Worked Example — Choosing Models for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 6.6: Worked Example — Retrieval for Store Procedures*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.qmd
5. DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 7.6: Worked Example — A Context Budget for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch07-context-architecture.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 6.1: Ingestion and Chunking*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 5.3: Feature and Embedding Stores*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch05-data-architecture-for-ai-systems.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 7.1: The Context Window as a Budget*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch07-context-architecture.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 2.3: Functional and Quality Requirements*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
