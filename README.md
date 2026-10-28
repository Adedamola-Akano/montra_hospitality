# Montra Guest Experience Analytics & Sentiment Intelligence

Turns unstructured hotel guest reviews into measurable guest-experience intelligence for **Montra Hospitality Intel**: what guests talk about, how they feel about it, and which hotels and aspects need attention.

**Data:** 35,000 reviews across 25 hotels (January 2025 to June 2026), joined with bookings, guest profiles and hotel details. The data is company-internal and is **not included** in this repository.

## Key results

| Area | Result |
|---|---|
| Sentiment classification (test set) | BERT 94.3% accuracy / 94.4% macro-F1; best baseline (Linear SVM) 93.9% / 94.1% |
| Accuracy ceiling | Four BERT configurations made identical predictions; the same 391 validation reviews are wrong in every run. The ceiling (about 94.4%) appears to come from labels that do not always follow the wording |
| Topics | BERTopic used for discovery on sentences; a keyword codebook assigns eight aspects (manual audits about 95% accurate) |
| Business finding | Sentiment depends mainly on hotel tier: 11 hotels negative overall, 10 mildly positive, 4 strongly positive. At 3-star hotels the widest gaps to 5-star are cleanliness, check-in, facilities and staff and service |

## Reports (in `docs/`)

- `eda report.md`: exploratory data analysis findings
- `model_evaluation_report.md`: baselines, BERT experiments, final test results, error analysis
- `business_insight_report.md`: aspect-level sentiment by hotel and star level, with recommendations
- `hotel_aspect_heatmap.png`: net sentiment for each hotel and aspect

## Workflow and notebooks (in `notebooks/`)

| Step | Notebook | What it does |
|---|---|---|
| 1. Collect and profile | `data_cleaning.ipynb` | Connects to the database, joins the four tables, profiles the data, saves a local snapshot |
| 2. Explore | `eda.ipynb` | Ratings, labels, volumes, review length, hotel, segment and text analysis |
| 3. Clean and prepare | `cleaning.ipynb` | Fixes, text versions for BERT and for baselines, duplicate flags, train/validation/test split, Great Expectations validation (19 rules) |
| 4. Topics and aspects | Topic modelling notebook (Colab) | BERTopic experiments on reviews and sentences, keyword codebook, audits |
| 5. Baselines | `baselines.ipynb` | TF-IDF with Logistic Regression, Naive Bayes and Linear SVM; MLflow logging; test evaluation; sentence-level scoring |
| 6. BERT | `bert_sentiment.ipynb` (Colab) | Fine-tunes BERT and DistilBERT, four experiments, test evaluation |
| 6b. BERT sentence scoring | `bert_sentence_scoring.ipynb` (Colab) | Retrains BERT for one epoch without Google Drive and re-scores every sentence as a cross-check |
| 7. Evaluate and analyse | `evaluation.ipynb` | Logs BERT results to MLflow; sentiment by aspect, star level and hotel; error analysis |

## Design decisions worth knowing

- **No leakage:** `rating_score` is never a model input. The fixed split is stratified and keeps identical review texts together.
- **Stop words are kept** for the baselines, because negations carry sentiment.
- **Experiments are tracked in MLflow** (`sentiment_baselines`, `sentiment_bert`, `final_test_evaluation`).
- **Review-level topic modelling was rejected** after experiments showed whole reviews cluster around their opening lines. Sentence-level modelling with a keyword codebook performed better.
- **Sentence-level sentiment** was scored with the Logistic Regression baseline and cross-checked by re-scoring with BERT (retrained for one epoch in `bert_sentence_scoring.ipynb`; validation accuracy 94.41%). The two models gave the same label for all 85,829 sentences, although their probabilities differ (mean difference in neutral probability about 0.10), and aspect-level net sentiment was identical to one decimal place.

## Reproducing the work

1. Create a Python environment and install the packages in `requirements.txt`.
2. Provide your own database connection string. **Never commit credentials.** Keep them in a git-ignored `.env` file or in a private repository only.
3. Run the notebooks in the order above. Raw and derived data are written to `data/`, which is git-ignored.
4. BERT fine-tuning and topic modelling were run in Google Colab on a T4 GPU, with files stored on Google Drive.
5. View experiments with `mlflow ui --backend-store-uri sqlite:///mlflow.db`.

## Limitations

- Sentiment labels appear to follow a noisy numeric rating more than the wording, which limits accuracy for any text model.
- The review language is highly regular and built from repeated phrases, so results may not transfer to free-form reviews.
- Single split and single seed per configuration; small samples in the manual audits.
- Findings are descriptive, not causal.
- Two hotel records share the name "Edinburgh Riverside Hotel" (ids 9 and 14); they are kept separate pending confirmation.

## Not done yet

- A repeatable data-collection script (the dataset and snapshot are built in `data_cleaning.ipynb`).
- Time-trend analysis of sentiment by hotel and aspect.

