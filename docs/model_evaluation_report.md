# Model Evaluation Report: Guest Review Sentiment Classification
**Project:** Guest Experience Analytics & Sentiment Intelligence (Montra Hospitality Intel)
**Prepared by:** Adedamola Akano
**Date:** 28 October 2026
**Notebooks:** `baselines.ipynb`, `bert_sentiment.ipynb` (Colab), `evaluation.ipynb`
**Experiment tracking:** MLflow (`sentiment_baselines`, `sentiment_bert`, `final_test_evaluation`)

---

## 1. Summary

- Reviews were classified as **negative, neutral or positive** using classical baselines (TF-IDF with Logistic Regression, Naive Bayes and a Linear SVM) and a fine-tuned **BERT** model.
- On the held-out test set, **BERT reaches 94.3% accuracy and 94.4% macro-F1; the best baseline (Linear SVM) reaches 93.9% and 94.1%**. BERT makes 27 fewer errors out of 7,000 reviews (401 against 428).
- Four BERT configurations (two model sizes, two learning rates, with and without masked city names) produced **identical predictions** on all 6,999 validation reviews. The same 391 reviews are misclassified in every run. This indicates a **ceiling of about 94.4%** for text-based classification on this dataset.
- Reading the errors suggests the ceiling is mostly a **label problem**, not a model problem: many misclassified reviews have neutral wording but a positive or negative label.

## 2. Data and evaluation design

| Item | Detail |
|---|---|
| Source | Montra reviews table, joined with bookings, guests and hotels (35,000 reviews) |
| Target | `sentiment_label` (negative 28.2%, neutral 38.2%, positive 33.7%) |
| Split | 60/20/20: train 21,001, validation 6,999, test 7,000 |
| Split method | Stratified by label; identical review texts kept in the same split (no text appears in two splits) |
| Model input | Review text only. `rating_score` was **not** used as a feature, to avoid leakage |
| Model selection | Validation set only. The test set was scored once, for the two reported models |
| Metrics | Accuracy, macro precision, macro recall, macro-F1, per-class scores, confusion matrix |

**Reference points.** Always predicting the largest class (neutral) scores 38.2%. A rating-band rule (negative below 2, neutral 2 to 3, positive above 3) reproduced about 69.7% of labels on the full dataset.

## 3. Baseline models (validation set)

TF-IDF features (minimum document frequency 2, sublinear term frequency). Stop words were kept, because negations carry sentiment.

| Model | Word range | Accuracy | Macro-F1 |
|---|---|---|---|
| Linear SVM | single words | 0.939 | 0.941 |
| Logistic Regression | single words | 0.938 | 0.940 |
| Logistic Regression | word pairs | 0.937 | 0.939 |
| Linear SVM | word pairs | 0.937 | 0.938 |
| Naive Bayes | single words | 0.929 | 0.931 |
| Naive Bayes | word pairs | 0.929 | 0.931 |

All six models fall within about one point of each other. Word pairs gave no benefit. The Linear SVM with single words was selected as the baseline of record.

## 4. BERT experiments (validation set)

`bert-base-uncased` and `distilbert-base-uncased`, fine-tuned for sequence classification on a Colab T4 GPU. Batch size 32, AdamW, linear warm-up and decay, half-precision training. The best epoch was kept.

| Run | Model | Learning rate | Epochs | Text | Accuracy | Macro-F1 | Time per epoch |
|---|---|---|---|---|---|---|---|
| 1 | BERT | 2e-5 | 3 | original | 0.9441 | 0.9454 | about 113 s |
| 2 | BERT | 5e-5 | 2 | original | 0.9441 | 0.9454 | 115 s |
| 3 | DistilBERT | 5e-5 | 2 | original | 0.9441 | 0.9454 | 59 s |
| 4 | BERT | 2e-5 | 2 | city names masked | 0.9441 | 0.9454 | about 113 s |

**Observations**

- Scores were identical across epochs within each run and across all four runs (precision 0.9481, recall 0.9433 for run 1), while training loss fell from about 0.38 to 0.25.
- A direct comparison of the saved predictions showed **0 reviews on which the four runs disagree**, and **391 reviews wrong in every run**.
- DistilBERT matched BERT at roughly half the training time per epoch.
- Masking city names had no effect on sentiment performance.

## 5. Final test-set results

| Model | Accuracy | Macro-F1 | Errors (of 7,000) |
|---|---|---|---|
| Always guess neutral | 0.382 | – | – |
| Linear SVM (TF-IDF, single words) | 0.9389 | 0.9405 | 428 |
| BERT (bert-base-uncased) | 0.9427 | 0.9443 | 401 |

Per-class test results:

| Class | SVM precision / recall / F1 | BERT precision / recall / F1 |
|---|---|---|
| Negative | 0.968 / 0.934 / 0.951 | 0.969 / 0.941 / 0.954 |
| Neutral | 0.898 / 0.947 / 0.922 | 0.907 / 0.947 / 0.927 |
| Positive | 0.964 / 0.934 / 0.949 | 0.964 / 0.940 / 0.952 |

BERT confusion matrix (rows actual, columns predicted):

| | negative | neutral | positive |
|---|---|---|---|
| negative | 1,856 | 117 | 0 |
| neutral | 60 | 2,529 | 82 |
| positive | 0 | 142 | 2,214 |

SVM confusion matrix:

| | negative | neutral | positive |
|---|---|---|---|
| negative | 1,843 | 130 | 0 |
| neutral | 60 | 2,529 | 82 |
| positive | 0 | 156 | 2,200 |

**Findings**

- Test scores match validation scores (BERT 94.4% to 94.3%; SVM 93.9% to 93.9%), so there is no sign of over-tuning to the validation set.
- BERT's advantage is **0.4 percentage points (27 reviews)**. All of it comes from negative and positive reviews that BERT no longer places in neutral. The neutral row is identical for both models.
- **Neither model ever confuses negative with positive.** Every error involves the neutral class, which is the weakest (lowest precision).
- A simple SVM trains in seconds and comes within 0.4 points of fine-tuned BERT.

## 6. Error analysis

**Where errors occur.** All 391 validation errors involve neutral: negative or positive reviews predicted as neutral, or neutral reviews predicted as negative or positive. Only 2.6% of the baseline's errors involved identical texts carrying conflicting labels, so duplicates do not explain them.

**What the errors look like.** In a sample of ten baseline errors:

- **Eight** had plainly neutral wording (for example "fairly ordinary", "about what we expected", "would neither recommend nor avoid it") but a positive or negative label.
- **One** had clearly negative wording (disappointed, rude receptionist, limited breakfast) but a neutral label; the model predicted negative.
- **One** was genuinely mixed (one negative and one neutral sentence).

**Do the labels follow the rating?** The exploratory analysis found that labels and ratings are strongly related but have no clean cutoff (see the EDA report: for example, no review rated below 2 is labelled positive and none rated above 4 is labelled negative, yet the middle bands mix all three labels). A direct test on the reviews BERT reads as neutral, comparing rating band with label, was not completed within the project timeframe and is listed as a next step.

**Manual classification of errors:** limited to the ten baseline errors described above. A larger classified sample was not completed within the project timeframe.

**Interpretation.** The evidence points to labels that follow a noisy numeric rating more than the review wording, so a fraction of reviews cannot be classified "correctly" from the text alone. This is a hypothesis supported by the samples above, not a proven cause.

## 7. Limitations

- **Label quality** caps achievable accuracy at about 94% regardless of model.
- The review language is highly regular and built from recurring phrases, so results may be higher than on free-form reviews.
- Single data split and a single random seed per configuration; no confidence intervals. The 0.4-point gap between BERT and the SVM is small.
- The error-analysis samples are small (10 and 30 reviews).
- Models were trained on whole reviews; applying them to single sentences (for aspect-level sentiment) is a change of setting and is checked separately.

## 8. Recommendations

1. Use BERT for the sentence-level sentiment analysis, and report the Linear SVM as the lightweight alternative that is nearly as accurate.
2. Ask Montra how the sentiment labels were produced. If they derive from star ratings, the neutral class boundary should be reviewed before further modelling.
3. Do not invest in further hyperparameter tuning on this dataset; it did not change a single prediction.
4. If labels can be corrected, retrain and re-evaluate. That is the most likely route to better performance.
