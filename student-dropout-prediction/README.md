# Student dropout prediction

**Imbalanced classification · XGBoost · Neural networks**

Could a model flag students who may need support without overlooking most of the students who go on to drop out?

## How I approached it

I compared XGBoost with a neural network. Because dropout was the less common outcome, I looked at **recall for the dropout class**: of the students who actually dropped out, how many did the model flag? Overall accuracy alone could make a model look good even if it rarely caught those cases.

## What I would look for before using it

Higher recall can come with more false alarms. In a real support workflow, I'd weigh missed cases against how many alerts the team could follow up on. A flag would be a prompt for a conversation, not a judgement about a student.

*Cambridge Data Science with Machine Learning & AI Career Accelerator. This public write-up covers the approach only; the original data, notebook and results are not included.*

[Back to selected projects](../README.md)
