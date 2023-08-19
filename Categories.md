Every [budget](Budgets) is comprised of categories. A category represents a single goal to be achieved over the course of the budget ("invest $1000", "spend $200 on food", etc.).

## Details

Every category has

- A unique name
- A type
- An amount

### Type

A category is of one of four types: income, investment, expense, or savings. Income represents cash flow into the budget, while the other three types represent cash flow out of the budget.

### Amount

Every category has a dollar amount indicating the total amount to be contributed to it over the course of the budget. This amount can be specified in multiple ways.

Each category has a **nominal** and an **actual** amount. The nominal amount is what you plan on contributing toward it over the course of the entire budget, whereas the actual amount is how much has actually been contributed to it. The nominal amount is configured for the category and does not depend on what transactions have been made, while the actual amount is the sum of all transactions made toward this category.

## Periods

Every category defines a set of budget **periods**. Category amounts can be specified as recurring, defining regularly occurring expense periods over which the category is to be tracked. A monthly expense, for instance, will show how much has been spent in the current month, allowing more granular control over the budget.

Every period has a start and end date (inclusive). Periods cannot overlap one another, and the span of all periods must cover the entire duration of the budget.

Similar to categories, each period has a **nominal** amount, i.e. the amount that is planned to be contributed during that period. Each also has an **actual** amount, which is the amount that has actually been contributed during that period.

### Recurrence Types

Consider a budget which runs from August 1st, 2023 to October 1st, 2023.

#### No Recurrence

> "Spend $200 over the course of the budget"

This is the default way of specifying an amount.

Start      | End  | Nominal Amount
-----------|------|-------
8/1        | 10/1 | $200
**Amount** |      | **$200**

#### Weekly

> "Spend $200 every Thursday"

Allows you to specify a recurring weekly amount for an expense.

Start      | End  | Nominal Amount
-----------|------|-------
8/1<sup>[[1]](#weekly1)</sup>    | 8/3  | $200
8/4        | 8/10 | $200
8/11       | 8/17 | $200
8/18       | 8/24 | $200
8/25       | 8/31 | $200
9/1        | 9/7  | $200
9/8        | 9/14 | $200
9/15       | 9/21 | $200
9/22       | 9/28 | $200
9/29<sup>[[2]](#weekly2)</sup>       | 10/1 |  $0
**Amount** |      | **$1800**

<sup><a name="weekly1">[1]</a></sup> Notice that the first and last periods are truncated to the beginning and end of the budget. Category periods cannot extend beyond the budget.

<sup><a name="weekly2">[2]</a></sup> Notice that the final period has a nominal amount of $0. This is because the following Thursday (10/5), which would have been a part of this period, lies outside of the budget. See [Truncated Periods](#truncated-periods) below for how this behaviour can be configured.

#### Monthly

> "Spend $200 on the 16th of every month"

Allows you to specify a recurring monthly amount for an expense.

Every period runs through the specified day of the month. If the specified day does not exist in the current month, uses the first available day that is closest to the specified one. For instance, if the 31st is specified, September 30th would be used.

Start      | End  | Nominal Amount
-----------|------|-------
8/1        | 8/16 | $200
8/17       | 9/16 | $200
9/17       | 10/1 | $0
**Amount** |      | **$400**

> 🌠 In the future, we can consider adding more flexibility over budget periods. Perhaps we can add additional types, such as daily and yearly expenses, or categories with fluctuating spending (e.g., select nominal amount on a week by week basis).

### Truncated Periods

It is somewhat unclear what nominal amount to assign to truncated budget periods. For instance, consider the weekly recurrence in the previous section. If this category represents an expense that is *due* each Thursday (e.g. I have a recurring subscription due every week on Thursday), then it makes sense that we omit payment for the final period since the last Thursday lies outside of the budget. On the other hand, if this category represents a weekly spending goal (e.g. I want to spend $200 each week on groceries), it would make more sense to prorate this period's nominal value according to the number of days actually in this period. 

To handle such situations, truncated periods can be further specified with three options.

#### Omit

This option omits the nominal amount. In the weekly budget above, the final period would be:

Start      | End  | Nominal Amount
-----------|------|-------
9/29       | 10/1 |  $0

#### Split

This option prorates the nominal amount according to the number of days in the truncated period divided by the number of days that would be in the period if it hadn't been truncated. In the weekly budget above, the final period would be:

Start      | End  | Nominal Amount
-----------|------|-------
9/29       | 10/1 |  $85.71 = (3/7) × $200

#### Keep

This options keeps the nominal amount unchanged. In the weekly budget above, the final period would be:

Start      | End  | Nominal Amount
-----------|------|-------
9/29       | 10/1 |  $200

## Rollovers

Money unspent in prior periods can be rolled over to future periods. This is known as rolling over **surpluses**. Similarly, overspending in a past period can roll over to future periods to reduce spending. This is known as rolling over **deficits**. You can choose whether to roll over surpluses, deficits, or both on a per-category basis.

To roll over surpluses, we sum up the difference in nominal and actual amounts for every **past** period (i.e. every period up to, but not including, the current one). Then, (and depending upon the settings for the category), we redistribute this sum in proportion to the nominal amounts of all present and future periods. 

For instance, consider the following periods 

Start      | End  | Nominal | Actual | Nominal Adjusted
-----------|------|---------|--------|-----------------
8/1        | 8/3  | $200    | $250   | -
8/4        | 8/10 | $200    | $230   | -
8/11 **(current)**      | 8/17 | $200    | $20 | $160
8/18       | 8/24 | $200    | $0     | $160

The sum of nominal minus actual for the past periods is -$80. The present and future periods both have nominal values of $200, so we distribute this amount evenly to both of them, subtracting $40 from each to get the adjusted nominal amount. 

> ❓ Should we roll over surpluses/deficits from future periods? For instance, if a transaction incurs a deficit in a future period, should that deficit be rolled over so we spend less? If so, which periods do we roll over to? How do we ensure that the adjusted nominal amount does not vary as transactions are added to the current period? 