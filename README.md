# Marketing A/B Test: Did the Advert Work?

**Question:** Did the advert increase sales, by how much, and is the result real?

**Tools:** Python (Pandas, SciPy), SQL (SQLite), Power BI

![Dashboard](images/dashboard.png)

## Result
Users who saw the advert converted at 2.55% compared to 1.79% for the PSA control group—a statistically significant 43.1% relative lift (+0.77 percentage points, z = 7.37, p = 1.7e-13), generating roughly 4,343 incremental buyers.

## Key findings
1. **Significant overall lift:** The ad group achieved a 2.55% conversion rate (14,423 buyers out of 564,577 users) versus 1.79% in the PSA group (420 buyers out of 23,524 users), representing a +0.77 percentage-point gain (95% CI: 0.60 to 0.94 points) and ~4,343 extra buyers.
2. **26+ ad exposure threshold:** For users shown 1–25 adverts, conversion rates were nearly identical between groups (0.33% vs. 0.40% for 1–10 ads; 2.38% vs. 2.48% for 11–25 ads), whereas a wide advantage opened up from 26+ views onward (reaching 11.63% vs. 5.77% for 51–100 ads).
3. **Peak conversion timing:** Within the ad group, Monday delivered the highest conversion rate by day (3.32% vs. Saturday's 2.13% low), and 4:00 PM (hour 16) performed best among high-volume hours at 3.09%.

## Recommendations
- **Continue the campaign and validate profitability:** Keep the advert active and pair the ~4,343 incremental conversions with ad spend and average order value data to confirm net return on investment.
- **Test ad frequency caps:** Run a randomized experiment with frequency caps around 25+ impressions to test whether repeated exposure causes higher conversion or simply reflects heavier internet users.
- **Prioritize high-performing days and hours:** Concentrate ad delivery and bidding on Mondays, Tuesdays (3.04%), and peak afternoon windows around 4:00 PM to capture higher-converting traffic.

## Method
- Cleaned 588,101 records in Python (removed index column, standardized column names, verified 0 duplicates and 0 missing values, and created `ads_band` exposure tiers)
- Ran a two-proportion z-test and a 95% confidence interval in SciPy
- Answered seven business questions in SQL using SQLite
- Built a one-page Power BI dashboard

## Limits
- Uneven groups (96.0% Ad vs. 4.0% PSA, though 23,524 control users provides solid statistical power), no campaign cost or revenue data to measure net profit, and subgroup results by day, hour, and ad count show observational links rather than randomized causal proof.

## Data
Marketing A/B Testing, Kaggle (`faviovaz/marketing-ab-testing`)
