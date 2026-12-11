---
tags:
  - moc
---

# User-Centred Evaluation Map

What do people actually get out of a search system? The [[Evaluation Map]] scores rankings. This map asks whether those scores predict what users experience: how quickly they succeed, and whether they reach the right answer.

## Learning Order

**1. The idea**

1. [[User-Centred Evaluation]]: state quality in human terms, and predict it.
2. [[User Effort as Time]]: the cost that matters is time, not rank.

**2. Modelling users**

3. [[Building a User Model]]: a complete small example, start here if the rest feels abstract.
4. [[Time-Biased Gain]]: the same idea as a real measure.
5. [[Simulation for Evaluation]]: replace the formula with a simulated user.
6. [[Calibrating and Validating User Models]]: when may you trust the model?
7. [[Interface Effects on Search Performance]]: what rank-based measures miss. **Flagged in lecture as a possible exam question.**

**3. Beyond relevance**

8. [[Relevance vs Correctness]]: on topic is not the same as true.
9. [[How Search Results Influence Decisions]]: people follow the majority of results.
10. [[Reducing Health Misinformation in Search]]: measure help and harm separately, then re-rank.

## How It Fits Together

```mermaid
graph LR
    O["Observe users"] --> M["Model"]
    M --> C["Calibrate"]
    C --> V["Validate"]
    V --> P["Predict"]
```

The idea appears three times, with growing realism. The class experiment skips validation in the notes; the other two include it.

| | Class experiment | Time-biased gain | 48-user simulation |
| --- | --- | --- | --- |
| User | One average reader | One average searcher | 48 individual searchers |
| Can skip results? | No | Yes, by not clicking | Yes, by not clicking |
| Can stop early? | No | Yes, exponential decay | Yes, same decay |
| Output | Gain-vs-time curve | One number | A distribution |

The last part changes the question from *how fast* people find relevant documents to *whether those documents are good for them*.

## Principles

- Every measure is a model of a user. Ask what it predicts, and whether that was checked.
- The interface is part of the system being evaluated.
- All models are wrong, but some are useful.
- "Non-relevant" can mean harmless or harmful. Keep the two apart.
- If no existing measure predicts what you care about, inventing one may be worth the effort.

## Where Next

- [[Evaluation Map]]: the standard measures and significance tests that come first.
- [[Search Result Presentation Map]]: the interface whose effect is being measured.
- [[Large Language Models and RAG Map]]: chat, where time can be measured even without a ranked list.
