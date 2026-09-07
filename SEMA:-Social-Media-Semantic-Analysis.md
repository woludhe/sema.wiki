SEMA: Social Media Semantic Analysis

**Discovery of the Market's Sentimental Moods from Micro-Blogging Posts through Text Clustering and Lexical Analysis Algorithms**

MSc Dissertation — University of Liverpool (Merit), 2016
Author: Wendy A.G. Oludhe

---

## Overview

SEMA (Social Media Semantic Analysis) explores whether a market's sentiment toward corporate social media activity can be reliably discovered through automated text clustering and lexical analysis of micro-blogging posts. The project simulates sentiment-classification algorithms against real social media comments and evaluates how well automated classification aligns with human judgment.

---

## Research Question

Can text clustering and lexical analysis algorithms accurately and usefully classify the sentiment of micro-blogging posts, well enough to support real market research on corporate social media response?

---

## Methodology

### Sentiment Classification Scale

Posts/comments were classified on a five-point sentiment scale:

- Very Negative
- Negative
- Neutral
- Positive
- Very Positive

### Approach

The system combines two components confirmed from the project repository:

- **Lexical analysis**: built using **Sentiword**, a Node.js package wrapping the **SentiWordNet** lexical sentiment dictionary — an established lexicon assigning sentiment scores to words, used here as the foundation for automatically scoring text sentiment.
- **Application/simulation layer**: built in **C#/.NET** (Visual Studio solution "Social Semantics"), which housed the simulation of the algorithm's classification behavior presented to survey participants.

### Human Validation Survey

To validate the algorithm's classifications, a survey was conducted comparing automated sentiment classification against human judgment. Participants were presented with the following framing:

> "As part of my dissertation research, I would like to help us discover the market's sentimental mood from micro-blogging posts through identified text clustering and lexical analysis algorithms. What you'll experience will be a simulation of the identified algorithms at work which automatically mark text comments as very negative, negative, neutral, positive and very positive. Your participation in the remaining part of the survey will help us establish how these algorithms can further be used to improve market research in terms of effectively analyzing the market's response to corporate social media posts."

Participants reviewed real social media comments and classified them on the same five-point scale, allowing a direct comparison between human-labeled sentiment and the algorithm's output.

---

## Findings

***

---

## Limitations

Lexical methods struggling with sarcasm/context, sample size constraints, platform-specific language quirks.

---

## Implications for Market Research

The research suggests that automated sentiment classification of micro-blogging posts can support market research into corporate social media response.

---

## Tools & Technologies

- **C#/.NET** — application/simulation layer (Visual Studio solution: "Social Semantics")
- **Node.js** — lexical sentiment scoring layer
- **Sentiword** (npm package) — wraps **SentiWordNet**, the lexical sentiment dictionary used to score word/phrase sentiment

---

## Citation

Oludhe, W.A.G. (2016). *Discovery of the market's sentimental moods from micro-blogging posts through text clustering and lexical analysis algorithms.* MSc Dissertation, University of Liverpool.
