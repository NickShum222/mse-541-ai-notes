---
tags:
  - concept
aliases:
  - Class Experiment
  - True Positive Rate
  - False Positive Rate
  - TPR
  - FPR
---

# Building a User Model

## Core Idea

You can invent an evaluation measure: observe users, write a simple model of what they do, set its parameters from the data, and use it to predict. The class did this in one lecture.

## Observe

Each student got one query and a ranked list of 10 passages, marked each passage relevant or not from rank 1 to rank 10, and recorded the total time. According to the official judgments, ranks **2, 4, 6, 7, and 10** were relevant.

## Model

- The user reads at a given rate.
- With some probability, the user recognizes a relevant passage and earns a gain of 1 **on finishing it**.
- Non-relevant passages always have a gain of 0. A user who thinks one is relevant is mistaken and gains nothing.

Gain is simply the number of relevant passages found.

## Calibrate

| Parameter | Class average | Typical in studies |
| --- | --- | --- |
| Reading speed | 0.53 s/word, or 112 words/min | |
| **True positive rate (TPR)**: P(judged relevant, given it is relevant) | 0.9 (quite high) | About 0.8 |
| **False positive rate (FPR)**: P(judged relevant, given it is not) | Not needed here | 0.1 or below for very good judges |

A student's TPR is the number of the five relevant passages they marked relevant, divided by 5.

> [!warning] Source note
> The figures differ slightly within the lecture: TPR is 0.9, but the prediction uses 91%; and 0.53 s/word works out to 113 words/min, not 112. Both look like rounding.

## Predict

The result is a curve of **expected relevant passages found against time**.

- Passage 1 takes 13.8 s on average and is not relevant, so the curve stays at 0.
- When passage 2 (relevant) is finished, the curve jumps by 0.91 (the lecture uses 91% here).
- And so on down the list: flat through non-relevant passages, a jump at the end of each relevant one.

The same model can score **any** ranking with known judgments. That makes it an evaluation measure.

## What It Leaves Out

- The time to enter a query.
- Stopping early: it assumes everyone reads every passage.
- Anything the interface offers beyond reading in order. A richer interface needs a more complex model.

## Connections

- [[Time-Biased Gain]] came about in much the same way. Its model also includes summaries, clicks, and stopping.
- Checking a model's predictions against real data is covered in [[Calibrating and Validating User Models]].

## Source

- [[Dec 1#A class experiment in modelling users]]
