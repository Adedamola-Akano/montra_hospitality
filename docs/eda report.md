# Exploratory Data Analysis Report
**Project:** Guest Experience Analytics & Sentiment Intelligence (Montra Hospitality Intel)
**Prepared by:** Adedamola Akano
**Date:** October 2026
**Source notebooks:** `data_cleaning.ipynb` (collection and profiling), `eda.ipynb`, `cleaning.ipynb`

---

## 1. Summary

Guest satisfaction in this dataset depends on the **hotel's star level**, not on who the guest is or how they booked. Everything structured we hold (customer type, booking channel, room type, loyalty status, country, stay length, spend) explains very little of why a guest rates a stay the way they do. The explanation sits in the review text, which supports the premise of this project.

Key findings:

1. The data is structurally clean: one review per booking, no orphaned records, consistent dates, and valid ratings.
2. Sentiment classes are reasonably balanced (neutral 38.2%, positive 33.7%, negative 28.2%).
3. Ratings and sentiment labels are strongly related but have no clean cutoff. A simple rating-band rule reproduces only about 70% of the labels.
4. 3-star hotels receive the lowest ratings and the most negative reviews. Location differences disappear once star level is accounted for.
5. Review language is highly regular and built from recurring phrases, which has consequences for modelling (Section 9).

---

## 2. Data overview

| Table | Rows | Columns |
|---|---|---|
| hotels | 25 | 5 |
| bookings | 35,000 | 9 |
| guests | 12,000 | 5 |
| reviews | 35,000 | 8 |

- Reviews were joined to bookings, guests and hotels on `booking_id`, `guest_id` and `hotel_id`. The joined dataset has **35,000 rows and 22 columns**.
- Every booking has exactly one review. 11,377 of the 12,000 guests appear in the data; the remaining 623 have no bookings and therefore no reviews, so nothing relevant was lost.
- Reviews span **2025-01-02 to 2026-06-30** (about 18 months).

## 3. Data quality

| Check | Result |
|---|---|
| Missing values | Only `loyalty_status` (6,036 of 12,000 guests; 17,615 reviews, 50.3%) |
| Reviews without a matching booking | 0 |
| `guest_id` / `hotel_id` mismatches between reviews and bookings | 0 / 0 |
| Duplicate `review_id` | 0 |
| Ratings outside 1 to 5 | 0 |
| Review dated in the future, before check-out, or check-out before check-in | 0 |
| `stay_duration` inconsistent with dates | 0 |

**Decisions taken**

- **`loyalty_status`:** missing values are treated as "No membership". This is an assumption to confirm with Montra.
- **Duplicate hotel name:** hotel IDs 9 and 14 are both named "Edinburgh Riverside Hotel" (Edinburgh, 3-star), with 1,487 and 1,422 reviews. They are kept as separate hotels and labelled by ID. It is not known whether they are two properties or a duplicate record (**open question**).
- **Duplicate review texts:** 829 reviews (2.4%) share their exact text with another review. They come from different bookings, so they were **flagged, not removed** (`is_dup_text`, `text_group`). Of the 365 distinct duplicated texts, 76 carry conflicting sentiment labels, covering 196 reviews (0.6%).

All 19 data-quality rules defined in Great Expectations pass on the saved cleaned dataset (`guest_reviews_clean.csv`).

## 4. Target variable: sentiment label

| Label | Reviews | Share |
|---|---|---|
| neutral | 13,355 | 38.2% |
| positive | 11,782 | 33.7% |
| negative | 9,863 | 28.2% |

No class dominates, so heavy resampling is unnecessary. Evaluation should report per-class scores and macro-F1 alongside accuracy.

## 5. Ratings and their relationship to labels

- Ratings are bell-shaped around 3.0, with pile-ups at the scale limits: **669 reviews at exactly 1.0 and 804 at exactly 5.0**, which suggests ratings are capped at the ends.
- Labels do not follow rating thresholds:

| Rating band | negative | neutral | positive |
|---|---|---|---|
| 0-2 | 5,247 | 147 | 0 |
| 2-3 | 4,384 | 7,722 | 345 |
| 3-4 | 232 | 5,360 | 6,434 |
| 4-5 | 0 | 126 | 5,003 |

- Predicting negative for 0-2, neutral for 2-3 and positive for 3-5 would be correct for 24,406 of 35,000 reviews (**69.7%**). This is a useful floor for judging any text model.
- Neutral is the least separable class: it overlaps both neighbours.
- `rating_score` must **not** be used as a model input, since it is closely tied to the label.

## 6. Volume over time and review length

- Review volume is steady at roughly **2,000 reviews per month**, with no real trend. The zigzag and the February dip reflect month length.
- January 2025 (about 1,400) and June 2026 (about 1,530) are low because the data starts and ends there. Exclude these months from trend comparisons, or compare reviews per day.
- Reviews are short: **13 to 40 words** (mean 29.2) and 67 to 280 characters. The mean length is identical (29.2 words) for all three sentiment classes, so length carries no sentiment signal. A maximum sequence length of 128 tokens for BERT should cover every review (to be confirmed with the tokenizer).

## 7. Hotel-level patterns

| Star level | Reviews | Avg rating | Negative share |
|---|---|---|---|
| 3-star | 15,450 | 2.86 | 33.95% |
| 4-star | 14,084 | 3.09 | 25.47% |
| 5-star | 5,466 | 3.33 | 18.84% |

- The five lowest-rated hotels are all 3-star (average rating 2.83 to 2.86, 33% to 35% negative). The highest-rated hotels are 5-star (up to 3.39).
- **Location has no effect once star level is held constant.** Average rating across cities: 3-star 2.84 to 2.90, 4-star 3.08 to 3.12, 5-star 3.30 to 3.39. The apparent city gap (Edinburgh 2.84 vs Nottingham 3.25) comes from which cities have which star levels. 44% of all reviews come from 3-star hotels.
- Hotels should be compared **within the same star band**.

## 8. Guest and booking characteristics

| Variable | Range of average rating |
|---|---|
| Customer type (5 groups) | 3.00 to 3.06 |
| Booking channel (7 groups) | 3.01 to 3.04 |
| Room type (6 groups) | 3.01 to 3.04 |
| Loyalty status (4 groups) | 3.01 to 3.04 |
| Guest country (15 countries) | 2.99 to 3.06 |

Correlation with `rating_score`: `star_rating` 0.182 (strongest), `total_rooms` 0.074, `stay_duration` 0.008, `previous_stays` 0.007, `total_amount` 0.003, review word count 0.002.

Star level accounts for only about 3% of the variation in ratings. Individual ratings vary widely within every tier, and the structured data alone predicts very little.

## 9. Review text and implications for modelling

The most frequent two-word phrases are **sentence frames, not topics**:

- Negative: "really affected our stay" (2,860 reviews, about 29% of negative reviews), "left a lot to be desired" (2,576), "high hopes" (about 920).
- Neutral: "fairly ordinary" (1,716), "fine, unremarkable" (1,712), "stood out in no way" (1,947).
- Positive (output only partly inspected): "wonderful time" (1,123), "great start" (1,097).

Reviews often combine two opinions about different aspects in one text (for example a neutral view of the room and a positive view of the price).

**Implications**

| Area | Decision |
|---|---|
| Baseline models | Likely to score high because stock phrases signal sentiment. Report this honestly, and expect BERT's advantage to be small. |
| Negations | Do not remove stop words for the baselines. Negations such as "not", "nor" and "wasn't" carry sentiment. |
| Topic modelling | Embeddings may cluster by tone instead of topic. Consider working at sentence level or on the aspect-bearing sentence. |
| Train/test split | Stratify by label and keep identical texts together using `text_group`. |
| Features | Never use `rating_score` as an input. |
| Error analysis | Use the 196 conflicting-label reviews and mixed-aspect reviews as examples. |

## 10. Open questions for Montra

1. Are hotel IDs 9 and 14 (both "Edinburgh Riverside Hotel") two properties or a duplicate record?
2. Do missing loyalty values mean "no membership"?
3. How were sentiment labels created? They are related to ratings but do not follow fixed thresholds, and 76 identical texts carry different labels.

## 11. Limitations

- The analysis covers only guests who stayed and left a review.
- Review language is highly regular, so model results on this dataset may not carry over to free-form real-world reviews.
- Segment differences were assessed by comparing averages and correlations, without formal significance testing.