# Online Store Sales Analytics

Sales analysis of an online furniture store (Nov 2020 - Jan 2021) with Python, SQL (BigQuery) and Tableau: geography, categories, traffic, users, trends and statistical tests.

[Open the notebook in Colab](https://colab.research.google.com/drive/1OANB_4gO-ll_WkrTNZaYcHhHNnmGIOVu?usp=sharing)

Tableau dashboards: [Sales overview](https://public.tableau.com/app/profile/kateryna.ilchenko/viz/OnlinestoreSalesoverview/Salesoverview) · [Traffic and accounts](https://public.tableau.com/app/profile/kateryna.ilchenko/viz/OnlinestoreTrafficandaccounts/Dashboard2)

## Tools

Python, pandas, matplotlib, seaborn, SciPy, SQL (Google BigQuery), Tableau Public, Google Colab.

## Data

349,545 sessions, 27,945 accounts, 33,538 orders, 550 products in 14 categories, 107 countries. One row = one session, with device, traffic source, account and order data.

## Analysis

- Sales by continent, country, category, device and traffic source.
- Registered users: email verification, newsletter, sales behavior.
- Sales trends over time by continent, channel and device.
- Correlations (Spearman) and group tests: Mann-Whitney, Kruskal-Wallis, z-test, t-test.

## Key findings

- **Totals:** revenue 31.97 mln, conversion to order 9.6%, registration rate 8.0%.
- **Traffic drives revenue:** daily sessions and revenue correlate strongly (r = 0.90). Conversion stays at 8.8-9.8% in all channels and devices.
- **Organic Search** is the strongest channel: 34.2% of revenue.
- **Categories:** Sofas & armchairs, Chairs and Beds give 60.9% of revenue.
- **US market:** the United States gives 43.6% of revenue and 44.3% of accounts.
- **Holidays:** the 7-day average grows from about 290k in mid-November to about 510k in mid-December.
- **Weekdays:** median daily revenue is 384,615 on weekdays and 271,602 on weekends (p < 0.0001).
- **Registered users** buy the same per session as unregistered users (p = 0.074).
