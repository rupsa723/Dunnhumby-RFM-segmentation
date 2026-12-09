# 🛒 RFM Customer Segmentation

### Dunnhumby — The Complete Journey | Python · Power BI

> *"The retailer treats all 2,500 households the same. Who's worth keeping? Who is at risk of churning? And where do the campaigns and coupons actually go?"*

---

## The Short Version

A grocery retailer sends the same campaigns and coupons to every household. I scored all 2,500 households on Recency, Frequency and Monetary value, split them into eight segments, and used that to see where campaigns and coupons go.

- 🏆 **Champions are 20.4% of households and bring 45.4% of revenue**
- ⚠️ **42.6% of households are At Risk or Lost (churn risk)**; they spent $2.14M over the two years. 174 (7.0%) have made no purchase in 90+ days
- 💸 **916 households never received a campaign**, while 98% of Champions did
- 🎟️ **Champions make 60.1% of all coupon redemptions**, averaging 246 baskets each over the two years. Of all targeted households, 27.4% redeemed a coupon

---

## Pipeline

```
7 CSVs  →  Python (pandas)  →  rfm_segments.csv  →  Power BI
           data checks,              +
           quintile scoring,     source CSVs for
           segment rules         transactions, campaigns, coupons
```

| Step | Tool | What it does |
|---|---|---|
| Analysis | Python (pandas, numpy, matplotlib) | Data checks, `pd.qcut()` scoring, segment rules, campaign and coupon analysis |
| Output | `rfm_segments.csv` | One row per household: R, F, M, score, segment, demographics |
| Reporting | Power BI (DAX) | 4-page dashboard on the scored file and the source CSVs |

Dataset: [Dunnhumby — The Complete Journey](https://www.kaggle.com/datasets/frtgnn/dunnhumby-the-complete-journey) (Kaggle, free account).

---

## 8 Customer Segments

Rule-based segments over 2,595,732 transaction rows. Every household lands in one.

| Segment | Households | Avg RFM Score | Revenue % | Rule |
|---|---|---|---|---|
| Champions | 509 | 13.84 | 45.4% | R≥4, F≥4, M≥4 |
| At Risk | 565 | 8.36 | 18.4% | R∈[2,3], F≥2, M≥2 |
| Loyal | 330 | 11.53 | 17.0% | F≥4, R≥3 |
| Potential Loyalists | 306 | 9.81 | 8.5% | R≥4, F∈[2,3] |
| Lost | 500 | 4.73 | 8.1% | R=1 |
| Occasional Shoppers | 198 | 5.07 | 1.9% | R∈[2,4], F=1 |
| Low Value | 62 | 5.45 | 0.4% | R∈[2,3], F≥2, M=1 |
| Recent Occasional | 30 | 7.33 | 0.2% | R=5, F=1 |

Each score is a quintile, so every score from 1 to 5 holds exactly 500 households. All three measures are heavily skewed: spend runs from $8.17 to $38,319.79 with a median of $2,157.75, and equal-width bands would put over 90% of households in the bottom band.

The notebook labels the two F = 1 segments with the usual template names, One-time Buyers and New Customers. The dashboard shows them as Occasional Shoppers and Recent Occasional, because F = 1 means the bottom fifth by number of baskets (1 to 32): Occasional Shoppers average 21 baskets, and Recent Occasional households first appear on day 85 at the median.

## Churn Risk

At Risk and Lost together are the churn-risk group: 1,065 households (42.6%). At Risk last bought 5 to 28 days ago, Lost 28 days or more ago. Because scores are quintiles, Lost always holds exactly 500 households.

A dated measure gives a stricter count: 174 households (7.0%), all of them Lost, have made no purchase in 90+ days, and 70 none in 180+ days.

I checked the recency rank against later behaviour. Scored the same way at day 500, 90.6% of the bottom recency group bought again in days 501 to 711. The rank shows who to watch; the 90-day count is the one to report as churn.

---

## Dashboard

📊 **[Interactive dashboard (.pbix)](DRIVE-LINK-TO-UPDATE)** — needs Power BI Desktop (free)
📄 **PDF export** in this repo shows every page with key segment selections, no software needed

### Page 0 — How We Score Customers

*RFM method, segment rules, score distribution, dataset figures*

![Methodology](assets/page0_methodology.png)

### Page 1 — Executive Summary

*Households, revenue, churn risk, 90-day lapse, monthly revenue, revenue by segment*

![Executive Summary](assets/page1_executive.png)

### Page 2 — Segment Deep-Dive *(Champions selected)*

*Demographics, department spend, RFM scores and share of baskets for one segment at a time*

![Segment Deep-Dive](assets/page2_champions.png)

### Page 3 — Promotion Intelligence

*Targeting coverage, coupon redemptions, campaign types*

![Promotion Intelligence](assets/page3_promotion.png)

---

## Champions Stand Out on Number of Baskets, Not Basket Size

Champions spend **$29.32 per basket**, less than At Risk ($32.20), Potential Loyalists ($34.07) or Occasional Shoppers ($36.64).

They average **246 baskets over the two years**, bought on 188 different days. Potential Loyalists average 66 baskets and Occasional Shoppers 21.

---

## Where Campaigns and Coupons Go

| Segment | Targeted | Share of coupon redemptions | Redeemed, of those targeted |
|---|---|---|---|
| Champions | 98.0% | 60.1% | 43.7% |
| Loyal | 93.9% | 18.9% | 29.7% |
| At Risk | 69.6% | 10.4% | 15.8% |
| Potential Loyalists | 60.1% | 5.6% | 18.5% |
| Lost | 33.4% | 5.0% | 16.2% |
| Low Value | 14.5% | 0.0% | 0% (9 targeted) |
| Occasional Shoppers | 10.1% | 0.04% | 5.0% (20 targeted) |
| Recent Occasional | 6.7% | 0.0% | 0% (2 targeted) |

Champions and Loyal are almost all targeted; Lost and the three smallest segments mostly are not. Every coupon redemption comes from a household that received that campaign, so redemption is measured among targeted households: 434 of 1,584 (27.4%). On that basis Lost (16.2%) redeem about as often as At Risk (15.8%), even though only a third of Lost households were ever targeted.

**The 97.9% campaign "response" rate says little.** It counts any purchase made during a campaign's window. The average window is 47 days, and the median household shopped on 70 of the 711 days, roughly once every 10 days. The 916 households never targeted are mostly Lost and infrequent shoppers, not a random holdout, so the effect of a campaign can't be measured.

| Type | Campaigns | Households reached | Households per campaign |
|---|---|---|---|
| TypeA | 5 | 60.5% | about 796 |
| TypeB | 19 | 40.9% | about 140 |
| TypeC | 6 | 15.9% | about 96 |

TypeB makes up most of the campaigns, but each one is small.

---

## Recommendations

Each of these is a test to run against a holdout group.

1. **Test fewer campaigns for Champions.** 98% are already targeted and they make 60.1% of coupon redemptions.
2. **Test reaching the At Risk households no one has contacted.** At Risk is the largest segment (565 households, 18.4% of revenue), and 172 of them have never received a campaign.
3. **Test including Lost households.** 333 of 500 were never targeted. Of those that were, 16.2% redeemed a coupon.
4. **Test coupons on Potential Loyalists.** 306 households, last purchase 2.4 days ago on average, $34.07 basket, and 18.5% of those targeted have redeemed a coupon.
5. **Hold out a control group** in the next campaign so its effect can be measured.

---

## Data Limitations

- Demographics cover 801 of 2,500 households (32%), and 43% of those 801 are Champions against 20.4% overall. Income and household-size findings describe that group only.
- `DAY` is a number from 1 to 711; Day 1 is treated as 1 January 2017. Nearly all households (2,491 of 2,500) first appear in the first four months, and the last month has 12 days, so the first and last months of the revenue trend are partial.
- No campaign control group, so response rates can't be read as campaign effect.
- Churn risk is a recency rank. Scored at day 500, 90.6% of the bottom recency group bought again later (see Churn Risk).
- Segments are scored over the same 711 days in which the campaigns ran, so targeting and segment can't be separated in time.
- Many households share a recency or basket count, and every R and F boundary falls inside a tied group. Ranking with `method='first'` splits those ties in row order, so each score holds exactly 500 households.
- R, F and M cover the full 711 days. A household active early that later stopped can still score well on F and M.
- One household has 1,300 baskets on 504 different days. It is kept in the analysis.

---

## Repo Contents

| Path | What it is |
|---|---|
| `RFM_Engine.ipynb` | Python pipeline with printed checks at every stage |
| `rfm_segments.csv` | 2,500 scored households, loaded by the dashboard |
| `RFM_presentation.pptx` | 12-slide walkthrough: method, findings, limitations, what to test next |
| `RFM_dashboard.pdf` | All four dashboard pages as static images |
| [.pbix on Drive](https://drive.google.com/file/d/1AiKAsTLiY4y2Je1PcvOC1ZzofhwoyVe1/view?usp=drive_link) | Interactive dashboard, about 26 MB so hosted outside the repo |

Dataset not included. Download from [Kaggle](https://www.kaggle.com/datasets/frtgnn/dunnhumby-the-complete-journey).

---

*Python and Power BI. Dataset: Dunnhumby The Complete Journey.*
