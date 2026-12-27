# Zippto Night Owl: are late-night orders making or losing money?

**Answer: losing money.** Night contribution is -Rs 21.52 per order; day is +Rs 97.17. Data: 3 August to 22 November 2026. Night means 00:00 to 04:00 IST; launch was 28 September.

## 1. Data quality (M1)

| Step or issue | Rows affected | Fix | Rows after |
| --- | --- | --- | --- |
| Raw orders | - | - | 340,249 |
| UTC timestamps (legacy_pos) | 102,224 | Add 5h30m | 340,249 |
| 13 city spellings | 102,359 | Map to 4 cities | 340,249 |
| Duplicates (same order_id and status) | 3,702 | Keep one | 336,547 |
| Test orders (C_TEST_QA, GMV Rs 1) | 900 | Remove | 335,647 |
| Refunds as negative rows (id ends -R) | 10,005 | Attach to parent order | 325,642 |
| Cancelled orders | 8,661 | Exclude | 316,981 |

**A cleaning decision to know:** duplicates were removed before test orders. The other order gives 3,685 duplicates and the same 316,981 final rows. Copies differ only in source system, timestamp format and city spelling; after converting to IST their times agree. Refunds are counted against the parent order's date, not the refund row's (6 hours later).

## 2. Unit economics (M2)

Net revenue = 22% x (GMV - discount) + delivery fee. Contribution = net revenue - rider cost for the IST hour - Rs 7 packaging - night store cost. The store cost is Rs 2,300 x 16 night stores x 56 nights, spread over each store-night's orders. Store-nights with no orders are included in the cost; this data has none.

| Per order since launch (Rs) | Night | Day |
| --- | --- | --- |
| GMV | 475.08 | 575.30 |
| Discount | 10.84 | 11.73 |
| Net revenue | 113.71 | 138.99 |
| Rider | 58.00 | 34.81 |
| Packaging | 7.00 | 7.00 |
| Store | 70.23 | 0.00 |
| Contribution | -21.52 | 97.17 |

| Hour band | Bengaluru | Gurugram | Hyderabad | Mumbai | All |
| --- | --- | --- | --- | --- | --- |
| Night 00-04 | -1.77 | -50.65 | -52.14 | -9.41 | -21.52 |
| 06-12 | 97.70 | 98.12 | 96.94 | 97.62 | 97.61 |
| 12-17 | 99.50 | 99.33 | 98.11 | 98.39 | 98.88 |
| 17-21 | 96.64 | 97.84 | 97.80 | 97.65 | 97.37 |
| 21-24 | 93.06 | 94.05 | 94.69 | 93.83 | 93.76 |

**Refund sensitivity.** The cost sheet's formula does not deduct refunds, so the figures above exclude them. Deducting full refunds gives night -Rs 34.44 and day +Rs 86.76. Deducting only the 22% margin on refunds gives night about -Rs 24.36.

## 3. The 12 questions (M3)

| # | Question | Answer |
| --- | --- | --- |
| 1 | Delivered orders, 16 weeks | 316,981 |
| 2 | Net GMV since launch | Bengaluru Rs 3,21,23,772; Mumbai Rs 2,91,64,027; Gurugram Rs 1,70,17,373; Hyderabad Rs 1,68,15,853 |
| 3 | Night share of orders | 16.89% |
| 4 | AOV night / day | Rs 475.08 / Rs 575.30 |
| 5 | On-time night / day | 80.31% / 66.58% |
| 6 | Contribution per order night / day | -Rs 21.52 / Rs 97.17 |
| 7 | Worst city per night order | Hyderabad (-Rs 52.14) |
| 8 | Night repeat rate | 85.72% of 8,968 customers |
| 9 | Refund rate night / day | 2.719% / 1.810% |
| 10 | Duplicate rows removed | 3,702 |
| 11 | Raw rows in UTC | 102,224 |
| 12 | Night orders per user, free / control | 0.7467 / 0.6501, lift 14.85% |

The query for each answer is in docs/answers.md in the repository.

## 4. Experiment: free delivery vs control (M4)

**Randomisation.** 21,098 free and 20,902 control (sample ratio p = 0.34). City mix (p = 0.49), pre-launch orders (p = 0.83) and pre-launch GMV (p = 0.53) are balanced. Account age differs by 3 days in 254 (p = 0.009). It is small, and adjusting for it, pre-launch orders and city leaves the result unchanged: +0.097 night orders per user (95% CI 0.067 to 0.126).

| Metric (8 weeks) | Control | Free | Difference (95% CI) | p |
| --- | --- | --- | --- | --- |
| Ordered at night at least once | 21.18% | 21.53% | +0.35 pts (-0.43 to 1.14) | 0.38 |
| Night orders per user | 0.650 | 0.747 | +0.097 (0.067 to 0.126) | \<0.001 |
| Night orders per night customer | 3.07 | 3.47 | +0.40 (0.33 to 0.47) | \<0.001 |
| Night AOV (Rs) | 474.54 | 475.54 | +0.99 (-4.2 to 6.2) | 0.71 |
| Day orders per user | 3.421 | 3.454 | +0.033 (-0.026 to 0.091) | 0.28 |
| Contribution per night order (Rs) | -8.31 | -32.91 | -24.60 (-26.17 to -23.03) | \<0.001 |
| Contribution per user before store cost (Rs) | 371.84 | 364.37 | -7.47 (-13.77 to -1.16) | 0.020 |

The conversion and night-customer rows answer different questions: free delivery did not bring more people to night ordering; those who ordered did so more often. The per-night-customer comparison is descriptive, because it conditions on an outcome.

**Novelty effect (lift in night orders per user, 95% CI).**

| Week | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lift % | 36.6 | 27.2 | 12.0 | 14.4 | 10.2 | 12.5 | 7.5 | 0.0 |
| Low | 28.0 | 18.9 | 4.3 | 6.5 | 2.3 | 4.7 | -0.4 | -7.5 |
| High | 45.1 | 35.5 | 19.8 | 22.4 | 18.1 | 20.3 | 15.3 | 7.4 |

The lift falls about 4.3 points a week (p = 0.002). Control stayed near 0.08 orders per user per week.

**Could the result be wrong?** Yes. The 14.9% is an 8-week average that overstates the later effect. Week 16 alone is noisy and does not prove the effect is exactly zero. Customers in the same store may influence each other, weekly checks are multiple comparisons, and nothing is known beyond week 16.

## 5. Dashboard (M5)

Filters: city, hour band, week range and experiment group. Metrics: orders, GMV, AOV, margin per order, repeat rate and on-time %. Drill down from city to store to day to orders. Store cost in a filtered view is each order's share of its store-night cost.

## 6. CFO memo (M6)

The one-page memo is in docs/memo.pdf.

**City scenario at Rs 25 (weeks 13 to 16 volume, control-group margin, before refunds)**

| City | Orders per store-night | Break-even | Contribution per order (Rs) |
| --- | --- | --- | --- |
| Bengaluru | 43.3 | 37.2 | +8.7 |
| Mumbai | 39.4 | 37.1 | +3.6 |
| Gurugram | 22.9 | 37.7 | -39.3 |
| Hyderabad | 21.9 | 36.3 | -41.8 |

## 7. AI judgment (M7)

Claude (an AI model) wrote the SQL, analysis code, dashboard and report text. Checks: row counts reconciled at each cleaning step; duplicate timestamps compared after time-zone conversion; refunds matched to parent orders and capped at parent GMV; dashboard totals compared with the SQL answers (orders, night AOV, night margin, repeat rate, on-time); lift re-estimated with covariate adjustment.

**Where it was wrong:** the first version of the cleaning SQL removed test orders before duplicates, so question 10 came out as 3,685. That left out 17 duplicate rows belonging to test orders. The order of the two steps was swapped, giving 3,702.

## 8. Bonus

**Do night users order more by day?** Comparing day orders per week before and after launch, night customers changed by -0.007 relative to others (95% CI -0.014 to 0.001): no evidence of a day-time gain. The randomised comparison of day orders also shows none. The first comparison is not randomised.

**4-week night demand forecast.** Average by city and weekday over the last 4 weeks. Tested on weeks 13 to 16 using weeks 9 to 12: average daily error 9.2%, over-forecast 5.5%.

| City | Night orders per week | Next 4 weeks |
| --- | --- | --- |
| Bengaluru | 1,211 | 4,844 |
| Mumbai | 1,105 | 4,418 |
| Gurugram | 642 | 2,567 |
| Hyderabad | 613 | 2,451 |
| Total | 3,570 | 14,280 |

The forecast assumes current pricing and no holiday effects.

---

# CFO memo: night delivery (00:00 to 04:00)

**Decision:** do not keep nights in their current form. End free night delivery now. Charge Rs 25, keep nights in Bengaluru and Mumbai as a 4-week trial, and pause them in Gurugram and Hyderabad.

## Evidence

- **Nights lose money.** Contribution is -Rs 21.52 per night order against +Rs 97.17 by day, about -Rs 6.3 lakh over 8 weeks. Rider cost is Rs 58 and the night store adds Rs 70 per order.
- **City density decides it.** At Rs 25 a store needs about 37 orders a night to break even. Bengaluru has about 43 and Mumbai 39. Gurugram and Hyderabad have 22 to 23.
- **Free delivery bought a fading bump.** Night orders per user rose 14.9% over 8 weeks, but the lift fell from 37% in week 9 to zero in week 16. It cost Rs 24.60 of margin per night order.

At Rs 25, Bengaluru and Mumbai together would make about +Rs 1.2 lakh per 8 weeks before refunds.

## Is it building a habit?

Not shown. 85.7% of night customers ordered at night at least twice, but total night orders fell from 3,946 a week to 3,538. Day ordering did not change.

## Risks

- **The profit is thin.** If refunds are deducted in full (about Rs 13 per night order), Bengaluru and Mumbai also turn slightly negative.
- Volume at Rs 25 is assumed to hold. Users who lose free delivery may order less than the control group did.
- Eight weeks, with a novelty effect, is a short window. Longer-term retention could be higher.
- Closing stores may have exit costs or affect brand, which the data does not cover.

## Gate after 4 weeks

Keep a city only if it averages at least 37 night orders per store per night, or 47 if refunds are counted in full. On today's volume neither city passes the stricter test, so consolidating night stores should be tested too.