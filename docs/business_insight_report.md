# Business Insight Report: What Guests Say and How They Feel
**Project:** Guest Experience Analytics & Sentiment Intelligence (Montra Hospitality Intel)
**Prepared by:** Adedamola Akano
**Date:** 28 October 2026
**Based on:** 35,000 guest reviews across 25 hotels (January 2025 to June 2026)

---

## 1. Executive summary

Guests' sentiment depends far more on **which hotel they stayed in** than on which part of the stay they are discussing.

1. **There are three clear tiers of hotels, with no overlap.** Eleven hotels have negative overall sentiment, ten are mildly positive, and four are strongly positive. The groups line up with the 3-, 4- and 5-star hotels.
2. **Across the whole portfolio, no single aspect is a standout problem.** Net sentiment is slightly positive for all eight aspects we measure (between +2 and +6 points).
3. **At the 3-star hotels, every aspect is negative** (between −5 and −9 points). The weakness is broad. The widest gaps to the 5-star hotels are in **cleanliness (41 points), check-in and arrival (32), facilities (31) and staff and service (30)**.
4. **The weakest hotels are concentrated in Glasgow and Edinburgh.** The four lowest-scoring hotels are Glasgow Skyline, the two Edinburgh Riverside entries and Glasgow Harbour.
5. **The strongest hotels set a benchmark.** Nottingham Riverside, The London Heritage, Liverpool Metropolitan and London Metropolitan score +21 to +25 overall, with cleanliness at +24 to +38.

## 2. What the numbers mean

Each review was split into sentences (85,829 in total). Every sentence was assigned to an **aspect** (what it talks about) and given a **sentiment** (negative, neutral or positive). **Net sentiment** is the percentage of positive sentences minus the percentage of negative ones. A positive number is favourable, a negative number unfavourable, and 0 is balanced.

## 3. What guests talk about

| Aspect | Sentences | Share of all sentences |
|---|---|---|
| Check-in and arrival | 8,801 | 10.3% |
| Food and dining | 8,769 | 10.2% |
| Facilities (pool, gym, spa, lounge, Wi-Fi, business centre) | 8,743 | 10.2% |
| Pricing | 8,615 | 10.0% |
| Staff and service | 8,582 | 10.0% |
| Location | 8,431 | 9.8% |
| Cleanliness | 6,353 | 7.4% |
| Room quality | 2,272 | 2.6% |
| General remarks (overall verdicts, openings, closings) | 22,817 | 26.6% |
| Trip suitability ("perfect for a solo trip", "not ideal for a business trip") | 2,446 | 2.8% |

Guests give roughly equal attention to the six main aspects.

## 4. How guests feel, by aspect (all hotels)

| Aspect | % negative | % positive | Net sentiment |
|---|---|---|---|
| Facilities | 24.6 | 26.9 | +2.3 |
| Staff and service | 24.3 | 26.8 | +2.5 |
| Pricing | 23.6 | 26.8 | +3.1 |
| Room quality | 4.0 | 7.3 | +3.3 |
| Location | 23.4 | 27.2 | +3.8 |
| Food and dining | 23.1 | 27.2 | +4.1 |
| Check-in and arrival | 23.0 | 27.3 | +4.3 |
| Cleanliness | 30.0 | 36.0 | +6.0 |

- Overall differences between aspects are small. Facilities and staff and service are the lowest, but only by a few points.
- **Cleanliness is the most polarising aspect.** It has both the highest share of positive sentences (36%) and of negative ones (30%), so guests rarely describe it in neutral terms. When cleanliness is good it is noticed, and when it is bad it is noticed too.
- Room quality sentences are almost all neutral (about 89%), mostly "acceptable" or "in decent shape". They say little about satisfaction.

## 5. Where the differences really are: hotel tier

Net sentiment by aspect and hotel star level:

| Aspect | 3-star | 4-star | 5-star | Gap (5-star minus 3-star) |
|---|---|---|---|---|
| Cleanliness | −8.6 | +11.6 | +32.6 | 41.2 |
| Check-in and arrival | −7.5 | +9.0 | +24.6 | 32.1 |
| Facilities | −7.7 | +5.3 | +23.2 | 30.9 |
| Staff and service | −8.2 | +6.9 | +22.0 | 30.2 |
| Pricing | −6.1 | +6.1 | +22.8 | 28.9 |
| Food and dining | −6.2 | +8.3 | +21.6 | 27.8 |
| Location | −5.3 | +7.1 | +20.5 | 25.8 |
| Room quality | −0.1 | +5.9 | +6.3 | 6.4 |

- 3-star hotels are negative on every aspect except room quality. Their weakest aspects are **cleanliness (−8.6)** and **staff and service (−8.2)**, followed by facilities (−7.7) and check-in (−7.5).
- 5-star hotels are strongly positive on all of them, with **cleanliness (+32.6)** the standout.
- Because the 3-star deficit is spread across nearly all aspects, there is no single quick fix. It is a general gap in guest experience.

## 6. Hotel-by-hotel view

Overall net sentiment (full eight-aspect grid in `docs/hotel_aspect_heatmap.png`):

**Five weakest hotels**

| Hotel | Overall net sentiment |
|---|---|
| Glasgow Skyline Hotel | −10 |
| Edinburgh Riverside Hotel (id 9) | −9 |
| Glasgow Harbour Hotel | −8 |
| Edinburgh Riverside Hotel (id 14) | −8 |
| Leicester Harbour Hotel | −7 |

**Five strongest hotels**

| Hotel | Overall net sentiment |
|---|---|
| Nottingham Riverside Hotel | +25 |
| The London Heritage | +23 |
| Liverpool Metropolitan | +22 |
| London Metropolitan | +21 |
| The Birmingham Heritage | +10 |

**Specific trouble spots (net sentiment for one hotel and aspect)**

| Hotel | Aspect | Net sentiment |
|---|---|---|
| The Glasgow Heritage | Cleanliness | −16 |
| The Oxford Boutique | Cleanliness | −13 |
| Edinburgh Riverside Hotel (id 14) | Pricing | −13 |
| Glasgow Skyline Hotel | Cleanliness | −12 |
| Glasgow Harbour Hotel | Cleanliness | −12 |
| Brighton Heritage | Check-in and arrival | −12 |
| Edinburgh Riverside Hotel (id 9) | Staff and service | −12 |
| Leicester Harbour Hotel | Facilities | −12 |

**Benchmarks:** The London Heritage scores +38 on cleanliness and +30 on check-in and arrival. Nottingham Riverside scores +25 or higher on staff, check-in, food, pricing and facilities.

Within the 3-star group the hotels are fairly close together (overall between −4 and −10), so the ranking within that group should be read as indicative, not exact.

## 7. Recommendations

1. **Make cleanliness the first priority at the 3-star hotels,** especially Glasgow Heritage, Oxford Boutique, Glasgow Skyline and Glasgow Harbour. Cleanliness has the widest gap to the top hotels and is the area guests mention most emphatically, in both directions.
2. **Follow with staff and service, and check-in and arrival.** Staff and service is the second-weakest aspect at 3-star hotels. Check-in at Brighton Heritage is a specific weak point.
3. **Learn from the benchmark hotels.** Nottingham Riverside and The London Heritage show what strong cleanliness, check-in and staff sentiment look like at scale. Compare their practices with the weakest hotels.
4. **Review pricing perception at Edinburgh Riverside (id 14).** It scores −13 on pricing, the lowest pricing score in the portfolio.
5. **Give the Glasgow and Edinburgh group extra management attention.** The four weakest hotels are all there.
6. **Track the grid over time** (monthly or quarterly) to see whether actions move the numbers. This is the main product opportunity for Montra: topic and sentiment intelligence alongside revenue and occupancy.

## 8. How much to trust these findings

- **Sentiment per sentence was predicted by a model.** It reproduces the sentiment of whole reviews about 93% of the time, and the sentences inspected looked sensible. Individual sentences will still occasionally be mislabelled.
- **Aspect assignment is rule-based.** In two manual checks of about 40 sentences each, roughly 95% or more were assigned correctly.
- **The labels used to train the sentiment model are imperfect.** A ceiling of about 94% accuracy at review level appears to come from labels that do not always follow the wording (see the model evaluation report).
- **The review language is highly regular,** which can make results look cleaner than they would on free-form reviews.
- **These findings are descriptive, not causal.** They show where sentiment is lower, not why.
- **Hotel differences within a star level are small** and based on roughly 1,400 reviews per hotel.
- **Two hotel records share the name "Edinburgh Riverside Hotel"** (ids 9 and 14). They are kept separate here. Montra should confirm whether they are two properties or a duplicate record.

- **The result does not depend on the sentiment model.** Re-scoring all sentences with a fine-tuned BERT model instead of Logistic Regression gave the same label for all 85,829 sentences (the models' probabilities differ, so this is not a copy), and aspect-level net sentiment was identical to one decimal place. Both models learn the same wording cues, which also reflects how regular the review language is.

## 9. Suggested next steps

- Confirm with Montra how the sentiment labels were produced, and whether they can be corrected.
- Add a time trend, with monthly sentiment by hotel and aspect, to show whether sentiment is improving or worsening.
- Add guest segment views (customer type, booking channel, country). Earlier analysis found almost no difference by segment, so this is lower priority.
- Package the pipeline as a repeatable monthly report for each property.
