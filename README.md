# E-commerce Sales & User Behaviour Analysis (BigQuery SQL, Python & Tableau)

**Stack:** Google BigQuery SQL · Python (pandas, NumPy, Matplotlib, Seaborn) · SciPy · statsmodels · Tableau Public

## 1. Business Problem & Objective
Where does revenue come from, and which user behaviours actually relate to revenue?

The dataset is treated as an online furniture retailer. The project follows the full analyst workflow: SQL extraction, Python exploration, statistical testing and a Tableau Public dashboard for stakeholders.

**Business questions:**
1. Which continents, countries, devices and traffic channels generate most revenue, and how concentrated is it?
2. Do registered users differ from non-registered users in daily revenue contribution?
3. Among registered users, does email verification or unsubscription relate to spend?
4. Is daily session count strong enough to serve as a leading indicator of daily revenue?
5. Does the share of organic traffic differ between Europe and the Americas?

## 2. Dataset & Scope
- **Source:** BigQuery training dataset `data-analytics-mate.DA` (tables: `session`, `session_params`, `order`, `product`, `account`, `account_session`).
- **Size after SQL join:** ~`349,545` session-level rows, `18` columns.
- **Period:** `2020-11-01` to `2021-01-31` (`88` distinct sale-active days).
- **Grain:** `1` row = `1` session, with optional product, order and account attributes.
- **Key fields:** `order_date`, `ga_session_id`, `continent`, `country`, `device`, `channel`, `traffic_source`, `category`, `price`, `registered_user_id`, `email_confirmed`, `unsubscribed`.

The notebook loads data directly from BigQuery via `pandas-gbq`; raw data is not stored in the repository.

## 3. Methodology
1. **SQL:** one flat, analysis-ready table built by joining six BigQuery tables.
2. **Data quality:** schema, column types and null shares checked; columns with more than 30% missing values flagged.
3. **Revenue scope:** revenue analyses restricted to rows where `price` is not null (actual order lines).
4. **Breakdowns:** revenue and sessions by continent, country, category, device, channel and traffic source.
5. **Time series:** daily sales and daily sessions; Pearson and Spearman correlation.
6. **Statistical testing:** Shapiro-Wilk for normality; Mann-Whitney U and Kruskal-Wallis where normality cannot be assumed; chi-square and a two-proportion z-test (`statsmodels`) for the organic-share comparison.
7. **BI:** aggregated data published as a Tableau Public dashboard.

## 4. Key Findings
All numbers come directly from the notebook outputs.

| Dimension | Result |
| :--- | :--- |
| Sales by continent | Americas ~17.7M · Asia ~7.6M · Europe ~5.9M |
| Top countries by sales | United States ~13.9M · India ~2.8M |
| Revenue by device | Desktop 59.0% · Mobile 38.7% · Tablet 2.3% |
| Revenue by channel | Organic Search 35.8% · Paid Search 26.6% · Direct 23.4% · Social Search 7.9% |
| Registered users | 71.7% verified email · 16.9% unsubscribed |

- **Revenue is concentrated in the Americas:** the United States alone contributes ~13.9M, roughly 5x the next country (India, ~2.8M).
- **Desktop still dominates revenue (59.0%)**, despite the common assumption that mobile leads.
- **Organic Search is the largest revenue channel (35.8%).**
- **Unsubscribing is not a revenue red flag:** median spend is 450 for unsubscribed users vs. 395 for subscribed users, but Mann-Whitney U gives p = 0.168, which is not significant.
- **Sessions and revenue move together:** daily sessions and daily revenue show a positive, statistically significant correlation (Pearson and Spearman), so session volume can serve as a leading indicator.
- **Top-5 countries by registered users:** United States (12,384), India (2,687), Canada (2,067), United Kingdom (859), France (553).

Non-significant results are kept in the notebook, because a negative result is still useful to stakeholders.

**Dashboard:** [View on Tableau Public](https://public.tableau.com/shared/4435X9XPB?:display_count=n&:origin=viz_share_link)

## 5. Recommendations & Business Impact
- **Prioritise the US market and desktop experience**, which drive the largest revenue shares.
- **Protect Organic Search** (SEO and content) as the leading revenue channel.
- **Do not treat unsubscription as a churn signal on its own**: the spend difference is not significant.
- **Use daily sessions as an early revenue indicator** in operational reporting.

## 6. Caveats & Limitations
- **Training dataset:** interpret relative patterns and workflow, not absolute business magnitudes.
- **Short, seasonal window:** ~3 months overlapping Black Friday and the winter holidays.
- **Missing values:** about one-third of rows have no `language`, and many sessions have no `registered_user_id`, which limits user-level analysis.
- **Attribution labels:** `Undefined`, `(none)`, `<Other>` and `(data deleted)` values in `channel` / `traffic_source` are kept as-is.
- **Access:** re-running requires BigQuery credentials; all outputs are committed in the notebook.

## 7. Repository Structure
- `notebooks/ecommerce_user_behaviour_analysis.ipynb`: SQL extraction, analysis and statistical tests (outputs committed).
- `PROJECT_SUMMARY.md`: short project summary.
- `requirements.txt`: Python dependencies.

## 8. How to Run
1. Open the notebook in Google Colab or Jupyter.
2. Install dependencies: `pip install -r requirements.txt`.
3. Authenticate with Google Cloud (`gcloud auth application-default login`) and make sure the BigQuery dataset is accessible.
4. Run all cells top to bottom, or just read the committed outputs.

## Author
**Andrii Chaplynskyi**, Data Analyst · [GitHub](https://github.com/andrii-chaplynskyi) · [LinkedIn](https://www.linkedin.com/in/andrii-chaplynskyi)
