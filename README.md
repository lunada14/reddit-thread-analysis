# Sentiment & Topic Analysis of the 2024 US Elections on Reddit

A text analysis of public reaction to the 2024 US presidential election, based on comments from the r/politics subreddit in the two months following the vote.

## Overview

This project explores how Reddit users discussed the 2024 US elections, the candidates, and the major political parties. Using sentiment analysis and topic modeling, it aims to surface:

- Overall sentiment toward the candidates and parties
- The most prominent topics in post-election discussion
- How public perception compares with expectations given Reddit's known left lean

Because r/politics tends to lean left, we initially expected a strongly anti-Trump skew. The results turned out to be more nuanced than that.

## Dataset

- **Source**: Comments from the [r/politics](https://www.reddit.com/r/politics/) subreddit
- **Time window**: Approximately two months following the November 2024 elections
- **Collection method**: [Apify Reddit Scraper](https://apify.com/)
- **Size**: *update with number of comments / threads*

The raw data is not included in this repository due to platform terms of service. The scraping configuration and processing scripts are provided so the dataset can be reproduced.

## Methods

**Preprocessing**
- Tokenization, part-of-speech tagging, and lemmatization
- N-gram analysis to capture multi-word expressions
- Stopword removal with custom additions for political and Reddit-specific terms
- Removal of deleted/removed comments, bots, and duplicates

**Sentiment Analysis**
- Sentiment scoring of comments mentioning each candidate and party
- Comparison of sentiment distributions across Trump, Harris, and the two parties

**Topic Modeling**
- Latent Dirichlet Allocation (LDA) to extract dominant themes
- Manual interpretation and labeling of topics based on top keywords

## Key Findings

- **Sentiment was surprisingly similar** for both candidates, but slightly *more negative* toward Kamala Harris and Democrats than toward Donald Trump — counter to what we expected from a left-leaning subreddit.
- **Volume of discussion was heavily Trump-dominated**: comments mentioning Trump outnumbered those mentioning Harris by roughly 4 to 1.
- **Keyword frequency confirmed the imbalance**: "Trump" was the single most frequent word, while "Kamala" and "Biden" only entered the top 20 after excluding common verbs like *go, get, like, would, think, say, want,* and *see*.
- **Three distinct topics emerged from the LDA model**:
  1. **General political discourse** — keywords like *candidate, woman, campaign, party, voter*.
  2. **Presidential policy and world affairs** — keywords like *Ukraine, war, tax, military, government*.
  3. **Hostile / anti-Trump rhetoric** — keywords like *Hitler, propaganda, rapist, Nazi, felon*, most likely directed at Trump.

Overall, Trump dominated the conversation in volume, and — somewhat unexpectedly — the average sentiment skewed slightly more favorable toward the newly elected president than toward his opponent.
