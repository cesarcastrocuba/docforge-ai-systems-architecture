# Prepared Answers and an Exact Cache Replace the Semantic Cache

2027-01-15
<a id="sec-context"></a>

# Context and Problem Statement

Until November, the shop assistant needed 4.6 seconds for its first word in 95% of cases, and 23% of customers had left by then. Nine weeks of work brought this to 1.9 seconds and 11% [1]. The last part, in week eight, was a semantic cache. If a new question had a similarity of at least 0.95 to a stored one, the stored answer appeared. It answered 34% of the questions and lowered the monthly cost by a quarter [1].

On 24 December, a customer asked how long the store in Westbridge was open. The answer was right, and it entered the cache. The question about Eastbridge has a similarity of 0.97. By the afternoon, 3,400 customers had received the opening hours of another store, and a family stood in front of a dark window at half past two [1]. We switched the cache off that evening [2].

Between the holidays we read 1,200 hits by hand. Of these, 5.8% were wrong. A search through all hits since November found 61 customers who had received an answer with another person's order date [1] [2].

How can the assistant answer frequent questions without a model, if two questions that look the same may have opposite answers?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

"Without a model" means here: without the main model, which reads sources and writes the answer. A small model that classifies the question runs in every case.

<a id="sec-drivers"></a>

# Decision Drivers

- The first word within two seconds in 95% of cases, for all questions together.
- Not one answer about a different store, person or article. A sample of 1,000 hits each month must contain no wrong one.
- No personal answer in a store that other customers read.
- The budget of the project: at most 10% more than before it began [1]. The faster process saves tokens but runs on reserved fast capacity and starts the search before it knows whether it is needed. Without a cache it costs about 22% more, so the answers without a model must save at least a tenth of its cost [2].
- A change that is ready by the end of February, because the campaign for spring begins in March [2].

<a id="sec-options"></a>

# Considered Options

- Semantic cache with a higher threshold
- Semantic cache for approved topics only
- Prepared answers and an exact cache with a complete key
- No cache

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Prepared answers and an exact cache with a complete key", because it is the only option that answers a relevant share of the questions without a model and in which two different questions cannot share an answer by resemblance.

Two parts work one after the other:

1. **Prepared answers for eleven topics,** such as opening hours, returns and delivery costs. The answer comes from the system of record, with the store as a field [1]. Returns have more fields: receipt, opened, days since the purchase. No answer is stored at all.
2. **An exact cache for the other questions.** Its key contains topic, store, country, language, customer status, version of the sources and date, beside the words of the question. If one field is unknown, nothing is stored. Answers to signed-in customers are never stored [1]. We add the page or article from which the customer asks, because "Is it waterproof?" has another answer on each page. Only the first question of a conversation is stored, since "And on Saturday?" means nothing alone. An answer for which order data were read is never stored, whether the customer is signed in or not [2].

**How a question finds its topic.** A small model already classifies each question while the search runs. It now also fills the fields, for example "opening hours, Eastbridge, today" [2]. If the topic is unclear or one field is missing, the question goes to the main model. A prepared answer repeats its fields in the first sentence: "Our store in Eastbridge is open until 14:00 today." A customer who asked about another store sees it at once.

The options were judged with the 1,200 hits that we had read. Each hit has a similarity and a verdict, so we could calculate what another rule would have let through. The shares for the stricter thresholds are lower limits, because a question that misses the cache adds an answer of its own.

<a id="tbl-options"></a>**Table 1.** Options on the questions of November and December; cost as an index, no cache = 100. First line from the handbook [1], the others assumed [2]

| Option | Answered without a model | Wrong among these | Cost |
| :--- | ---: | ---: | ---: |
| As in December, threshold 0.95 | 34% | 70 of 1,200 (5.8%) | 75 |
| Threshold 0.98 | 21% | 23 of 741 (3.1%) | 85 |
| Threshold 0.99 | 12% | 8 of 424 (1.9%) | 91 |
| Approved topics only, threshold 0.95 | 19% | 17 of 660 (2.6%) | 86 |
| **Prepared answers and exact cache** | **about 27%** | **To be measured** | **80** |
| No cache | 0% | 0 | 100 |

**The table shows why no single threshold helps.** From 0.95 to 0.99, the share of wrong hits falls to a third, and so does the use of the cache. Even in the strictest line, one hit in fifty is wrong. Right and wrong hits overlap in their similarity, and studies of semantic caches report the same [3] [4]. The authors of one of them learn a separate threshold for each stored answer and can keep the share of errors below a chosen limit [4]. We did not test this. A limit above zero would still permit a wrong store, and it says nothing about whose data an answer contains.

**What the table cannot show.** The figure for the chosen option is an estimate: we counted the questions that belong to the eleven topics or repeat word for word with the same key. The 1,200 hits say nothing about wrong answers of a design that did not exist. That is why the confirmation below is a condition for opening it to all customers.

<a id="fig-questions"></a>

![Three pairs side by side. Store: Westbridge and Eastbridge today, answers 16:00 and 14:00, now separated by the field store. Condition: return with and without a receipt, now separated by the field receipt. Person: the parcel from Tuesday, now never stored for signed-in customers.](draft_files/diagram-1.svg)

Figure 1. Compare diagram: Three pairs of questions that the old cache regarded as equal

<a id="sec-consequences"></a>

## Consequences

- Good, because a wrong store is no longer a question of resemblance. It would need a wrong field, and a field can be tested.
- Good, because a changed opening hour is right at once. There is no stored copy.
- Good, because the evaluation can see it. It now calls the complete system from the outside.
- Neutral, because the 1.9 seconds do not depend on the cache. They were reached by the other changes, before the cache was added in week eight [2].
- Bad, because seven of a hundred questions go back to a model. The cost rises from 75 to 80 on the index, about 7%.
- Bad, because the small model can still mistake a topic or a store. The error is less likely than before and easier to see, and it is not impossible.
- Bad, because eleven topics now need an owner each. An unmaintained rule in a system of record becomes a wrong answer at the speed of a cache.
- Bad, because customers who are signed in get no benefit from the cache. They are also the ones for whom a mix-up is worst.

<a id="sec-confirmation"></a>

## Confirmation

1. The evaluation calls the assistant as a customer does. The old one called the model directly and could not see the cache [1].
2. It contains 80 pairs of similar questions with different answers [1]. They test the topic and the fields as well as the key. One wrong pair stops a release.
3. Before the opening, and then each month, people read 1,000 answers that were given without a model. The measure "wrong hits" stands above the measure "speed" in the report.
4. Three tests look for a shared answer where none may be: two customers who are signed in, a guest who asks about an order, and the same words on two article pages.

A sample of 1,000 without a wrong answer still allows a true rate of about 0.3% [2]. The tests on fields and persons carry the weight, and the sample looks for the mistake that nobody has thought of.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-threshold"></a>

## Semantic cache with a higher threshold

- Good, because it is one number in a configuration, and it could start today.
- Bad, because Eastbridge and Westbridge are at 0.97, and article numbers that differ in one digit are closer still.
- Bad, because at 0.99 it still gives eight wrong answers in 424. That decides, and not the budget, which it misses by a single point.

<a id="sec-option-topics"></a>

## Semantic cache for approved topics only

- Good, because personal questions would stay outside, if the topic is recognized. The chosen option needs this recognition too. There a doubt leads to the main model, and here a mistake leads to a stored answer.
- Bad, because the topics with the most repetitions, opening hours and returns, are those with the most dangerous neighbours.
- Bad, because the recognition of personal questions has already failed once. The rule had looked for the word "my" [1].

<a id="sec-option-exact"></a>

## Prepared answers and an exact cache with a complete key

- Good, because the frequent questions are few. Eleven topics cover 22% of all questions, and exact repetitions add about 5% [2].
- Good, because the systems of record exist, and stores maintain their hours there already.
- Bad, because the work is about 14 days, against one hour for a new threshold [2].
- Bad, because a question in unusual words does not reach a prepared answer. It goes to the model and takes longer.

<a id="sec-option-none"></a>

## No cache

- Good, because an error of this kind is impossible.
- Good, because the target of two seconds is met without it.
- Bad, because it costs a third more than in December and exceeds the budget, and the opening hours would still be read by a model from a page.

<a id="sec-more"></a>

# More Information

**What we had tested.** The cache passed every check that we had. The quality of the evaluation was unchanged, because the evaluation did not contain the cache. On 24 December at three in the afternoon, an employee on duty asked the assistant about his own store, got the right answer, and noted "cannot be reproduced" [1]. Nobody had asked before him in similar words. The report of that day showed the best speed since the start.

**The rule we take from this:** a component that can answer is part of what is evaluated. The other AI teams have received it together with the 80 pairs.

**Personal data.** The 61 cases were found on 28 December and reported to the data protection officer the same day. With this advice, the company assessed the risk on 29 December, within the 72 hours that the GDPR sets for a notification [5]. An order date had been shown without a name, an address or an article. The assessment came to an unlikely risk, so the authority was not notified, and the breach stands in the register with its reasons. The cases were found by a query for stored answers whose trace had read an order, and not by a word in the question. This finds every answer with data from the order system. The stored answers were deleted on 30 December, with the consent of the data protection officer. A list of the 61 cases, without the answers, is kept with the register for three years. We informed the customers concerned nevertheless, both those who had received a date and those to whom it belonged [1] [2].

**Note added on 26 February 2027.** All conditions of the confirmation were met on 18 February: none of the 80 pairs received the answer of its neighbour, and no test on fields or persons brought an answer to the wrong customer. The solution has been open to all customers since 22 February. It answers 27% of the questions without a model. Of 1,000 answers in the sample, none was wrong. The first word still comes within 1.9 seconds in 95% of cases [1] [2].

We would decide again if a semantic cache could prove for each hit that the answers are the same, or if the share answered without a model fell below 15%.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 17.6: Worked Example — Meeting a Two-Second First Response*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch17-performance-latency-and-capacity.qmd
2. DocForge w5 examples (2026). *Every target was met: illustrative assumptions (cases/speed-cost-continuity/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 17.2: Streaming, Caching and Batching*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch17-performance-latency-and-capacity.qmd
4. arXiv:2502.03771 (2025). *Schroeder, L. G. et al.: vCache: Verified Semantic Prompt Caching*. https://arxiv.org/abs/2502.03771
5. European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Article 33: Notification of a personal data breach to the supervisory authority*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
