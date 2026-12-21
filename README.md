# Beauty Product & Customer Insights on Sephora — Independent Analytics Case Study

An independent marketing analytics project exploring product popularity, customer ratings, pricing and review feedback for selected beauty product listings on Sephora. The project uses Excel, Power Query and Tableau Public to translate historical data into actionable marketing recommendations.


## Tableau Dashboard Preview

![Tableau Dashboard](dashboard.png)

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/mriga.khera/viz/BeautyProductCustomerInsightsonSephoraIndependentAnalyticsCaseStudy/Dashboard2)
![Tableau Dashboard](dashboard.png)

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/mriga.khera/viz/BeautyProductCustomerInsightsonSephoraIndependentAnalyticsCaseStudy/Dashboard2)
| Product and review metrics | Result |
## Executive summary
| --- | ---: |
| Selected product listings | 15 |
| Brands represented | 12 |
| Extracted review records before deduplication | 5,017 |
| Review records retained after deduplication | 2,540 |
| Positive rating-based sentiment | 86.93% |
| Average listed product rating (unweighted) | 4.16 / 5 |
| Average listed product price (unweighted) | USD 70.93 |

The selected product analysis indicates differences in brand engagement and average ratings. The review analysis identifies hydration and texture as recurring themes in positively rated reviews, while product effectiveness and price/value are prominent in negatively rated reviews. Because the retained review sample is heavily concentrated on one product, its findings should inform product-level hypotheses rather than platform-wide conclusions.

## Business objectives

- Compare popularity and customer ratings across selected brands and products.
- Explore the relationship between listed product prices and customer ratings.
- Assess rating-based sentiment and identify recurring customer feedback themes.
- Translate quantitative findings and selected review excerpts into practical marketing and product recommendations.

## Data source and scope

- Dataset: [Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews), published by Nady Inky on Kaggle.
- The project uses historical product-listing information and customer review records, not current sales, revenue, or conversion data.
- Scope: 15 selected product listings from 12 brands. The review analysis covers only the matched, retained review records, not all 15 listings or all Sephora customers.
- Data transformations include selected-product filtering, column selection, duplicate handling, rating-based classification and keyword-based theme coding.
- The original dataset's license and redistribution conditions must be verified before publishing or distributing source data. This case study reports derived, aggregated findings.

## Tools and analytical workflow

| Tool | Application |
| --- | --- |
| Excel | Product and brand analysis, pivot tables, review classification, theme coding and summary calculations |
| Power Query | Combining review CSVs, selecting relevant fields and filtering review records to selected product IDs |
| Tableau Public | Interactive product, brand, sentiment and feedback visualizations |

### Data preparation

1. Selected 15 product listings and their identifiers for analysis.
2. Combined customer-review CSV files and retained relevant fields, including product ID, product name, brand, rating, recommendation indicator, review date, review title and review text.
3. Filtered reviews using the selected product IDs. The resulting extract contained 5,017 records across eight matched product IDs.
4. Identified a repeated set of 2,477 review records associated with the full-size and mini versions of Tatcha's Essence. Review comparisons indicated matching content, including records presented in a different order. Excluded one repeated variant set from the pooled sentiment analysis, leaving 2,540 records.
5. Classified review sentiment using star ratings: positive (4–5), neutral (3), negative (1–2).
6. Created binary keyword-based theme indicators and calculated mention rates within each sentiment group. Reviewed selected sample comments to interpret recurring themes.
7. Created product, brand, sentiment and feedback-theme summary datasets for Tableau.

## Key findings

### 1. Brand engagement and ratings

- NARS recorded the highest average loves count among the selected brands, at 281,913 per selected listing. Tatcha followed at 63,810.
- Youth To The People had the highest average listed customer rating in this selection (4.875/5), but its selected listing had only eight listed reviews. Ratings should be interpreted alongside review volume and sample size.
- Loves count is a popularity/engagement indicator, not a measurement of purchases or revenue. Brand rankings refer only to the selected product listings and are not a comprehensive assessment of each brand.

### 2. Price and customer satisfaction

The product-level scatter plot suggests a positive price–rating association within the selected listings. However, the small sample and a high-priced observation limit interpretation. Higher prices cannot be assumed to improve customer satisfaction.

### 3. Customer sentiment distribution

| Rating-based sentiment | Retained review count | Percentage |
| --- | ---: | ---: |
| Positive (4–5 stars) | 2,208 | 86.93% |
| Neutral (3 stars) | 174 | 6.85% |
| Negative (1–2 stars) | 158 | 6.22% |
| **Total** | **2,540** | **100.00%** |

The pooled review sample is predominantly positive. These values describe the retained sample only; they are not estimates of overall Sephora customer satisfaction.

### 4. Customer feedback themes

| Theme | % of positive reviews mentioning theme | % of negative reviews mentioning theme |
| --- | ---: | ---: |
| Product effectiveness | 30.12% | 50.00% |
| Hydration | 45.34% | 28.48% |
| Price and value | 26.99% | 42.41% |
| Skin sensitivity | 12.45% | 17.09% |
| Texture and application | 35.24% | 10.76% |

Mention rates are calculated separately within the positive (n=2,208) and negative (n=158) rating groups. A review may mention multiple themes, so the rates do not sum to 100%. A keyword mention does not establish whether an individual statement is favourable, unfavourable, or causal.

### 5. Qualitative review interpretation

A qualitative examination of selected review samples revealed the following recurring customer perceptions:

- Some positively rated reviews describe increased hydration, soft or smooth skin, a refreshing feel and easy incorporation into skincare routines.
- Some negatively rated reviews describe limited perceived results or no noticeable difference after use.
- Some reviewers question whether the perceived benefits justify the price, particularly for a premium skincare product.
- Texture preferences differ across reviewers; selected comments describe pleasant application, while others report a sticky or tacky feel.
- Some comments mention individual skin reactions or concerns about formulation. These are customer-reported experiences, not verified clinical findings.

These observations are paraphrased from selected review samples and support interpretation of the quantitative results. They do not constitute a representative qualitative survey.

## Business recommendations

The recommendations below are proposed actions for consideration and testing, not activities performed for or endorsed by Sephora or the featured brands.

| Priority | Evidence / customer insight | Proposed business action | Suggested success measure |
| --- | --- | --- | --- |
| 1 — Manage expectations of effectiveness | 50.00% of negative reviews mention effectiveness; sampled comments describe a lack of noticeable results. | Improve product education and present realistic, substantiated benefit claims, usage instructions and appropriate expectations. Test revised product-page content. | Effectiveness-related negative-review mention rate; customer satisfaction; product-page conversion where available |
| 2 — Strengthen the value proposition | 42.41% of negative reviews mention price/value; some sampled comments question the premium price. | Test messaging around amount, usage, product longevity and benefits. Consider testing trial-size offers and sample options rather than assuming a price reduction is needed. | Price/value mention rate in negative reviews; trial-to-full-size conversion; gross margin where available |
| 3 — Highlight hydration benefits | 45.34% of positive reviews mention hydration, and sampled positive comments describe hydrated, soft skin. | Test benefit-led content focusing on substantiated hydration benefits, realistic routines and product suitability. | Hydration-related positive-review mentions; product-page engagement; conversion where available |
| 4 — Demonstrate texture and application | Texture/application is mentioned in 35.24% of positive versus 10.76% of negative reviews. | Test short product-application demonstrations, texture descriptions, appropriate quantities and guidance for layering skincare. | Texture-related feedback and product-page engagement; returns related to product experience where available |
| 5 — Support appropriate product selection | 17.09% of negative reviews mention sensitivity, and some sampled reviews report adverse experiences. | Make accurate ingredient information and suitability guidance easy to find; monitor customer reports and escalate potential product-quality concerns through established safety processes. | Sensitivity-related customer feedback; customer support trends; quality-team review |
| 6 — Improve review-data coverage | Roughly 97.5% of the retained reviews relate to a single Tatcha Essence listing. | Expand the review sample across more products, brands and price bands before applying findings across the assortment; track review duplication and volume. | Coverage of selected products; review concentration; duplicate-record rate |

## Tableau dashboard

**Dashboard:** Beauty Product & Customer Insights on Sephora — Independent Analytics Case Study

**Interactive dashboard:** [View the Tableau Public dashboard](https://public.tableau.com/app/profile/mriga.khera/viz/BeautyProductCustomerInsightsonSephoraIndependentAnalyticsCaseStudy/Dashboard2)

Dashboard views:

- KPI overview (products, brands, review records and positive sentiment)
- Average customer loves by brand
- Average customer rating by brand
- Product price versus customer rating
- Customer sentiment distribution
- Customer feedback themes by sentiment

<!-- Optional: add a dashboard screenshot here after uploading it to the repository. -->

## Limitations and interpretation

- The product dataset includes only 15 selected listings; it is not a representative sample of Sephora's full assortment.
- Review matches were available for eight selected product IDs before removing one repeated variant set. The retained records are dominated by 2,477 reviews associated with Tatcha's Essence (approximately 97.5% of the sample).
- The review count refers to retained review records, not necessarily unique individual reviewers.
- Sentiment is derived from star ratings rather than a validated text-based sentiment model.
- Theme coding uses keywords and selected manual review samples. Keyword flags may miss context, negation, synonyms and overlaps. The mention rates are descriptive, not causal.
- Loves, ratings and reviews are engagement and perception indicators, not direct sales or revenue measures. No causal or commercial uplift is claimed, and proposed strategies have not been tested.
- Product and review observations are historical and may have changed since the dataset was collected.

## Conclusion

The project demonstrates an end-to-end marketing analytics workflow, from data extraction and duplicate investigation to dashboard development, customer feedback interpretation and business recommendations. Within the selected sample, hydration and application experience offer useful hypotheses for communicating product benefits, while perceived effectiveness and price/value warrant further investigation. Broader, more balanced product coverage and controlled testing are needed to validate these findings before wider commercial decisions.

## Attribution and disclaimer

Independent educational marketing analytics case study using historical data from Nady Inky's [Kaggle dataset](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews). The analysis, transformations, visualizations and recommendations are independently prepared. This project is not affiliated with, commissioned by, or endorsed by Sephora or the brands referenced. Brand names are used only to identify products and the subject of analysis.
