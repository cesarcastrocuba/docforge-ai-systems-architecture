---
title: "A Fixed Process First and One Agent for the Rest"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-09-04"
decision_makers:
  - "Head of customer operations"
  - "Enterprise AI architect"
consulted:
  - "Employees of customer service"
  - "Payments team"
  - "Order services team"
  - "Privacy officer"
informed:
  - "AI governance board"
tags:
  - "agents"
  - "returns"
  - "autonomy"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

Returns are the second most frequent reason for contact with the order assistant. Simple cases run through a fixed process. About 18% do not fit: damaged on arrival, wrong item, partial delivery, gift, missing receipt [@ret-handbook-10-6].

An employee needs 14 minutes for such a case and consults up to five systems [@ret-handbook-10-6]. There are about 900 of them a week, which is 210 hours of work [@ret-assumptions]. The path differs from case to case. A photo raises a question, the answer leads to the carrier, and the carrier's scan changes the question.

Who should decide the next step in these cases: code, a model or a person?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- At least half of the difficult cases solved without a person [@ret-assumptions].
- No more wrong decisions in the whole process than employees make, about 2% in the weekly sample [@ret-assumptions].
- 60 cents per case at most [@ret-handbook-10-6].
- Simple cases stay as fast as they are.
- Refunds without an employee end at 20 euros, and the payment service enforces this for each payment [@ret-handbook-10-6]. The rule starts on 1 October, if the comparison with 4,000 cases that has run since July confirms it.
- Every step can be explained to a customer afterwards.

**Does the task need an agent at all?** We asked the handbook's five questions [@ret-handbook-10-5]. The path depends on results that nobody knows in advance. The result can be checked. A single error is small. The value exceeds the cost, and the systems can be reached with tools. Five times yes means that an agent is worth a test, not that it wins.

# Considered Options {#sec-options}

- Extend the workflow by five branches
- One agent for every return
- Workflow first, one agent for the rest
- Workflow first, a group of specialized agents for the rest

# Decision Outcome {#sec-outcome}

Chosen option: "Workflow first, one agent for the rest", because it solves more difficult cases than the workflow alone, leaves the simple cases untouched and keeps every action behind code.

We tested three options with 600 real cases from the 18% that do not fit [@ret-handbook-10-6]. An option had solved a case if it reached a decision without a person. A refund above 20 euros would still need an approval. Two experienced employees judged each decision without knowing which option had made it [@ret-assumptions].

| Option | Solved without a person | Wrong among the solved |
| :--- | ---: | ---: |
| Workflow with five more branches | 34% (204) | 2 of 204 |
| One agent for every return | 57% (342) | 14 of 342 |
| **Workflow first, one agent for the rest** | **61% (366)** | **7 of 366** |

: Test with 600 difficult cases. Shares from the handbook [@ret-handbook-10-6]; errors assumed [@ret-assumptions] {#tbl-test}

**The four points between 57% and 61% do not decide.** With 600 cases, such a difference can be chance. Two other results do. The agent for everything costs four times as much and makes the simple cases slower [@ret-handbook-10-6]. It also made twice as many errors, 14 against 7. That is an indication and no proof with such small numbers.

**The workflow is part of the winner.** Its branches solve 204 of the 600 cases. The agent solves 162 of the remaining 396, or 41%. The other 234 go to an employee with a prepared summary. **It also flatters the agent.** If the branches made their 2 errors here too, the agent made 5 errors in 162 cases, or 3.1%. The true value may lie between 1% and 7% [@ret-assumptions]. The process as a whole has 1.9%, with a range of 1% to 4%. It is as good as the employees, as far as 600 cases can show. The agent alone may not be. We therefore watch it separately.

The diagram shows who decides the next step in each of the tested options.

```diagram
type: compare
id: fig-forms
title: "Who decides the next step?"
alt: "Three options side by side. Workflow with five branches: code decides every step, and whatever is not foreseen goes to a person. Agent for every return: the model decides every step, also in simple cases. Workflow first, one agent for the rest, chosen: code decides before and after a free step, and the model decides within it."
items:
  - label: "Workflow, five branches"
    text: "Code decides each step. What nobody foresaw goes to a person."
  - label: "Agent for every return"
    text: "The model decides each step, also where the path is known."
  - label: "Workflow, then agent (chosen)"
    text: "Code opens and closes the case. In between, the model chooses among eight tools."
```

**What the free step contains.** The agent receives a case that code has opened. It has six reading tools and two that prepare an action [@ret-handbook-10-6]. It cannot close the case. Code checks the result against the order and carries out the action, or hands the case to an employee.

**What the agent does not get.** Changing an address and blocking an account do not exist as tools [@ret-handbook-10-6]. An instruction not to use them would be weaker.

**It keeps no memory.** The working state of a case is stored until 30 days after its end. The record of its decision is kept longer, and the agent cannot read it. The agent remembers nothing about a customer from one case to the next. In our examination of the order assistant, about two thirds of the benefit expected from a memory came from better access to existing systems [@ret-handbook-12-6]. Earlier returns are in the order system, where they are correct and can be deleted.

## Consequences {#sec-consequences}

- Good, because an employee's 210 hours a week become about 65. We expect 39% of the cases with ten minutes each, and one in twenty of the solved cases to be examined for ten minutes [@ret-assumptions]. The time for approving refunds above 20 euros comes in addition. We do not know it yet.
- Good, because the most frequent cases have a path that can be read and tested like any program.
- Good, because the agent can be switched off, and the process continues. Its cases then go to employees as today.
- Neutral, because every branch that we add to the workflow takes cases from the agent. We want that.
- Bad, because two mechanisms must be kept in step. A new return policy changes the branches, the agent's instruction and the cases.
- Bad, because an agent finds paths that nobody planned. We will see some of them only in operation.

## Confirmation {#sec-confirmation}

The introduction has steps, and the criteria are fixed now [@ret-assumptions]:

| Step | Period | The agent | Condition for the next step |
| :--- | :--- | :--- | :--- |
| Build and test | September to 13 November 2026 | Works on past cases | At least 55% solved and at most 3% wrong with 600 new cases |
| Propose | 1 December 2026 to 31 January 2027 | Proposes; an employee decides without seeing the proposal | At least 1,500 compared cases of the agent alone, 95% agreement, no serious error. Employees err too, and more cannot be expected |
| Act | From 1 February 2027 | Acts within its mandate | One in twenty refunds is examined |

: Three steps with conditions {#tbl-steps}

The first condition allows 3% because 600 cases cannot tell 2% from 3%. In operation, the 2% of the employees apply. The agent is installed before the freeze of mid-November and only proposes during the peak. An error is serious if a customer loses money or a right.

In operation, a case ends after 15 steps, three minutes or 60 cents, whichever comes first [@ret-assumptions]. It then goes to an employee.

# Pros and Cons of the Options {#sec-pros-cons}

## Extend the workflow by five branches {#sec-option-workflow}

- Good, because it makes the fewest errors, and each has a line of code as its cause.
- Good, because it costs almost nothing per case.
- Bad, because it solves only a third. In the other cases, the sequence of the questions depends on the answers.

## One agent for every return {#sec-option-agent}

- Good, because there is only one mechanism.
- Bad, because it costs four times as much [@ret-handbook-10-6]. More than four fifths of the returns do not need its freedom.
- Bad, because a simple return would depend on a model that can fail.

## Workflow first, one agent for the rest {#sec-option-chosen}

- Good, because it solves most cases, and the freedom is limited to one step.
- Good, because the 234 unsolved cases arrive with a summary and the evidence.
- Bad, because the test says nothing about cases in which a customer wants to deceive us. The 600 cases contained none that we know of.

## Workflow first, a group of agents for the rest {#sec-option-group}

A supplier proposed specialists for photos, carriers and policy, with a coordinator. We did not test this with our cases. The evidence comes from the queries of our suppliers, with 400 cases in the same year [@ret-handbook-11-6]:

- Bad, because the group was correct in 83% of cases for 41 cents. Routing by code followed by one agent reached 88% for 7 cents.
- Bad, because each handover can lose a restriction. In the trial, a question about a cold chain became a fact after four handovers, and a dairy was told that its invoice would be reduced.
- Good, if tasks run in parallel or need separate rights. Neither is true for a return today.

# More Information {#sec-more}

The levels of authority and the limits will be in the agent's mandate, which the AI governance board approves before the third step. We decide again if the branches solve more than half of the difficult cases, if the process makes more wrong decisions than employees in two months in succession, if the agent alone exceeds 4%, or if a part of the agent needs rights that the others must not have.
