# Personal Budget & Cash Flow Analysis (Power BI)

Two-page Power BI dashboard analyzing 1,000 personal finance transactions for 2024.

## Dashboard preview
![Overview](screenshots/01_overview.png)
![Trends & Patterns](screenshots/02_trends_patterns.png)

## Key insights
- Savings rate is 53%: for every $1 earned, about $0.53 is left.
- Net cash flow peaks in March ($185K) and is lowest in January ($70K).
- Spending peaks on Friday daytime ($68K) and Thursday night ($67K); Thursday daytime is the quietest ($20K).
- Average daily spending is the same on weekdays and weekends (about $3.4K).

## What's inside
**Page 1: Overview.** Total income, expenses and net savings, income and expense by time of day, weekly expense change, transaction amount by store, average transaction by region.

**Page 2: Trends & Patterns.** Monthly income, expense and net cash flow, savings rate, weekday × time-of-day heatmap, average daily income and expense.

## Tools & skills
Power BI, DAX (time intelligence, calculated columns, dynamic measures), Power Query, data modeling (date table, star schema), interactive filters.

## Data
`data/personal_budget_data.csv`: 1,000 synthetic transactions (date, amount, category, store, region, payment type, time).
The data is synthetic, so some store and category combinations are not realistic.

## How to open
Download the `.pbix` file and open it in Power BI Desktop. If the data source path breaks, update it via Transform data → Data source settings.
