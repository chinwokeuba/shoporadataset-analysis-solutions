# Shopora E-Commerce Performance Analytics

**Where is a fast-growing online retailer losing its profit, and what should it fix?**

An end-to-end data analysis of 15,000 orders (Jan 2024 to Dec 2025): data cleaning, profit modelling, six business questions answered with charts, an Excel dashboard and a presentation for the leadership team.

## The business problem

Shopora sells everyday products across ten categories and five UK regions. Sales are growing every year, but the company keeps less and less of the money it makes. Discounts, returns and late deliveries were suspected, but nobody had measured them. My role: analyse the data, find where the money is lost, and recommend what to do.

## Headline results

| Metric | Result |
|---|---|
| Net revenue | **£1.20M** (+8.2% in 2025) |
| Profit | **£316k** (26.5% margin) |
| Profit after returns | **£209k** (17.5% margin) |
| Discounts given away | **£132.8k**, equal to 42% of profit |
| Refunded on returns | **£107k**, equal to 34% of profit |
| Deliveries that arrive late | **39%** (68% in Central, 55% in East) |

## The six questions and what I found

| # | Question | Finding |
|---|---|---|
| 1 | Which categories earn the most revenue and profit? | Electronics sells the most (33% of revenue, 20% margin); Fashion earns the most profit. Grocery has a 7% margin. |
| 2 | What is seasonal and what is real growth? | Nov-Dec is the peak and brings 28% of revenue but 25% of profit. Growth is real: revenue +8.2%, profit +12.1%. |
| 3 | Is discounting working? | No. Discounts up to 20% lift volume by about 0%; lines discounted 31%+ lose money. |
| 4 | What do returns cost and where? | £107k. Fashion (21% return rate) and Electronics drive 72% of refunds; 79% of refund value comes from fixable causes. |
| 5 | Is the delivery promise kept, and does it matter? | 61% on time. Lateness is concentrated in Central and East, and late orders are returned more (7.5% to 10.7%). |
| 6 | Does late delivery change customer behaviour? | It raises returns, but customers reorder at the same rate (49.0% vs 48.7% within 90 days). |

## Recommendations

1. Cap discounts at 20%, set a margin floor and stop discounting Grocery.
2. Cut Fashion and Electronics returns (sizing guides, packaging and supplier quality).
3. Fix carrier and dispatch performance in Central and East.
4. Measure category managers on profit, not sales.
5. Run a controlled discount test before the next Nov-Dec rush.

## How I did it

**1. Data cleaning (Excel Power Query)**
- Removed duplicates: 42 orders, 118 order lines, 15 customers and 5 products.
- Standardised statuses, payment methods, customer segments, regions, categories and return reasons, including hidden placeholders such as `N/A` and `None`.
- Found and repaired **day/month swapped dates**: 70 order dates and 154 delivery dates (19 impossible delivery dates were blanked), by checking each date against the promised delivery window.
- Fixed 127 discounts stored as whole numbers, 9 prices entered 10 times too high, and flagged 36 impossible quantities.

**2. Modelling**
- Merged four tables (orders, order items, customers, products) into one analysis table, plus a separate order-level table so delivery metrics are not counted once per item.
- Built calculated columns: net revenue, product cost, profit, refunded revenue, profit after returns, days late and discount bands.

**3. Analysis and dashboard (Excel)**
- PivotTables and charts for every business question, assembled into a two-page dashboard.

**4. Presentation (PowerPoint)**
- One slide per question with the chart, insights and recommendations.

## Assumptions

- Cancelled orders and impossible quantities are excluded from sales.
- 441 blank "returned" flags are treated as not returned.
- Refunds are full and returned goods are not resold (if they can be resold, the cost of returns falls from about £107k to about £32k).
- 6 missing product costs are estimated from their category's cost-to-price ratio.
- Shipping fees are excluded from profit (they appear to be charged to customers).
- The delivery and discount findings show associations, not proven cause and effect.

## Repository contents

| File | Description |
|---|---|
| `Shopora_Dataset-Project.xlsx` | Cleaned dataset, pivot tables, charts and dashboards |
| `Shopora_PowerPoint.pptx` | Final presentation for leadership |

## Tools and skills

Excel (Power Query, PivotTables, calculated fields, dashboards) · PowerPoint · data cleaning and validation · KPI design · business storytelling

## About me

**Chinwoke Uba** | Data Analyst
[LinkedIn](https://linkedin.com/in/chinwoke-promise-uba) · [GitHub](https://github.com/chinwokeuba)
