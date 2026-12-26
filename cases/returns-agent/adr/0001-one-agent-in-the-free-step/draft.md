# A Fixed Process First and One Agent for the Rest

2026-09-04
<a id="sec-context"></a>

# Context and Problem Statement

Returns are the second most frequent reason for contact with the order assistant. Simple cases run through a fixed process. About 18% do not fit: damaged on arrival, wrong item, partial delivery, gift, missing receipt [1].

An employee needs 14 minutes for such a case and consults up to five systems [1]. There are about 900 of them a week, which is 210 hours of work [2]. The path differs from case to case. A photo raises a question, the answer leads to the carrier, and the carrier's scan changes the question.

Who should decide the next step in these cases: code, a model or a person?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- At least half of the difficult cases solved without a person [2].
- No more wrong decisions in the whole process than employees make, about 2% in the weekly sample [2].
- 60 cents per case at most [1].
- Simple cases stay as fast as they are.
- Refunds without an employee end at 20 euros, and the payment service enforces this for each payment [1]. The rule starts on 1 October, if the comparison with 4,000 cases that has run since July confirms it.
- Every step can be explained to a customer afterwards.

**Does the task need an agent at all?** We asked the handbook's five questions [3]. The path depends on results that nobody knows in advance. The result can be checked. A single error is small. The value exceeds the cost, and the systems can be reached with tools. Five times yes means that an agent is worth a test, not that it wins.

<a id="sec-options"></a>

# Considered Options

- Extend the workflow by five branches
- One agent for every return
- Workflow first, one agent for the rest
- Workflow first, a group of specialized agents for the rest

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Workflow first, one agent for the rest", because it solves more difficult cases than the workflow alone, leaves the simple cases untouched and keeps every action behind code.

We tested three options with 600 real cases from the 18% that do not fit [1]. An option had solved a case if it reached a decision without a person. A refund above 20 euros would still need an approval. Two experienced employees judged each decision without knowing which option had made it [2].

<a id="tbl-test"></a>**Table 1.** Test with 600 difficult cases. Shares from the handbook [1]; errors assumed [2]

| Option | Solved without a person | Wrong among the solved |
| :--- | ---: | ---: |
| Workflow with five more branches | 34% (204) | 2 of 204 |
| One agent for every return | 57% (342) | 14 of 342 |
| **Workflow first, one agent for the rest** | **61% (366)** | **7 of 366** |

**The four points between 57% and 61% do not decide.** With 600 cases, such a difference can be chance. Two other results do. The agent for everything costs four times as much and makes the simple cases slower [1]. It also made twice as many errors, 14 against 7. That is an indication and no proof with such small numbers.

**The workflow is part of the winner.** Its branches solve 204 of the 600 cases. The agent solves 162 of the remaining 396, or 41%. The other 234 go to an employee with a prepared summary. **It also flatters the agent.** If the branches made their 2 errors here too, the agent made 5 errors in 162 cases, or 3.1%. The true value may lie between 1% and 7% [2]. The process as a whole has 1.9%, with a range of 1% to 4%. It is as good as the employees, as far as 600 cases can show. The agent alone may not be. We therefore watch it separately.

The diagram shows who decides the next step in each of the tested options.

<a id="fig-forms"></a>

![Three options side by side. Workflow with five branches: code decides every step, and whatever is not foreseen goes to a person. Agent for every return: the model decides every step, also in simple cases. Workflow first, one agent for the rest, chosen: code decides before and after a free step, and the model decides within it.](draft_files/diagram-1.svg)

Figure 1. Compare diagram: Who decides the next step?

**What the free step contains.** The agent receives a case that code has opened. It has six reading tools and two that prepare an action [1]. It cannot close the case. Code checks the result against the order and carries out the action, or hands the case to an employee.

**What the agent does not get.** Changing an address and blocking an account do not exist as tools [1]. An instruction not to use them would be weaker.

**It keeps no memory.** The working state of a case is stored until 30 days after its end. The record of its decision is kept longer, and the agent cannot read it. The agent remembers nothing about a customer from one case to the next. In our examination of the order assistant, about two thirds of the benefit expected from a memory came from better access to existing systems [4]. Earlier returns are in the order system, where they are correct and can be deleted.

<a id="sec-consequences"></a>

## Consequences

- Good, because an employee's 210 hours a week become about 65. We expect 39% of the cases with ten minutes each, and one in twenty of the solved cases to be examined for ten minutes [2]. The time for approving refunds above 20 euros comes in addition. We do not know it yet.
- Good, because the most frequent cases have a path that can be read and tested like any program.
- Good, because the agent can be switched off, and the process continues. Its cases then go to employees as today.
- Neutral, because every branch that we add to the workflow takes cases from the agent. We want that.
- Bad, because two mechanisms must be kept in step. A new return policy changes the branches, the agent's instruction and the cases.
- Bad, because an agent finds paths that nobody planned. We will see some of them only in operation.

<a id="sec-confirmation"></a>

## Confirmation

The introduction has steps, and the criteria are fixed now [2]:

<a id="tbl-steps"></a>**Table 2.** Three steps with conditions

| Step | Period | The agent | Condition for the next step |
| :--- | :--- | :--- | :--- |
| Build and test | September to 13 November 2026 | Works on past cases | At least 55% solved and at most 3% wrong with 600 new cases |
| Propose | 1 December 2026 to 31 January 2027 | Proposes; an employee decides without seeing the proposal | At least 1,500 compared cases of the agent alone, 95% agreement, no serious error. Employees err too, and more cannot be expected |
| Act | From 1 February 2027 | Acts within its mandate | One in twenty refunds is examined |

The first condition allows 3% because 600 cases cannot tell 2% from 3%. In operation, the 2% of the employees apply. The agent is installed before the freeze of mid-November and only proposes during the peak. An error is serious if a customer loses money or a right.

In operation, a case ends after 15 steps, three minutes or 60 cents, whichever comes first [2]. It then goes to an employee.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-workflow"></a>

## Extend the workflow by five branches

- Good, because it makes the fewest errors, and each has a line of code as its cause.
- Good, because it costs almost nothing per case.
- Bad, because it solves only a third. In the other cases, the sequence of the questions depends on the answers.

<a id="sec-option-agent"></a>

## One agent for every return

- Good, because there is only one mechanism.
- Bad, because it costs four times as much [1]. More than four fifths of the returns do not need its freedom.
- Bad, because a simple return would depend on a model that can fail.

<a id="sec-option-chosen"></a>

## Workflow first, one agent for the rest

- Good, because it solves most cases, and the freedom is limited to one step.
- Good, because the 234 unsolved cases arrive with a summary and the evidence.
- Bad, because the test says nothing about cases in which a customer wants to deceive us. The 600 cases contained none that we know of.

<a id="sec-option-group"></a>

## Workflow first, a group of agents for the rest

A supplier proposed specialists for photos, carriers and policy, with a coordinator. We did not test this with our cases. The evidence comes from the queries of our suppliers, with 400 cases in the same year [5]:

- Bad, because the group was correct in 83% of cases for 41 cents. Routing by code followed by one agent reached 88% for 7 cents.
- Bad, because each handover can lose a restriction. In the trial, a question about a cold chain became a fact after four handovers, and a dairy was told that its invoice would be reduced.
- Good, if tasks run in parallel or need separate rights. Neither is true for a return today.

<a id="sec-more"></a>

# More Information

The levels of authority and the limits will be in the agent's mandate, which the AI governance board approves before the third step. We decide again if the branches solve more than half of the difficult cases, if the process makes more wrong decisions than employees in two months in succession, if the agent alone exceeds 4%, or if a part of the agent needs rights that the others must not have.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 10.6: Worked Example — A Returns Agent with Refund Limits*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch10-agent-architecture-patterns.qmd
2. DocForge AI systems architecture examples (2026). *A limit is not a format: illustrative assumptions (cases/returns-agent/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 10.5: When Not to Use an Agent*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch10-agent-architecture-patterns.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 12.6: Worked Example — Memory for the Customer Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch12-memory-and-state-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 11.6: Worked Example — One Agent or Four for Supplier Queries*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch11-multi-agent-systems-and-protocols.qmd
