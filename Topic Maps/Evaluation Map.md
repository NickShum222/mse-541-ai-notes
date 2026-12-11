---
tags:
  - moc
---

# Evaluation Map

Is engine B better than engine A? This is a large part of the course, because a search engine can work exactly as coded and still be bad.

## Learning Order

**1. Approaches**

- [[Evaluating Search Engines]]: why it is hard, and five methods compared.
- [[Online Evaluation and A-B Testing]]: real users, live system.
- [[Offline Evaluation]]: observe, model, predict. The course's focus.
- [[Relevance Feedback]]: an interaction that the one-query simplification leaves out.

**2. Ground truth**

- [[Test Collections]]: documents, topics, qrels.
- [[Relevance Judgments]]: binary, graded, preference.
- [[Pooling]]: how TREC judges a large collection affordably.
- [[Test Collection Robustness]]: what goes wrong when judgments are missing.
- [[Continuous Active Learning]]: machine-assisted judging.

**3. Measures**

- [[Precision and Recall at Rank N]]: cut the ranking, count.
- [[Precision-Recall Curves]]: the whole trade-off as a picture.
- [[Average Precision]]: the picture as one number; MAP over topics.
- [[Cumulative Gain]]: value accumulated down the list, and the limits of that model.
- [[NDCG]]: graded, discounted, normalized.
- [[Time-Biased Gain]]: time instead of rank.

**4. Is the difference real?**

- [[Practical vs Statistical Significance]]: two questions, in order.
- [[Paired Experiments]]: same topics for both systems.
- [[Randomization Test]]: what a p-value means.
- [[Choosing a Significance Test]]: match the test to the statistic you report.

## How It Fits Together

```mermaid
graph TD
    T["Topics, documents, qrels"] --> M["Per-topic score for A and B<br/>AP, NDCG, P@10"]
    M --> D["Per-topic differences"]
    D --> P["Is the mean difference big enough to matter?"]
    P --> S["Two-tailed paired t-test"]
```

Which measure to use:

| Measure | Judgments | Best for | Blind to |
| --- | --- | --- | --- |
| P@10 | Binary | First-page quality | Everything below rank 10 |
| AP / MAP | Binary | Overall ranking, recall matters | How users actually read |
| NDCG | Graded | Best documents at the very top | Duplicates, harm, reading time |
| TBG | Needs a user model | Interface changes | Expensive to set up |

## Principles

- Every measure is a model of a user. Ask whether that user is realistic.
- Recall, AP, and NDCG take their totals from the **qrels**, never from the retrieved list.
- Unjudged means "assumed non-relevant", which penalizes novel systems.
- Use several measures. No single one captures search quality.

## Where Next

- [[User-Centred Evaluation Map]]: from scoring rankings to predicting what people get out of them.
- [[Foundations of Information Retrieval Map]]: [[Precision and Recall]] and the [[Cranfield Experiments]] come first.
- [[Search Result Presentation Map]]: an improvement that rank-based measures cannot see.
- [[Large Language Models and RAG Map]]: where this machinery breaks down.
