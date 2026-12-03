# DAX Measures & Model

Documentation of the data model, calculated columns and DAX measures used in the **Personal Budget & Cash Flow Analysis** dashboard.

## Data model

| Table | Type | Description |
|---|---|---|
| `person` | Fact table (CSV import) | 1,000 transactions: date, time, amount, category, store, region, payment type |
| `Date` | Calculated table | Calendar for 2024 with English month and weekday names |
| `Logics` | Measure table | Holds all DAX measures, grouped in folders: Income, Expense, Current |

**Relationship:** `Date[Date]` → `person[TransactionDate]` (one to many, single direction).

---

## Date table

```DAX
Date =
ADDCOLUMNS(
    CALENDAR(DATE(2024,1,1), DATE(2024,12,31)),
    "Month", FORMAT([Date], "MMM", "en-US"),
    "MonthNo", MONTH([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Weekday", FORMAT([Date], "ddd", "en-US"),
    "WeekdayNo", WEEKDAY([Date], 2),
    "DayType", IF(WEEKDAY([Date], 2) >= 6, "Weekend", "Weekday")
)
```

`Month` is sorted by `MonthNo`, `Weekday` is sorted by `WeekdayNo`.

---

## Calculated columns (table `person`)

**Time of Day**: groups transactions into four parts of the day.

```DAX
Time of Day =
VAR CurrentHour = HOUR('person'[Time])
RETURN
SWITCH(
    TRUE(),
    CurrentHour >= 6 && CurrentHour < 12, "Morning (06:00–12:00)",
    CurrentHour >= 12 && CurrentHour < 18, "Day (12:00–18:00)",
    CurrentHour >= 18 && CurrentHour < 24, " Evening (18:00–24:00)",
    "Night (00:00–06:00)"
)
```

**Time of Day Sort**: sort order for the column above (Morning → Night).

```DAX
Time of Day Sort =
VAR CurrentHour = HOUR('person'[Time])
RETURN
SWITCH(
    TRUE(),
    CurrentHour >= 6 && CurrentHour < 12, 1,
    CurrentHour >= 12 && CurrentHour < 18, 2,
    CurrentHour >= 18 && CurrentHour < 24, 3,
    4
)
```

**Month Name EN** and **Month Number**: month labels for visuals that use the fact table directly.

```DAX
Month Name EN = FORMAT('person'[TransactionDate], "MMMM", "en-US")

Month Number = MONTH('person'[TransactionDate])
```

---

## Core measures

```DAX
Total Income =
CALCULATE(
    SUM(person[TransactionAmount]),
    FILTER(person, person[TransactionCategory] = "income")
)

Total Expense =
CALCULATE(
    SUM(person[TransactionAmount]),
    FILTER(person, person[TransactionCategory] = "expense")
)

-- Income minus expense (shown as "Net Savings" / "Net cash flow" on the dashboard)
Net Cash Flow = [Total Income] - [Total Expense]

Current Balance = [Total Income] - [Total Expense]

-- Share of income that is left after expenses (53.35% for the full year)
Savings Rate = DIVIDE([Net Cash Flow], [Total Income])

Transactions Count = COUNTROWS(person)
```

## Averages

```DAX
Avg Income per Txn =
CALCULATE(AVERAGE(person[TransactionAmount]), person[TransactionCategory] = "Income")

Avg Expense per Txn =
CALCULATE(AVERAGE(person[TransactionAmount]), person[TransactionCategory] = "Expense")

-- Total divided by the number of calendar days in the selected period
Avg Daily Income  = DIVIDE([Total Income],  DISTINCTCOUNT('Date'[Date]))

Avg Daily Expense = DIVIDE([Total Expense], DISTINCTCOUNT('Date'[Date]))
```

## Time intelligence

```DAX
-- Running total of net cash flow since the start of the year
Cumulative Net = CALCULATE([Net Cash Flow], DATESYTD('Date'[Date]))
```

---

## Week-over-week (WoW) measures

These compare the **last 7 days** of the current filter context with the **7 days before them**.
In the "% WoW expense by Month" waterfall, each month is compared on its own: the last 7 days of the month against the 7 days before.

```DAX
% WoW Income =
VAR max_date = MAX(person[TransactionDate])  -- last date in the current context
VAR last_7_days_income =
    CALCULATE([Total Income], DATESINPERIOD(person[TransactionDate], max_date, -7, DAY))      -- last 7 days
VAR prev_7_days_income =
    CALCULATE([Total Income], DATESINPERIOD(person[TransactionDate], max_date - 7, -7, DAY))  -- the 7 days before
RETURN
DIVIDE(last_7_days_income - prev_7_days_income, prev_7_days_income)

% WoW expense =
VAR max_date = MAX(person[TransactionDate])
VAR last_7_days_expense =
    CALCULATE([Total Expense], DATESINPERIOD(person[TransactionDate], max_date, -7, DAY))
VAR prev_7_days_expense =
    CALCULATE([Total Expense], DATESINPERIOD(person[TransactionDate], max_date - 7, -7, DAY))
RETURN
DIVIDE(last_7_days_expense - prev_7_days_expense, prev_7_days_expense)

% WoW Current =
VAR max_date = MAX(person[TransactionDate])
VAR last_7_days_current =
    CALCULATE([Current Balance], DATESINPERIOD(person[TransactionDate], max_date, -7, DAY))
VAR prev_7_days_current =
    CALCULATE([Current Balance], DATESINPERIOD(person[TransactionDate], max_date - 7, -7, DAY))
RETURN
DIVIDE(last_7_days_current - prev_7_days_current, prev_7_days_current)
```

### Dynamic KPI text (arrow + label)

```DAX
%WoW Income Text =
SWITCH(TRUE(),
    [% WoW Income] > 0,  FORMAT([% WoW Income], "0.00%") & " ▲ " & "vs last 7 days",
    [% WoW Income] <= 0, FORMAT([% WoW Income], "0.00%") & " ▼ " & "vs last 7 days"
)

%WoW expense Text =
SWITCH(TRUE(),
    [% WoW expense] > 0,  FORMAT([% WoW expense], "0.00%") & " ▲ " & "vs last 7 days",
    [% WoW expense] <= 0, FORMAT([% WoW expense], "0.00%") & " ▼ " & "vs last 7 days"
)

%WoW current Text =
SWITCH(TRUE(),
    [% WoW Current] > 0,  FORMAT([% WoW Current], "0.00%") & " ▲ " & "vs last 7 days",
    [% WoW Current] <= 0, FORMAT([% WoW Current], "0.00%") & " ▼ " & "vs last 7 days"
)
```

### Conditional colors

Green means "good", red means "bad". For expenses the logic is reversed: an increase is red.

```DAX
%WoW Income Color =
SWITCH(TRUE(),
    [% WoW Income] > 0, "#1AAB40",
    [% WoW Income] < 0, "#E03B3B",
    "#666666"
)

%WoW Expense Color =
SWITCH(TRUE(),
    [% WoW expense] > 0, "#E03B3B",
    [% WoW expense] < 0, "#1AAB40",
    "#666666"
)

%WoW Current Color =
SWITCH(TRUE(),
    [% WoW Current] > 0, "#1AAB40",
    [% WoW Current] < 0, "#E03B3B",
    "#666666"
)
```
