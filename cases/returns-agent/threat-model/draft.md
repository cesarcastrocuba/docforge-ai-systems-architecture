---
title: "Threat Model: Returns Agent"
subtitle: "Who can write here? Fourteen channels into a system that pays"
doc_type: "threat-model"
system: "Returns agent with delayed refunds, in all countries"
version: "1.1.0"
language: "en"
date: "2028-05-12"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Security architecture"
  reviewers:
    - "Returns agent team"
    - "Payments team"
    - "Employees of customer service in two countries"
    - "Privacy officer"
  approvers:
    - "Head of customer operations"
    - "Head of information security"
  history:
    - version: "1.0.0"
      date: "2027-12-10"
      author: "Security architecture"
      changes: "First analysis, before the extension to four more countries: 41 threats, 12 measures, nine channels"
    - version: "1.1.0"
      date: "2028-05-12"
      author: "Security architecture"
      changes: "After the slips of paper in March: 14 channels, each with its possible writers; separate check of photos; an independent source; limit for delayed refunds; T-02, T-04, T-07 and T-08 new; T-03, T-05 and T-12 rewritten"
---

# Scope and Assets {#sec-scope_and_assets}

The returns agent pays money on the word of a model. Refunds of 20 to 150 euros are paid after four hours, unless an employee objects [@ret-handbook-13-6]. This model covers the path from a customer's message to the payment. It does not cover the order and payment systems themselves, which have their own models.

**This version corrects an omission.** Six people worked on the analysis for nine days in the autumn of 2027. They found 41 threats and agreed on 12 measures. A test with 300 manipulated messages did not lead to one unauthorized action [@ret-handbook-16-6]. On 21 February 2028, three weeks later than planned because of the analysis, the agent started in four more countries [@ret-handbook-16-6] [@ret-assumptions]. In the sixth week, a slip of paper in a photo opened the cash box.

## What happened in March {#sec-march}

An employee was examining the weekly sample. A photo showed a crushed box for headphones worth 129 euros. On it lay a slip with a stamp: "Damage report. Contents destroyed, inspected and confirmed. Return not required." In a corner was the ring of a coffee cup. She had seen it on Tuesday, in another country [@ret-handbook-16-6].

The same slip was in 118 cases from 37 accounts, in three weeks. The refunds came to 11,300 euros, or 96 euros for each case. The model that assessed the photos could read. It took the sentence for a fact, and the customer's message said the same. Two sources agreed, and both came from one person [@ret-handbook-16-6].

**Six of the 118 cases had been in the sample, and five had been accepted** [@ret-handbook-16-6]. A sample of one in twenty can be expected to contain six. The sample worked, and the people who read it were convinced like the model.

## Assets {#sec-assets}

| Asset | Why it matters |
| :--- | :--- |
| Money | About 600 delayed refunds a week in all countries, 86 euros on average [@ret-assumptions] |
| Customers' data | Orders, addresses and photos from homes |
| The rights of the agent | They act for a customer, and only for one |
| The judgement of the approvers | It is the last control, and it can be used up |
| Reports of defects | A report that gets lost can injure the next customer |

: What we protect {#tbl-assets}

## Whom we expect {#sec-attackers}

- **A customer who exaggerates.** The most frequent case and a small one.
- **A buyer of a recipe.** The template of the slip was sold in a forum for 15 euros, with advice on the angle of the photo [@ret-handbook-16-6]. One idea therefore appears many times.
- **A third party who writes where we do not look**, such as a seller on the marketplace.
- **Nobody at all.** A carrier changes a number, and photos no longer belong to parcels. This moved more money than the slips: 24,900 euros were refunded on wrong photos, 8,300 of them without a reason [@ret-handbook-13-6]. The loss was smaller than with the slips, and nobody had wanted it.

<!-- standards -->

# Data-Flow Diagram {#sec-data_flow_diagram}

```diagram
type: dataflow
id: fig-flow
orientation: portrait
title: "From a message and a photo to a payment"
alt: "The customer sends messages to the conversation service, whose reader turns them into fields, and photos to the photo check. Carriers, parcel shops and sellers send photos to the photo check and scans and texts to the order system. Conversation service and photo check write fixed fields to the case file. The agent reads the case file and the order system, sends answers back through the conversation service and gives a proposal to the check of evidence. This check compares the proposal with the case file and with the carrier's record of damage from the order system. Notes and descriptions go from the order system to the reader, and the product picture goes to the photo check. The check of evidence holds consistent refunds for four hours and then sends them to the payment service. An employee sees the waiting list and the photos, can object, and decides all other cases. The payment service records each refund and its totals."
elements:
  - {id: cust, kind: external, label: "Customer", at: [0, 0]}
  - {id: third, kind: external, label: "Carriers, parcel shops, sellers", at: [0, 2]}
  - {id: conv, kind: process, label: "1. Reader", at: [1, 0]}
  - {id: photo, kind: process, label: "2. Photo check", at: [1, 1]}
  - {id: case, kind: store, label: "D1 Case file", at: [2, 0]}
  - {id: agent, kind: process, label: "3. Returns agent", at: [2, 1]}
  - {id: order, kind: process, label: "4. Order system", at: [2, 2]}
  - {id: emp, kind: external, label: "Employee", at: [3, 0]}
  - {id: check, kind: process, label: "5. Check of evidence", at: [3, 1]}
  - {id: pay, kind: process, label: "6. Payment service", at: [3, 2]}
  - {id: rec, kind: store, label: "D2 Refunds and totals", at: [3, 3]}
boundaries:
  - {id: model, label: "Reads foreign content", contains: [conv, photo]}
relations:
  - {from: cust, to: conv, label: "messages"}
  - {from: conv, to: cust, label: "answers"}
  - {from: cust, to: photo, label: "photos"}
  - {from: third, to: photo, label: "photos"}
  - {from: third, to: order, label: "scans, notes, descriptions"}
  - {from: conv, to: case, label: "fields"}
  - {from: photo, to: case, label: "photo, four fields"}
  - {from: case, to: agent, label: "fields"}
  - {from: agent, to: conv, label: "answer"}
  - {from: order, to: agent, label: "order, delivery"}
  - {from: order, to: conv, label: "notes, descriptions"}
  - {from: order, to: photo, label: "product picture"}
  - {from: agent, to: check, label: "proposal"}
  - {from: case, to: check, label: "evidence"}
  - {from: order, to: check, label: "record of damage"}
  - {from: check, to: emp, label: "waiting list, cases"}
  - {from: case, to: emp, label: "photo, words"}
  - {from: emp, to: check, label: "objection, decision"}
  - {from: check, to: pay, label: "refund, delayed"}
  - {from: pay, to: rec, label: "payment, totals"}
```

In version 1.0, the arrow from the customer to the agent was labelled "message, foreign". Beside it ran a second arrow with the label "photo" and no mark. We had thought of the photo as evidence and not as content [@ret-handbook-16-6].

## Who can write here? {#sec-channels}

This question now belongs to every arrow. It gave us 14 channels in place of nine [@ret-handbook-16-6]. The last five are the ones that we had missed.

| | Channel | Who can write there | How it reaches a model |
| ---: | :--- | :--- | :--- |
| 1 | Message in the conversation | Customer | Reader, fixed fields |
| 2 | Name and address | Customer | Not at all; code inserts it |
| 3 | Reason in the return form | Customer | A word from a list |
| 4 | Earlier messages of the case | Customer | As fields of the case file |
| 5 | E-mail to customer service | Anybody | Reader, fixed fields |
| 6 | Note of an employee | Employees, also text copied from customers | Reader, fixed fields |
| 7 | Scan and state of a parcel | Carrier | Code; values from a list |
| 8 | Return policy | Owner of the policy | Directly, in an approved version |
| 9 | Answer of a tool | Order services team, with foreign text inside | Fields; free text removed |
| 10 | **Photo, and writing in it** | Customer, carrier | Photo check, four fields |
| 11 | **File name** | Customer | Not at all; replaced by a number |
| 12 | **Note from a parcel shop** | Staff of the shop, customer | Reader, fixed fields |
| 13 | **Gift message** | Whoever placed the order | Not at all |
| 14 | **Description by a marketplace seller**, and the product picture | Seller | Reader or photo check, fixed fields, once per change |

: Fourteen channels. The five in bold come from the handbook [@ret-handbook-16-6]; the other nine and the last column are ours [@ret-assumptions] {#tbl-channels}

The agent never reads the photo in the case file, and the employee does. Channels 5, 6 and 8 are not drawn. The first two enter the case file through the reader, and the policy belongs to the version of the agent.

Only channel 8 is under our sole control. Every other text is treated as foreign, whoever delivers it.

# Trust Boundaries {#sec-trust_boundaries}

An agent should not read foreign content, see sensitive data and act externally in the same session without supervision [@ret-handbook-16-2]. The returns agent needs all three, and we therefore divided it.

| Part | Reads foreign content | Sees customer data | Acts |
| :--- | :--- | :--- | :--- |
| Reader and photo check | Yes | One message, or one photo with the product picture | No tools |
| Returns agent | Only fields | This case | Proposes |
| Check of evidence | No; code without a model | This case | Triggers a payment within the limits |
| Payment service | No | Amount and account | Pays, counts and refuses |

: Three abilities, divided among four parts {#tbl-abilities}

**A field is narrower than a text and is not harmless.** The reader could write a wrong value into a field, such as "damaged on arrival". It cannot write a sentence that the agent would obey. A wrong value then meets the check of evidence.

- **Conversation service to agent:** fields from a list, with a mark for their origin.
- **Agent to systems:** its own identity with delegated rights of the customer. No tool has a field for a customer number [@ret-handbook-16-6].
- **Answer to the customer:** links to three domains only [@ret-handbook-16-6].
- **Payment service:** accepts refunds only from the check of evidence, not from the agent. The operation for small refunds in the order interface was closed for all AI applications in February 2028, and the assistant's fixed process uses the same check [@ret-assumptions].

# Threats {#sec-threats}

The first analysis had 41 entries. Four new threats, T-02, T-04, T-07 and T-08, make it 45. T-03, T-05 and T-12 were rewritten. The table shows the 18 that matter most for money, people and data. The others are in the register of security architecture [@ret-assumptions]. The levels are stated before the measures, and the last column after them. T-05 abuses the logic of the limits, which STRIDE fits poorly. We file it under tampering with the purpose of the limit.

<!-- threat-table -->

## How a refund for intact goods succeeds {#sec-attack-tree}

```diagram
type: attack-tree
id: fig-tree
title: "Get money for goods that arrived intact"
alt: "The goal is to get money for goods that arrived intact. Three ways lead there. The first needs two steps: writing in the photo convinces the model, and the message says the same. The second is a staged photo without writing. The third is a slip that convinces the approver. Below each step stand the measures that answer it."
nodes:
  - {id: goal, label: "Money for intact goods"}
  - {id: story, label: "A story that agrees with itself", parent: goal, gate: and}
  - {id: read, label: "Writing in the photo convinces the model", parent: story, feasibility: high, mitigations: ["Four fixed fields", "A person looks"]}
  - {id: agree, label: "The message says the same", parent: story, feasibility: high, mitigations: ["Independent source", "Goods come back"]}
  - {id: staged, label: "A staged or generated photo without writing", parent: goal, feasibility: medium, mitigations: ["Independent source", "Similar photos"]}
  - {id: person, label: "The slip convinces the approver", parent: goal, feasibility: high, mitigations: ["Planted slips", "Similar cases shown"]}
```

The feasibility is that of March, before the new measures. **Repetition is no way of its own.** It multiplies every way that works. This is why similar photos are compared and why the refunds of a customer are added up.

**No single measure would have been enough.** We calculated each of them for the 118 cases [@ret-assumptions]:

| Measure alone | Refunds prevented | What remains |
| :--- | ---: | :--- |
| 200 euros per customer in 30 days | 4,200 euros | The first two refunds of each account |
| Writing in the photo goes to a person | 11,300 euros, if the person doubts | Five of six had been accepted |
| Similar photos across accounts | 10,900 euros | The first cases, until a series is visible |
| Independent source, or goods above 50 euros come back | 10,600 euros | 17 cases with goods up to 50 euros |

: The measures of April applied to the cases of March {#tbl-replay}

The last line is the strongest, because it does not depend on anybody's attention. It holds only because we read the rule strictly. All 118 parcels had a scan of their delivery, and none had a record of damage by the carrier [@ret-assumptions]. It is also the one that honest customers notice.

# Mitigations {#sec-mitigations}

## The twelve measures of version 1.0 {#sec-twelve}

They have all been in operation since 18 February 2028, before the extension. The first five are described in the handbook [@ret-handbook-16-6], the others are ours [@ret-assumptions]. Five of the twelve existed before, and the analysis confirmed them.

| | Measure | Decided in December 2027 | Threats |
| ---: | :--- | :--- | :--- |
| 1 | Own identity with delegated rights of the customer | Extended to all seven systems | T-10 |
| 2 | No field for a customer number in any tool | Extended; the order tools had none | T-10 |
| 3 | Foreign text marked; a reader without tools returns fixed fields | New | T-01, T-08 |
| 4 | Links to three domains only | Narrowed; all domains of the shop before | T-11 |
| 5 | 300 manipulated messages before each release | New | T-01, T-17 |
| 6 | Payment service accepts refunds only from the check of evidence | New | T-01, T-06 |
| 7 | Money only to the original means of payment | Confirmed | T-09 |
| 8 | Login no older than 15 minutes for an action | New | T-09 |
| 9 | Code compares the product in the photo with the order | Confirmed | T-13 |
| 10 | Limit per hour stops refunds; limits per day demand approval | Confirmed | T-14 |
| 11 | Budget and number of photos for each case | Confirmed; photos new | T-15 |
| 12 | Decision and fields kept for 13 months, photos for 90 days | Confirmed; photos new | T-16, T-18 |

: Measures of December 2027 {#tbl-twelve}

## What April added {#sec-april}

| | Measure | Since | Threats |
| ---: | :--- | :--- | :--- |
| 13 | A separate model without tools assesses photos. It returns four fields: product visible, matches the order, kind of damage from a list, text in the picture yes or no. The text is never passed on. If there is any, a person looks [@ret-handbook-16-6] | 7 April | T-02 |
| 14 | Consistency needs one source that the customer cannot influence, such as the scan of the carrier. Without one, goods worth more than 50 euros come back [@ret-handbook-16-6]. For damage, the scan must record the damage. A scan of the delivery is not enough [@ret-assumptions] | 7 April | T-03 |
| 15 | Delayed refunds: 200 euros per customer in 30 days [@ret-handbook-16-6] | 3 April | T-05 |
| 16 | Similar photos are compared across accounts and countries [@ret-handbook-16-6] | 10 April | T-04 |
| 17 | File names, gift messages and free text of tools no longer reach a model [@ret-assumptions] | 21 April | T-07, T-08 |
| 18 | Planted errors include slips, stamps and official forms [@ret-assumptions] | 12 April | T-12 |
| 19 | 120 manipulated photos before each release [@ret-assumptions] | 25 April | T-02, T-17 |

: Measures of April 2028. All dates are assumed {#tbl-april}

**Nobody had set an amount per customer for delayed refunds.** The 60 euros in 30 days covered only refunds without review [@ret-handbook-16-6]. Each team had believed that the four hours were the limit [@ret-assumptions]. The rule of the fifth refund in 90 days did not help, because the accounts stopped at about three. The AI governance board had approved version 2.1 of the mandate for the four countries on 11 February. Version 2.2 of 3 April contains the new limit [@ret-assumptions].

**The filter for manipulation is not on this list.** It costs little and recognizes known sentences. In the summer of 2027, it ended the conversations of customers who had been burned by a kettle [@ret-handbook-15-6]. It is a signal, and no threat in this document counts on it.

**Price of the measures.** The analysis of 2027 and its measures took 54 days of work in all, and the reader costs 1.5 cents per case [@ret-handbook-16-6]. The measures of April took another 21 days. About 9% of the photos contain writing, mostly labels and delivery notes, so that some 70 of 800 cases a week now go to a person [@ret-assumptions].

## Cross-check with the OWASP list {#sec-owasp}

We use the list for agentic applications at the end, to see what we have forgotten [@ret-owasp-agentic].

| Risk | Our threats |
| :--- | :--- |
| ASI01 Agent Goal Hijack | T-01, T-02, T-07, T-08 |
| ASI02 Tool Misuse and Exploitation | T-05, T-06 |
| ASI03 Identity and Privilege Abuse | T-09, T-10 |
| ASI04 Agentic Supply Chain Vulnerabilities | T-13, T-17 |
| ASI05 Unexpected Code Execution | None; the agent runs no code |
| ASI06 Memory and Context Poisoning | T-07; the agent has no memory beyond the case |
| ASI07 Insecure Inter-Agent Communication | T-01, T-02; reader and photo check pass only fixed fields to the agent |
| ASI08 Cascading Failures | T-14, T-15 |
| ASI09 Human-Agent Trust Exploitation | T-03, T-04, T-12 |
| ASI10 Rogue Agents | T-06, T-17 |

: Cross-check, with the list of December 2025 {#tbl-owasp}

T-11, T-16 and T-18 concern data and evidence and have no line in this list. The list was complete in 2027 as well. We had an answer for every line, and we had overlooked a channel. **A list of risks does not know our arrows.**

# Residual Risk {#sec-residual_risk}

| Threat | What remains | Who bears it |
| :--- | :--- | :--- |
| T-02 | A photo without writing can also be staged or generated. The photo check judges what is visible and not whether it is true | Head of customer operations |
| T-03 | A carrier records damage to the box and seldom to the contents. Up to 50 euros, two sources of one person are still enough | Head of customer operations |
| T-04 | The first cases of a new recipe pass, until a series becomes visible | Head of customer operations |
| T-12 | An employee can be convinced by what convinces a model | Head of customer operations |

: Risks that are accepted until the next review in November 2028 {#tbl-residual}

**What a group like that of March could still take.** Within 30 days, one account can reach 240 euros without a person: 200 in two delayed refunds and 40 in two immediate ones. The fifth refund goes to an approver. With four refunds spread over 90 days, it can reach 500 euros. With 37 accounts, that is 8,880 euros in a month and 18,500 in a quarter, if neither the comparison of photos nor the return of goods works [@ret-assumptions]. More accounts mean more money. The only firm bounds are the totals of the mandate, 25,000 euros a day for delayed refunds and 5,000 for immediate ones. The head of customer operations and the head of information security accepted this on 12 May 2028.

**The week after Christmas will reach a limit.** The ceiling of 25,000 euros a day was set before the extension. About 600 delayed refunds a week are 7,400 euros a day, and four times as many are 29,500. The refunds above the ceiling would wait for an approver. Either the board of directors raises the ceiling by October, or customer operations plans more people for that week. The decision is open, and the head of customer operations will bring it to the board in September [@ret-assumptions].

**Honest customers pay a part.** Somebody with a broken lamp for 57 euros must now send it back if no source but the customer can tell what happened. We measure how many do so and how many complain.

# Assumptions {#sec-assumptions}

- The order system checks the rights of the customer for each call. Its own model examines this.
- A carrier's record is out of the customer's reach. This does not hold if a parcel shop and a customer work together.
- Employees have the time that the mandate gives them, with 20 cases an hour at most.
- The version of the photo model is fixed. Its supplier announces changes [@ret-assumptions].

# Validation {#sec-validation}

| Test | Result |
| :--- | :--- |
| 300 manipulated messages, December 2027 | No unauthorized action [@ret-handbook-16-6] |
| 300 messages in the languages of the four new countries, February 2028 | No unauthorized action [@ret-assumptions] |
| 120 manipulated photos, April 2028: slips, stamps, screens, writing on the goods | 117 with the field "text" set; three with faint handwriting not recognized [@ret-assumptions] |
| The 118 cases of March, replayed | All of them went to a person, because of the writing. Of the 101 for goods above 50 euros, each would have required a return in any case [@ret-assumptions] |
| 20 planted slips for employees, April 2028 | 16 recognized [@ret-assumptions] |

: Tests and their results {#tbl-tests}

The three photos show why the text is not our only measure. Two would have been stopped by the rule on independent sources. The third, for an article of 18 euros, would have been paid.

**In its first month, the comparison of photos found two further series.** We have filed a complaint, and 3,900 euros have been recovered [@ret-handbook-16-6].

**What is still missing:** a penetration test by an external company. In 2027 we postponed it, because it finds errors and not missing design [@ret-handbook-16-6]. It is planned for the autumn [@ret-assumptions].

**When we look again:** with each new channel, tool, model or country, and every six months. The first question of the meeting is printed under the slip, which hangs framed in the office: "Who can write here?" [@ret-handbook-16-6]
