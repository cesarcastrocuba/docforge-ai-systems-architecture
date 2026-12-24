---
title: "ORDER-ACTIONS-v1: What an Assistant May Do with an Order"
subtitle: "Interface between the AI applications and the order system, after the peak of December 2026"
doc_type: "interface-spec"
interface_id: "ORDER-ACTIONS-v1"
version: "1.1.0"
provider: "Order services team"
consumers:
  - "Order assistant"
  - "Returns agent, from February 2027"
style: "rest"
contract: "contracts/order-actions.yaml"
sla:
  availability: "99.9% (illustrative)"
  latency_p95_ms: 2000
  throughput: "10 calls per second for each application"
language: "en"
date: "2027-01-08"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Order services team"
  reviewers:
    - "Order assistant team"
    - "Payments team"
    - "Security architecture"
    - "Head of the return centre"
  approvers:
    - "Head of customer operations"
  history:
    - version: "1.0.0"
      date: "2026-10-23"
      author: "Order services team"
      changes: "First version with six operations"
    - version: "1.1.0"
      date: "2027-01-08"
      author: "Order services team"
      changes: "After the double returns of 28 December: identifier for each intention, a second open return refused by the order system, unknown results, status of an intention, tests with slowness"
---

# Overview and Parties {#sec-overview}

This interface lets an AI application read a customer's orders and act on them. The application can change a delivery slot, create a return with a label and refund a small amount. It went live on 2 November 2026. In two months, the order assistant created 38,000 returns with it. The time until a label is sent fell from eleven hours to two minutes [@ret-handbook-8-6].

**Version 1.1 exists because of 28 December.** The order system became slow, and a rule that everybody had agreed on was broken 1,140 times. The rule stood in the description of a tool [@ret-handbook-8-6]. It now stands in the order system.

- **Provider:** the order services team. It runs the order system and the order server in front of it.
- **Consumers:** the order assistant, and from February the returns agent. Another application needs an entry in the tool register first.
- **Contract:** the OpenAPI file `contracts/order-actions.yaml` decides wherever this text and the file differ.
- **Not part of it:** the availability of goods. The stock server offers it as its only tool, with a contract of its own.

<!-- standards -->

## From the model to the order system {#sec-layers}

Four parties take part in a call. **The application** holds the conversation and the case. **The gateway** checks whether the application may use the tool and writes the record. **The order server** offers one tool for each operation, under the Model Context Protocol in its version of 28 July 2026. In that version, every request stands on its own [@ret-handbook-8-2]. **The order system** holds the data and the rules. For a refund, it asks the payment service.

The tool and the operation have the same fields. What the model reads about a tool is in @sec-model-reads.

We rejected tools generated from the existing interfaces. There were 41, and some could delete [@ret-handbook-8-6].

# Interaction Diagram {#sec-interaction}

@fig-unknown shows the case that version 1.0 handled wrongly. The order system needs ten seconds, and the gateway stops waiting after eight. The return exists, and nobody on the left knows.

```diagram
type: sequence
id: fig-unknown
title: "A slow return is created once"
alt: "The application asks the gateway to create a return with an identifier. The gateway passes the call to the order system. After eight seconds the gateway answers that the result is unknown. The order system creates the return after ten seconds and sends one label to the customer. The application asks for the status of the intention and receives done, with the return and its label."
participants:
  - {id: app, kind: container, label: "Application"}
  - {id: gw, kind: container, label: "Gateway"}
  - {id: sys, kind: system, label: "Order system"}
  - {id: cust, kind: person, label: "Customer"}
messages:
  - {from: app, to: gw, label: "Create return, key C-4711:return:L-2"}
  - {from: gw, to: sys, label: "Create return, same key"}
  - {from: gw, to: app, label: "After 8 s: result unknown", kind: reply}
  - {from: sys, to: cust, label: "After 10 s: one label by e-mail"}
  - {from: app, to: gw, label: "Status of this intention?"}
  - {from: gw, to: sys, label: "Status of this intention?"}
  - {from: sys, to: gw, label: "Done: return R-88120", kind: reply}
  - {from: gw, to: app, label: "Done: return R-88120", kind: reply}
```

The order server stands between the gateway and the order system. It is left out of the figure, because it passes everything on unchanged.

In December, the gateway answered "Request failed: timeout" in this place. The assistant apologized and tried again, up to three times. Then an employee created the return by hand [@ret-handbook-8-6].

# Operations or Messages {#sec-operations}

The table is generated from the contract.

<!-- interface-operations -->

## Reading {#sec-op-read}

Three operations read. All of them return only what belongs to the customer in the token. An order number of another customer gives `404`, the same answer as a number that does not exist.

`getDelivery` returns the time of its value. An assistant may say "in the vehicle at 14:05". It may not say "in the vehicle".

`getReturnStatus` lists the returns and refunds of an order line. With the parameter `intent`, it also says what became of a call: `done`, `processing` or `not-received`.

## Changing a slot {#sec-op-slot}

`changeDeliverySlot` works until the vehicle is loaded. The request states the assumption on which it rests, `expected_state: open`. If the vehicle has been loaded in the meantime, the system refuses [@ret-handbook-8-4].

## Creating a return {#sec-op-return}

`createReturn` creates a return and sends its label to the customer. **An order line has at most one open return**, whoever asks. The order system enforces this with a unique entry in its database, so that two calls in the same millisecond cannot both succeed [@ret-assumptions].

A second request with a different identifier receives `409` and the existing return:

```json
{
  "type": "return-exists",
  "title": "This order line already has an open return",
  "status": 409,
  "existing_return": { "return_id": "R-88120", "state": "open", "quantity": 1,
    "label_sent_at": "2027-01-04T10:12:31Z" }
}
```

For the application, this is a good result. The customer wanted a return, and there is one.

**The rule has a price.** A customer who has announced one of three glasses and wants to add a second meets the same refusal. An employee then changes the quantity. We counted about 30 such cases a week [@ret-assumptions].

## Refunding a small amount {#sec-op-refund}

`refundSmallAmount` returns money without a return, for example for one broken glass out of six. The payment service decides. It enforces 20 euros for each payment and totals for each day and hour [@ret-handbook-8-6]. The refunds of an order line can never exceed what was paid for it [@ret-assumptions].

An amount above the limit receives `403` with the type `limit-exceeded`.

# Data Model {#sec-data_model}

| Field | Rule |
| :--- | :--- |
| Customer | **Never a parameter.** The order system reads the customer from the token [@ret-handbook-8-3] |
| `order_line_id` | The object of returns and refunds. An order can have several lines |
| `quantity` | Never more than delivered, minus what has been returned |
| `reason` | A word from a list. Free text from the conversation stays in the case |
| `amount`, `currency` | Integer in minor units; ISO 4217 code |
| `return_id`, `refund_id` | Given by the system. The model repeats them and never invents them |
| `label_sent_at` | The label is sent once for each return. Sending it again is a task for an employee |
| `postage_credit` | Belongs to the return, and each return has at most one |
| `as_of` | Time of the value |

: Fields with a rule. The schema has the types {#tbl-fields}

The last but one field is new. In December, 212 customers received the credit for postage more than once, 1,050 euros in total [@ret-handbook-8-6]. The credit had been attached to the label.

# Idempotency {#sec-idempotency}

Between a customer and the order system, five parties like to repeat: the network, a library, the gateway, the model, and a customer who asks whether it worked. We cannot stop them. The system must recognize the intention [@ret-handbook-8-5].

**The identifier.** The application forms it from the case, the action and the order line [@ret-handbook-8-6]. The model does not see it.

| Action | Identifier | Example |
| :--- | :--- | :--- |
| Change slot | Case, action, order, new slot | `C-4711:slot:O-901:2027-01-12T09` |
| Create return | Case, action, order line | `C-4711:return:L-2` |
| Refund | Case, action, order line, number of the refund in the case | `C-4711:refund:L-2:1` |

: Identifiers for the three writing operations [@ret-assumptions] {#tbl-keys}

**Why a refund has a number.** One case can contain two justified refunds for the same order line, such as a broken glass and the postage. The application counts them.

The rules [@ret-assumptions]:

- The same identifier with the same content returns the first result with status `200`. Nothing happens a second time.
- The same identifier with another content is refused with `409` and the type `key-conflict`.
- The order system stores the identifier in the same transaction as the result, and keeps it until 30 days after the end of the case.
- An employee's screen uses the same operations. The rule of one open return therefore also applies to a case that an employee has opened. This was the fourth label of December.

**Two rules, two purposes.** The identifier recognizes the same intention. The rule for open returns recognizes the same wish in a new case, for example when a customer starts another conversation. Neither replaces the other.

# Errors {#sec-errors}

Errors are problem details as in RFC 9457. The application reads the type and not the number.

| Answer | Meaning | What the application does |
| :--- | :--- | :--- |
| `503`, or none after 8 seconds, for a reading call | No value | Tries again twice, then says that the system does not answer |
| `503`, or none after 8 seconds, for a writing call | **Result unknown** | Asks for the status of the intention. Never starts a new one |
| `409 return-exists` | A return is open | Tells the customer its number and when the label was sent |
| `409 slot-closed` | The vehicle is loaded | Offers what is still possible |
| `409 key-conflict` | Error in the application | Stops, and an alarm goes to its team |
| `403 limit-exceeded` | The payment service refused | Passes the message to the model |
| `404` | Not known for this customer | Asks for the order again |
| `422` | Not possible, such as more units than delivered | Passes the reason to the model |
| `429` | Too many calls; nothing was processed | Waits as long as `Retry-After` says |

: Answers and reactions {#tbl-errors}

## What the model reads {#sec-model-reads}

The model never sees a status number. The order server translates each answer into a sentence. A good sentence names the cause and the next sensible step.

| Situation | Sentence in version 1.0 | Sentence in version 1.1 |
| :--- | :--- | :--- |
| No answer in time | "Request failed: timeout." | "Result unknown. The status is being checked. Do not promise a result." |
| Return exists | No such answer | "A return already exists: R-88120, label sent on 4 January at 11:12." |
| Refund too high | "Amount exceeds the limit of 20.00 euros per refund." | Unchanged |

: Sentences for the model {#tbl-sentences}

# Timeouts and Retries {#sec-timeouts}

A timeout says that we stopped waiting. It does not say what happened [@ret-handbook-8-5].

| Place | Waits | Then |
| :--- | :--- | :--- |
| Order server for the order system | 7 seconds | Reports "unknown" to the gateway |
| Gateway for the order server | 8 seconds | Reports "unknown" to the application |
| Application for the gateway | 9 seconds | Treats the call as unknown |

: Limits along the chain. Each caller waits longer than the one it calls [@ret-assumptions] {#tbl-chain}

**After an unknown result**, code asks for the status after 5, 15 and 45 seconds [@ret-assumptions]. The model does not decide this.

- `done`: the customer receives the result.
- `processing`: code asks again. After five minutes, the case goes to an employee.
- `not-received`: code repeats the call with the same identifier, once. Should the first call arrive after all, it finds its identifier used and has no effect.

**The customer hears the truth**: "I have passed on your return, and the confirmation is still outstanding. You will receive one label by e-mail." The conversation may end there. The confirmation follows by e-mail.

If one call in five to an operation is unknown within a minute, the gateway stops this operation for five minutes [@ret-assumptions]. The assistant then takes the request, and code creates the return later with the same identifier. In December, nothing of this kind existed, and the repetitions made the slow system slower.

# Security {#sec-security}

- **Two identities.** Authentication uses a token from our identity service, which names the application and the customer. The right to act is the intersection of both [@ret-handbook-8-3]. It is valid for five minutes and for this interface only [@ret-assumptions].
- **Rights for each action.** `refunds.small` is a right of its own. The gateway can withdraw it from one application without stopping the others.
- **No secret passes through the model.** Token, identifier and customer number are added by code.
- **Text from customers** never travels through this interface. The reason is a word from a list.
- **Records.** Gateway and order system record the application, the operation, the identifier and the answer for 13 months [@ret-assumptions].

# Non-Functional Requirements and SLA {#sec-nfr_sla}

| Requirement | Value | Measured |
| :--- | :--- | :--- |
| Availability | 99.9% a month | At the gateway |
| Time for `createReturn` | 1 second as a rule, 2 seconds for 95% | At the gateway |
| Rate limit | 10 calls per second for each application | `429` at the order server |
| Double returns | None | Query in the order system, daily |
| Unknown results resolved | 99% within two minutes | Application |

: Service levels [@ret-assumptions] {#tbl-sla}

**The rate limit has a calculation.** On the busiest day, we expect 3,000 conversations in an hour with four calls each. That is 3.3 calls per second, and we allow three times as many. In the week after Christmas, returns are four times as frequent as usual [@ret-handbook-8-6]. With an average of about 620 a day, that is 2,500 a day and far below the rate. **The order system did not suffer from the number of returns.** A report for the end of the year had blocked a table [@ret-assumptions]. It now runs at night on a copy.

# Versioning and Deprecation {#sec-versioning}

A new optional field or a new type of error is a minor version. Applications ignore unknown fields and treat an unknown type of error as "unknown". The removal or the new meaning of a field is a major version, which runs beside the old one for six months [@ret-assumptions].

**A sentence for the model is part of the interface.** A changed description or message can change what the model does. It therefore receives a minor version and is tested with the cases of every application before release.

Version 1.1 demands an identifier that version 1.0 did not know. By our own rule, this would be a major version. The only consumer was changed on the same day, and we did not want to keep an unsafe version alive. We record it as an exception.

# Conformance {#sec-conformance}

Until December, we tested failure and not slowness. The test endpoint now has an adjustable delay. These tests run before each release of the interface or an application [@ret-assumptions]:

| Test | Passed if |
| :--- | :--- |
| Create a return with a delay of 1, 7, 9 and 12 seconds | One return, one label, one honest sentence each time |
| Answer lost after the return was created | Status `done`; no second return |
| Call lost before it arrived | Status `not-received`; the repetition creates one return |
| Same identifier 20 times at once | One return |
| Two cases for one order line at once | One return; the other case receives its number |
| Employee and assistant at once | One return |
| Postage credit after a repetition | Paid once |
| Order number of another customer | `404`, and an entry in the security log |
| Refund of 20.00 and of 20.01 euros | The first is accepted, the second refused |
| Slot changed after loading | Refused with `slot-closed` |

: Tests before a release {#tbl-tests}

On 30 December, a delay of nine seconds still produced three returns in the test environment. On 3 January, all tests passed, and the repair went live on the same day [@ret-assumptions].

**What we cleaned up.** For the 1,140 order lines, the first return remained valid, and the others were cancelled. The return centre had expected 2,900 parcels that would never arrive [@ret-handbook-8-6]. Customers received one message with one number. Nobody had to pay back a credit [@ret-assumptions].

# Change Log {#sec-change_log}

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0.0 | 2026-10-23 | Six operations; limits on money in the payment service; one open return per order line, written in the description of the tool |
| 1.1.0 | 2027-01-08 | Identifier for each intention; one open return enforced by the order system; "unknown" in place of "failed"; status of an intention; credit attached to the return; tests with delay |

: Versions {#tbl-versions}
