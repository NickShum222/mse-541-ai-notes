---
tags:
  - concept
aliases:
  - Model Validation
  - Calibration
  - QQ Plot
  - Quantile-Quantile Plot
  - Weibull Distribution
---

# Calibrating and Validating User Models

## Core Idea

**Calibration** sets a model's parameters from observed data. **Validation** runs the calibrated model on the same task and asks: *do we get back what we started with?* If not, the model is junk and its predictions cannot be trusted.

## Intuition

- **Fitting a line.** If the data curves, the residuals are huge and the line missed what is going on. If the data is a line plus noise, the fit predicts well.
- **Simulating a factory.** Feed the simulation the real inputs and compare predicted output with actual output.
- **Cheating does not count.** "User 55 finds this many" matches the data perfectly, but it is not a model and predicts nothing.

## Calibration: the 48-User Study

Each user in the [[Time-Biased Gain]] study was modelled individually.

| Parameter | How it was set | Random draw? |
| --- | --- | --- |
| Time on a summary | A **Weibull distribution** fitted per user | Yes |
| Click probability, for relevant and non-relevant results | One value of each per user (TPR and FPR) | No, fixed values |
| Time on a document | A linear fit on document length, per user | Yes, around the line |
| Probability of saving a viewed document | Relevant or not | Not stated |
| When users stop | Microsoft search logs, **not** the study | |

The last row is a gross assumption. How long you search should depend on how much you need to find and how persistent you are.

## How Users Differed

Plotting each user's FPR against TPR for clicks on summaries:

- **Conservative** users avoid clicking on anything that might be non-relevant.
- **Liberal** users click freely. One clicked on every result.
- **Discrimination**, the ability to tell the two apart, moves a user toward the top-left corner. It was roughly the same for everyone.

So people differ in *tactics*, not ability. Once the full document is open, behaviour is highly similar.

## Validation

The simulated users got exactly the ranked lists the real users saw.

| Relevant documents saved in 10 min | 0.3 precision lists | 0.6 precision lists |
| --- | --- | --- |
| Actual users, mean (95% interval) | 7.4 (6.1 to 8.6) | 10.9 (9.2 to 12.6) |
| Simulation, mean | 6.22 | 11.28 |

Both simulated means fall inside the 95% confidence interval, so the lecture calls it a success.

> [!warning] Source note
> The lecture says both means fall inside "barely". That is true of 6.22, but 11.28 is close to the middle of its interval.

**QQ (quantile-quantile) plots** compare whole distributions, not just means. Each point pairs the two distributions' values at the same percentile. Points on the centre line mean the shapes match.

- **0.6 lists**: a good fit until the tail.
- **0.3 lists**: a good fit for only a small part. The model misses the proficient users who find much more. Smucker's guess is that they take shortcuts instead of reading fully.

**The earlier, average-user version** (Dec 1) was validated too. Plotting rank reached against time, real users **speed up** as they go, while that model is largely a straight line. Some misfit is normal. Validation tells you how good to expect the predictions to be.

## Connections

- [[Simulation for Evaluation]] uses the validated model.
- Why the 0.6 lists do not give twice as many documents is explained in [[Interface Effects on Search Performance]].
- [[NDCG]]'s discount, by contrast, was not fitted to observed behaviour, see [[Offline Evaluation#Every Measure Is a User Model]].

## Source

- [[Dec 3#Calibration]]
- [[Dec 3#Validation]]
- [[Dec 3#A student's question: how does it all fit together?]]
- [[Dec 1#Validation]]
