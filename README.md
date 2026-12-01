# SWYNEX-AI-Problem-Design

**Task 1: AI Problem Design** | SWYNEX Technologies Data/AI Internship
**Author:** Sujal Raut

## 1. Problem Statement

**Use case:** Text classification of customer reviews for an online clothing store.

Small online clothing retailers receive hundreds of free-text reviews but rarely have time to read them all. Important complaints (late delivery, wrong size, poor fabric) get buried inside general praise or criticism, so the owner cannot tell what to fix first.

**Proposed AI task:** Given a single customer review, automatically assign it **one primary topic label** so the owner can see at a glance what customers are talking about.

| Label | Meaning |
|---|---|
| Fit and Size | Review is mainly about how the garment fits or size accuracy |
| Fabric and Quality | Material, stitching, durability, colour fading |
| Style and Look | Design, appearance, how it looks when worn |
| Price and Value | Cost, discounts, whether it was worth the money |
| Delivery and Service | Shipping speed, packaging, returns, support |
| Other | Anything that does not fit the above |

This is a deliberately narrow, single-label, six-class problem. It is small enough to build and evaluate properly, which is the point of this task.

## 2. Target User

**Primary user:** The owner or store manager of a small online clothing boutique (1 to 10 staff) who has no data team.

**What they need:** A weekly summary such as "28% of this week's reviews are about fit and size," so they can decide whether to fix size charts, change a supplier, or improve shipping.

**What they do not need:** A model that writes replies, predicts sales, or judges individual customers.

## 3. Why AI (and Why Not Just Rules)

- A keyword list ("size", "small", "large") catches obvious cases but fails on phrasing like "I had to return it because it did not sit right on me."
- Reviews are informal and vary in length, spelling, and style.
- A text classifier can learn these patterns from labelled examples without hand-written rules for every case.

A keyword-rule baseline will still be built first (see Section 6), so the value of the AI approach is measured rather than assumed.

## 4. Data Source

- **Candidate dataset:** A public e-commerce clothing reviews dataset (for example, the "Women's E-Commerce Clothing Reviews" dataset on Kaggle), which contains review text, titles, ratings, and product categories.
- **Planned sample:** About 500 to 1,000 reviews, kept small so that labelling is manageable.
- **Labelling:** Reviews will be manually labelled with one of the six topics above using a short written labelling guide. A second pass on a subset (about 50 reviews) will check labelling consistency.
- **Licence and privacy:** Confirm the dataset licence before use. Use only public review text; no names, emails, or other personal data are needed or stored.

## 5. Constraints

| Area | Constraint |
|---|---|
| Data size | Small labelled set (hundreds, not millions), so simple models and pre-trained text embeddings are preferred over training large models from scratch |
| Compute | Must run on a normal laptop or free cloud notebook |
| Language | English reviews only |
| Labels | One label per review; reviews that mix topics are labelled by the dominant topic |
| Explainability | The owner should be able to see example reviews behind each label |
| Scope | No automatic actions (for example, no auto-replies or refunds); output is a report for a human |

## 6. Evaluation Approach

**Data split:** 70% train, 15% validation, 15% test. The test set stays untouched until the final evaluation. Stratified split to keep the label mix similar.

**Baselines (to beat):**
1. Majority-class predictor.
2. Keyword-rule classifier.
3. TF-IDF with logistic regression.

**Candidate model:** Pre-trained sentence embeddings with a simple classifier, or a small fine-tuned transformer if the data allows.

**Metrics:**
- **Macro F1** (main metric): treats all six labels equally, so rare classes are not ignored.
- **Per-class precision and recall:** to see which topics the model confuses.
- **Confusion matrix:** to find systematic mix-ups (for example, Fit and Size vs. Style and Look).

**Error analysis:** Read at least 30 wrong predictions and group the causes (ambiguous review, mixed topics, sarcasm, labelling mistake).

## 7. Success Criteria

The project counts as successful if, on the held-out test set:

1. The model beats the keyword-rule baseline by a clear margin in macro F1.
2. No single label has recall below an agreed minimum (for example, 0.60) so that no topic is silently missed.
3. Labelling agreement between my two passes is high enough to trust the labels (reported, not assumed).
4. A sample weekly summary can be generated from model output and checked by hand against the real reviews.

*Exact target values will be fixed after the baseline results are known, and results will be reported honestly, including failures.*

## 8. Risks and Limitations

- **Label subjectivity:** Many reviews cover several topics; a single label is a simplification.
- **Small data:** Results may vary a lot between random splits, so run multiple seeds and report the spread.
- **Dataset bias:** The data covers one product type and customer group, so results may not transfer to other stores.
- **Misuse:** Topic counts should support decisions, not be used to judge or identify individual customers.

## 9. Out of Scope

Sentiment scoring, multi-label tagging, review generation, fake review detection, and multilingual support.

## 10. Next Steps

1. Download the dataset and sample reviews.
2. Write the labelling guide and label the sample.
3. Build the baselines and record their scores.
4. Train and evaluate the candidate model.
5. Write up results and error analysis.

---

*This document is the problem design for Task 1. No model results are claimed here.*
