# ORDER-ACTIONS-v1: What an Assistant May Do with an Order

*Interface between the AI applications and the order system, after the peak of December 2026*

2027-01-08
<a id="sec-overview"></a>

# Overview and Parties

This interface lets an AI application read a customer's orders and act on them. The application can change a delivery slot, create a return with a label and refund a small amount. It went live on 2 November 2026. In two months, the order assistant created 38,000 returns with it. The time until a label is sent fell from eleven hours to two minutes [1].

**Version 1.1 exists because of 28 December.** The order system became slow, and a rule that everybody had agreed on was broken 1,140 times. The rule stood in the description of a tool [1]. It now stands in the order system.

- **Provider:** the order services team. It runs the order system and the order server in front of it.
- **Consumers:** the order assistant, and the returns agent. The agent has read since December, for its proposals, and may write from February. Another application needs an entry in the tool register first.
- **Contract:** the OpenAPI 3.1 file `contracts/order-actions.yaml` decides wherever this text and the file differ [2].
- **Not part of it:** the availability of goods. The stock server offers it as its only tool, with a contract of its own.

This document follows ISO/IEC/IEEE 29148, [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0), [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-layers"></a>

## From the model to the order system

Four parties take part in a call. **The application** holds the conversation and the case. **The gateway** checks whether the application may use the tool and writes the record. **The order server** offers six of the seven operations as tools, under the Model Context Protocol in its version of 28 July 2026 [3]. In that version, every request stands on its own [4]. **The order system** holds the data and the rules. For a refund, it asks the payment service.

A tool and its operation have the same fields. The seventh operation, `getIntentions`, is for code only. What the model reads about a tool is in [What the model reads](#sec-model-reads).

We rejected tools generated from the existing interfaces. There were 41, and some could delete [1].

<a id="sec-interaction"></a>

# Interaction Diagram

[Figure 1](#fig-unknown) shows the case that version 1.0 handled wrongly. The order system needs ten seconds, and the order server stops waiting after seven. The return exists, and nobody on the left knows.

<a id="fig-unknown"></a>

![The application asks the gateway to create a return with an identifier. The gateway passes the call to the order system. After seven seconds the gateway receives no result and answers that it is unknown. The order system creates the return after ten seconds and sends one label to the customer. The application asks for the status of the intention and receives done, with the return and its label.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: A slow return is created once

The order server stands between the gateway and the order system. It is left out of the figure to keep it readable. It holds the limit of seven seconds and turns answers into sentences ([What the model reads](#sec-model-reads)).

In December, the gateway waited for eight seconds and answered "Request failed: timeout" in this place. The assistant apologized and tried again, with three attempts in all. Then an employee created the return by hand [1].

<a id="sec-operations"></a>

# Operations or Messages

The table is generated from the contract.

<a id="tbl-operations"></a>**Table 1.** Interface operations

| Method | Path | Summary | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| GET | /orders | Find the customer's orders | 200 | 401, 429, 503 |
| GET | /orders/{order_id}/delivery | State of the delivery with the time of the value | 200 | 401, 404, 429, 503 |
| PUT | /orders/{order_id}/delivery/slot | Change the slot before the vehicle is loaded | 200, 202 | 401, 403, 404, 409, 422, 429, 503 |
| GET | /order-lines/{order_line_id}/returns | Returns and refunds of an order line | 200 | 401, 404, 429, 503 |
| POST | /order-lines/{order_line_id}/returns | Create a return and send its label | 200, 201, 202 | 401, 403, 404, 409, 422, 429, 503 |
| GET | /intentions | What became of writing calls; for code, not offered as a tool | 200 | 401, 429, 503 |
| POST | /order-lines/{order_line_id}/refunds | Refund up to 20 euros without a return | 200, 201, 202 | 401, 403, 404, 409, 422, 429, 503 |

<a id="sec-op-read"></a>

## Reading

Four operations read. All of them return only what belongs to the customer in the token. An order number of another customer gives `404`, the same answer as a number that does not exist.

`getDelivery` returns the time of its value. An assistant may say "in the vehicle at 14:05". It may not say "in the vehicle".

`getReturnStatus` lists the returns and refunds of an order line. The gateway keeps this answer for 30 seconds, because some customers ask several times a minute [5].

`getIntentions` says what became of a writing call: `done`, `processing`, `refused` or `not-received`. It works for all three writing operations and is never cached. One query can name up to 50 calls. It is no tool. Only code asks, with the identity of the application, and it sees only the calls of this application.

<a id="sec-op-slot"></a>

## Changing a slot

`changeDeliverySlot` works until the vehicle is loaded. The request states the assumption on which it rests, `expected_state: open`. If the vehicle has been loaded in the meantime, the system refuses [5].

<a id="sec-op-return"></a>

## Creating a return

`createReturn` creates a return and sends its label to the customer. **An order line has at most one open return**, whoever asks. The order system enforces this with a unique entry in its database, so that two calls in the same millisecond cannot both succeed [6].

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

**The rule has a price.** A customer who has announced one of three glasses and wants to add a second meets the same refusal, with a new identifier as well. An employee then changes the quantity. In the autumn, employees changed the quantity of a return about 30 times a week [6].

<a id="sec-op-refund"></a>

## Refunding a small amount

`refundSmallAmount` returns money without a return, for example for one broken glass out of six. The payment service decides. It enforces 20 euros for each payment and totals for each day and hour [1]. The refunds of an order line can never exceed what was paid for it, including its share of the postage [6].

An amount above the limit receives `403` with the type `limit-exceeded`.

<a id="sec-data_model"></a>

# Data Model

<a id="tbl-fields"></a>**Table 2.** Fields with a rule. The schema has the types

| Field | Rule |
| :--- | :--- |
| Customer | **Never a parameter.** The order system reads the customer from the token [7] |
| `order_line_id` | The object of returns and refunds. An order can have several lines |
| `quantity` | Never more than delivered, minus what has been returned |
| `reason` | A word from a list. Free text from the conversation stays in the case |
| `amount`, `currency` | Integer in minor units; ISO 4217 code |
| `return_id`, `refund_id` | Given by the system. The model repeats them and never invents them |
| `label_sent_at` | The label is sent once for each return. Sending it again is a task for an employee |
| `postage_credit` | Belongs to the return, and each return has at most one |
| `as_of` | Time of the value |

The field `postage_credit` is new. In December, the credit for postage was paid more than once in 212 cases, 1,050 euros in total [1]. The credit had been attached to the label [6].

<a id="sec-idempotency"></a>

# Idempotency

Between a customer and the order system, five parties like to repeat: the network, a library, the gateway, the model, and a customer who asks whether it worked. We cannot stop them. The system must recognize the intention [8].

**The identifier.** The application forms it from the case, the action and the order line [1], and adds the number of the request in this case [6]. The model does not see it.

<a id="tbl-keys"></a>**Table 3.** Identifiers for the three writing operations [6]

| Action | Identifier | Example |
| :--- | :--- | :--- |
| Change slot | Case, action, order, number of the request | `C-4711:slot:O-901:1` |
| Create return | Case, action, order line, number of the request | `C-4711:return:L-2:1` |
| Refund | Case, action, order line, number of the request | `C-4711:refund:L-2:1` |

**When the number rises.** As long as the result of a request is unknown, every further call carries the same number. After a final answer, the next request receives a new one. Without a number, a customer who moves a delivery from 9:00 to 11:00 and back to 9:00 would be refused, because the identifier is known with another content. One case can also contain two justified refunds for the same order line, such as a broken glass and the postage.

**What the number does not protect.** A request that is new and wrong passes. For returns, the rule of one open return catches it. For refunds, there are only the limits of the payment service and the price of the article.

The rules [6]:

- The same identifier with the same content returns the first result with status `200`. A refusal is returned again with its first status. Nothing happens a second time.
- The same identifier while the first call is still running receives `202` with the state `processing`. Code then asks for the state, as after an unknown result.
- The same identifier with another content is refused with `409` and the type `key-conflict`.
- **The intention is written first.** The order system stores the identifier as `processing`, and only then acts. The return and the state `done` are written in one transaction.
- For a refund, the order system passes the same identifier to the payment service, which refuses to pay it twice. If the order system fails in between, it asks the payment service after its restart and completes the state.
- Identifiers are kept until 30 days after the end of the case.
- An employee's screen uses the same operations. The rule of one open return therefore also applies to a case that an employee has opened. This was the fourth label of December.

**Two rules, two purposes.** The identifier recognizes the same intention. The rule for open returns recognizes the same wish in a new case, for example when a customer starts another conversation. Neither replaces the other.

<a id="sec-errors"></a>

# Errors

Errors are problem details as in RFC 9457 [9]. The application reads the type and not the number.

<a id="tbl-errors"></a>**Table 4.** Answers and reactions

| Answer | Meaning | What the application does |
| :--- | :--- | :--- |
| `503`, or none after 9 seconds, for a reading call | No value | Tries again twice, then says that the system does not answer |
| `503 operation-paused` | Stopped at the gateway; nothing was processed | Keeps the request and repeats it after `Retry-After` |
| `503`, or none after 9 seconds, for a writing call | **Result unknown** | Asks for the status of the intention. Never starts a new one |
| `202 processing` | An earlier call with this identifier is still running | Asks for the status of the intention |
| `409 return-exists` | A return is open | Tells the customer its number and when the label was sent |
| `409 slot-closed` | The vehicle is loaded | Offers what is still possible |
| `409 slot-full` | No room in this slot | Offers the next free slots |
| `409 key-conflict` | Error in the application | Stops, and an alarm goes to its team |
| `401`, or `403 not-permitted` | The token has expired, or the right was withdrawn | Renews the token once, then gives the case to an employee |
| `403 limit-exceeded` | The payment service refused | Passes the message to the model |
| `404` | Not known for this customer | Asks for the order again |
| `422` | Not possible, such as more units than delivered | Passes the reason to the model |
| `429` | Too many calls; nothing was processed | Names the last known state with its time; repeats a writing call after `Retry-After` with the same identifier |

<a id="sec-model-reads"></a>

## What the model reads

The model never sees a status number. The order server translates each answer into a sentence. A good sentence names the cause and the next sensible step.

<a id="tbl-sentences"></a>**Table 5.** Sentences for the model

| Situation | Sentence in version 1.0 | Sentence in version 1.1 |
| :--- | :--- | :--- |
| No answer in time | "Request failed: timeout." | "Result unknown. The status is being checked. Do not promise a result." |
| Return exists | No such answer | "A return already exists: R-88120, label sent on 4 January at 11:12." |
| Refund too high | "Amount exceeds the limit of 20.00 euros per refund." | Unchanged |

<a id="sec-timeouts"></a>

# Timeouts and Retries

A timeout says that we stopped waiting. It does not say what happened [8].

<a id="tbl-chain"></a>**Table 6.** Limits along the chain. Each caller waits longer than the one it calls [6]

| Place | Waits | Then |
| :--- | :--- | :--- |
| Order server for the order system | 7 seconds | Reports "unknown" to the gateway |
| Gateway for the order server | 8 seconds | Reports "unknown" to the application |
| Application for the gateway | 9 seconds | Treats the call as unknown |

**After an unknown result**, code asks and not the model. Every 30 seconds, the application sends one query for all its open intentions, up to 50 at a time [6]. Its cost does not grow when the system is slow.

- `done`: the customer receives the result.
- `processing`: code asks again. After five minutes, the case goes to an employee.
- `refused`: the customer receives the reason.
- `not-received`: code repeats the call with the same identifier, once. Should the first call arrive after all, it finds its identifier used and has no effect.

**The customer hears the truth**: "I have passed on your return, and the confirmation is still outstanding. You will receive one label by e-mail." The conversation may end there. The confirmation follows by e-mail.

If an operation has at least five unknown results within five minutes, and they are at least a fifth of its calls, the gateway stops this operation for five minutes and answers `operation-paused` [6]. This is no unknown result, because nothing was passed on. After the pause, a single call tests whether the system has recovered. The assistant then takes the request, and code creates the return later with the same identifier. In December, nothing of this kind existed, and the repetitions made the slow system slower.

<a id="sec-security"></a>

# Security

- **Two identities.** For authentication, the application exchanges the customer's login for a token that names both, the application and the customer. The exchange follows RFC 8693 [10]. The right to act is the intersection of both [7]. It is valid for five minutes and for this interface only [6].
- **A permission that outlives the conversation.** For each writing call, the application receives a permission for exactly this intention, with its identifier, order line and action. It is valid for 24 hours. Code can use it to repeat the call, and for nothing else [6].
- **Rights for each action.** `refunds.small` is a right of its own. The gateway can withdraw it from one application without stopping the others.
- **No secret passes through the model.** Token, identifier and customer number are added by code.
- **Text from customers** never travels through this interface. The reason is a word from a list.
- **Records.** Gateway and order system record the application, the operation, the identifier and the answer for 13 months [6].

<a id="sec-nfr_sla"></a>

# Non-Functional Requirements and SLA

<a id="tbl-sla"></a>**Table 7.** Service levels [6]

| Requirement | Value | Measured |
| :--- | :--- | :--- |
| Availability | 99.9% a month | At the gateway |
| Time for `createReturn` | 1 second as a rule, 2 seconds for 95% | At the gateway |
| Rate limit | 800 calls an hour for all AI applications together [5] | `429` at the gateway |
| Double returns | None | Query in the order system, daily |
| Unknown results resolved | 99% within two minutes | Application |

**The rate limit has a calculation.** At the peak, we expect 400 conversations an hour with 1.4 calls each, or 560 calls. Employees need 6,000 requests an hour, and the order system can handle 7,000. The gateway therefore stops at 800 [5]. That is 200 less than the free capacity. Queries for the state of an intention do not count towards the 800. Each application has 150 such calls an hour of its own. One query every 30 seconds needs 120 [6]. The limit was reached twice in December, and customers were told a state that was a few minutes old [5].

**The number of calls was not the cause of the slowness.** A report for the end of the year had blocked a table, and the repetitions made it worse [6]. It now runs at night on a copy.

<a id="sec-versioning"></a>

# Versioning and Deprecation

A new optional field or a new type of error is a minor version. Applications ignore unknown fields and treat an unknown type of error as "unknown". The removal or the new meaning of a field is a major version, which runs beside the old one for six months [6].

**A sentence for the model is part of the interface.** A changed description or message can change what the model does. It therefore receives a minor version and is tested with the cases of every application before release.

Version 1.1 demands an identifier that version 1.0 did not know. By our own rule, this would be a major version. The order assistant is the only consumer that writes so far. It was changed on the same day, and we did not want to keep an unsafe version alive. We record it as an exception.

<a id="sec-conformance"></a>

# Conformance

Until December, we tested failure and not slowness. The test endpoint now has an adjustable delay. These tests run before each release of the interface or an application [6]:

<a id="tbl-tests"></a>**Table 8.** Tests before a release

| Test | Passed if |
| :--- | :--- |
| Create a return with a delay of 1, 7, 9 and 12 seconds | One return, one label, one honest sentence each time |
| Answer lost after the return was created | Status `done`; no second return |
| Call lost before it arrived | Status `not-received`; the repetition creates one return |
| Same identifier 20 times at once | One return |
| Slot moved from 9:00 to 11:00 and back to 9:00 | Two requests, and the slot is 9:00 |
| Order system stopped between payment and answer | One payment; state `done` after the restart |
| Two cases for one order line at once | One return; the other case receives its number |
| Employee and assistant at once | One return |
| Postage credit after a repetition | Paid once |
| Order number of another customer | `404`, and an entry in the security log |
| Refund of 20.00 and of 20.01 euros | The first is accepted, the second refused |
| Slot changed after loading | Refused with `slot-closed` |

On 30 December, a delay of nine seconds still produced three returns in the test environment. On 3 January, all tests passed, and the repair went live on the same day [6].

**What we cleaned up.** For the 1,140 order lines, the first return remained valid, and the others were cancelled. The return centre had expected 2,900 parcels that would never arrive [1]. Customers received one message with one number. Nobody had to pay back a credit [6].

<a id="sec-change_log"></a>

# Change Log

<a id="tbl-versions"></a>**Table 9.** Versions

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0.0 | 2026-10-23 | Six operations; limits on money in the payment service; one open return per order line, written in the description of the tool |
| 1.1.0 | 2027-01-08 | Identifier for each intention and an operation that asks for its state; one open return enforced by the order system; "unknown" in place of "failed"; credit attached to the return; tests with delay |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 8.6: Worked Example — Connecting Order and Stock Systems*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch08-integration-and-tool-architecture.qmd
2. OpenAPI Initiative (2021). *OpenAPI Specification 3.1.0*. https://spec.openapis.org/oas/v3.1.0
3. Model Context Protocol (2026). *Model Context Protocol Specification, version 2026-07-28*. https://blog.modelcontextprotocol.io/posts/2026-07-28/
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 8.2: The Model Context Protocol*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch08-integration-and-tool-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 8.4: Reaching Systems of Record*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch08-integration-and-tool-architecture.qmd
6. DocForge AI systems architecture examples (2026). *A limit is not a format: illustrative assumptions (cases/returns-agent/assumptions.yaml)*.
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 8.3: Gateways and Tool Registries*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch08-integration-and-tool-architecture.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 8.5: Events, Asynchrony and Idempotency*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch08-integration-and-tool-architecture.qmd
9. IETF (2023). *RFC 9457: Problem Details for HTTP APIs*. https://www.rfc-editor.org/rfc/rfc9457
10. IETF (2020). *RFC 8693: OAuth 2.0 Token Exchange*. https://www.rfc-editor.org/rfc/rfc8693
