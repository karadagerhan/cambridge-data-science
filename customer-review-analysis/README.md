# Finding themes in customer reviews

**Text preprocessing · Topic modelling · LDA · BERTopic**

What recurring issues can you find in a collection of customer reviews without reading and tagging each one by hand?

## How I approached it

I preprocessed the review text and compared LDA with BERTopic. LDA looks for words that tend to appear together. BERTopic groups reviews by similarity in their text embeddings. I compared the themes the two approaches surfaced instead of assuming they'd organise the reviews in the same way.

## What I would look for before using it

I'd ask whether a team could understand each theme and decide what to investigate. Similar wording doesn't always mean the same customer problem, and a topic on its own doesn't establish whether customers felt positively or negatively about it.

*Cambridge Data Science with Machine Learning & AI Career Accelerator. This public write-up covers the approach only; the original data, notebook and results are not included.*

[Back to selected projects](../README.md)
