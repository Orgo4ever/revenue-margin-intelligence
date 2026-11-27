# Revenue & Margin Intelligence

Finance and commercial teams need to understand why revenue misses budget and which products contribute most to profit. I built two Power BI reports using historical Microsoft AdventureWorksDW sample data.

## Financial performance

| Metric | Result |
|---|---:|
| Actual revenue | $16,882,125 |
| Budgeted revenue | $18,658,200 |
| Budget variance | -$1,776,075 |
| Variance | -9.52% |

Approximately 97% of the shortfall was concentrated in Trade Sales. I would begin with that account and investigate volume, pricing and product mix rather than treating the variance as a general business-wide issue.

![Financial performance](Images/financial-performance-dashboard.png)

## Revenue and profitability

The separate sales analysis covered 29.31M in sales and 12.06M in gross profit, with a 41.13% gross margin. Product-level reporting helps distinguish high-volume products from those contributing the most profit.

![Revenue and profitability](Images/revenue-profitability-dashboard.png)

## Approach

I modeled nine prepared financial and sales tables, built DAX measures, configured date, account and product filters, and checked currency consistency, financial sign conventions and actual/budget date alignment.

[Download the Power BI report](Power%20BI/Revenue_Margin_Intelligence.pbix) | [Prepared tables](Data/PowerBI_star)

Open the report in Power BI Desktop to inspect the model, measures and interactive pages.

## Scope

The USD budget comparison covers selected matched dates in 2010 and 2011. The separate single-currency sales report covers 2011 to 2013; January 2014 is excluded pending completeness checks. The two reporting scopes are not reconciled. Gross profit excludes other operating expenses. The complete upstream preparation workflow is not published.

This is a sample-data exercise, not an analysis commissioned by a company. The findings identify investigation priorities, not measured savings or proven causes.
