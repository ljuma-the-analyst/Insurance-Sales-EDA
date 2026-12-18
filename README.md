# Project Overview
### Objective: Identify demographic purchasing patterns, product mix drivers, and payment-term preferences to guide product positioning and future data collection.
![Insurance plan preference by age group](Insurance%20plan%20preference%20by%20age%20group.png)
#### Framework: Structured around data validation, core EDA (n = 100 raw records), and a deduplicated sensitivity view (n = 85).

### Key Analytical Findings

- Deduplication materially shifts totals: Removing 15 exact duplicate rows drops the dataset from n = 100 (10,763,500) to n = 85 (9,673,500), a reduction of 1,090,000 (-10.1%).
- Policyholder age averages ~33.5 years (median 33.0).
- By total amount, ages 21-30 (3,066,500) and 31-40 (3,487,000) combine to 6,553,500—60.9% of the raw total (28.5% + 32.4%; note that 1-decimal percentages across all age bands sum to 100.1% due to rounding) and 60.6% of the deduplicated total (26.7% + 33.9%).
- While policy terms extend up to 20 years, the median Premium Payment Term (PPT) is 10 years.

### Strategic Recommendations
- Segmented outreach (gated by Policy_ID): Focus educational and referral outreach for Nonpar on the core 21-30 and 31-40 cohorts once duplicate handling is confirmed. Position any higher-tier ULIP packaging around verified profit margin rather than gross Amount alone.

- Health pilot instead of repricing: Avoid repricing Health from n = 2 records. Test it as an optional rider or pilot bundle once benefit definitions and pricing tiers are locked.

- Limited-pay quote standardization: Present 10-year PPT options side-by-side with longer policy terms where underwriting rules permit, reflecting customer preference for shorter payment commitments.

- Age 51-60 governance: Keep 51-60 non-actionable for paid acquisition until a larger sample confirms demand and underwriting eligibility.
