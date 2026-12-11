---
tags:
  - concept
aliases:
  - Tokenizer
  - Course Tokenizer
  - Downcasing
---

# Tokenization

## Core Idea

Breaking a string of characters into smaller units called **tokens**. It is the first stage of the [[Text Processing Pipeline]] and fixes the vocabulary everything else works with.

## Course Tokenization Scheme

**Step 1: Downcasing.** Convert every letter to lowercase.

- Advantages:
    - Users do not need to worry about capitalization.
    - Words at the beginning of sentences match their lowercase forms.
- Disadvantages:
    - Loses distinctions between proper nouns, acronyms, and ordinary words.
    - `CAT` (company) vs `cat` (animal); `Mark` (name) vs `mark` (verb).

**Step 2: Split on non-alphanumeric characters.**

- Alphanumeric characters are letters `a-z` and digits `0-9`.
- Split wherever a character is not alphanumeric.
- Spaces, punctuation, and symbols are discarded as separators.

So a token is a contiguous run of letters and digits. This is the **LLD** scheme in the [[Tokenization Scheme Experiments]].

## Example

Input:

```
We use 2 IR models in our experiments: 1) language modeling (LM)
```

Output:

```
we use 2 ir models in our experiments 1 language modeling lm
```

## Handling Typos and Unknown Terms

**Course approach**

- Assume users spell words correctly.
- If a query term has no match in the collection, it is generally discarded.
- If all query terms are discarded, return no matches.

**Major search engine approach**

- Detect and correct spelling errors.
- Google previously suggested corrections with "Did you mean...".
- It now often corrects the query automatically while letting users search their original spelling.

## Connections

- The scheme has an **unbounded vocabulary**: every new string of letters and digits is a new token. [[Heaps' Law]] says such strings never stop arriving, which is why the lexicon in the [[Inverted Index]] has to grow dynamically. [[Byte Pair Encoding]] makes the opposite choice, a fixed vocabulary of subword pieces.

## Source

- [[Lecture Notes#Tokenization]]
- [[Lecture Notes#Course Tokenization Scheme]]
- [[Lecture Notes#Handling Typos and Unknown Terms]]
