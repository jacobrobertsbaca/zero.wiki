# Categories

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

Each category has a **nominal** and an **actual** amount. The nominal amount is what you plan on contributing toward it over the course of the entire budget, whereas the actual amount is how much has actually been contributed to it.

## Periods

Every category defines a set of budget **periods**. Category amounts can be specified as recurring, defining regularly occurring expense periods over which the category is to be tracked. A monthly expense, for instance, will show how much has been spent in the current month, allowing more granular control over the budget.

Similar to categories, each period has a **nominal** amount, i.e. the amount that is planned to be contributed during that period. Each also has an **actual** amount, which is the amount that has actually been contributed during that period.

Consider a budget which runs from August 1st, 2023 to October 1st, 2023.

### No Recurrence

> "Spend $200 over the course of the budget"

This is the default way of specifying an amount.

Start      | End  | Amount
-----------|------|-------
8/1        | 10/1 | $200
**Amount** |      | **$200**

### Weekly

> "Spend $200 every Thursday"

Allows you to specify a recurring weekly amount for an expense.

Start      | End  | Amount
-----------|------|-------
8/1<sup>[[1]](#weekly1)</sup>    | 8/3  | $200
8/4        | 8/10 | $200
8/11       | 8/17 | $200
8/18       | 8/24 | $200
8/25       | 8/31 | $200
9/1        | 9/7  | $200
9/8        | 9/14 | $200
9/15       | 9/21 | $200
9/22<sup>[[2]](#weekly2)</sup>       | 9/28 | $200
**Amount** |      | **$1800**

<sup><a name="weekly1">[1]</a></sup> Notice that the first period is truncated to the beginning of the budget. Category periods cannot extend beyond the budget.

<sup><a name="weekly2">[2]</a></sup> Notice that there are three days remaining in the budget (9/29-10/1) for which there is no period. This is because the following Thursday (10/5) lies outside of the budget. 

### Monthly

> "Spend $200 on the 16th of every month"

Allows you to specify a recurring monthly amount for an expense.

Every period runs through the specified day of the month. If the specified day does not exist in the current month, uses the first available day that is closest to the specified one. For instance, if the 31st is specified, September 30th would be used.

Start      | End  | Amount
-----------|------|-------
8/1        | 8/16 | $200
8/17       | 9/16 | $200
**Amount** |      | **$400**

> 🌠 In the future, we can consider adding more flexibility over budget periods. Perhaps we can add additional types, such as daily and yearly expenses, or categories with fluctuating spending (e.g., select nominal amount on a week by week basis).-

> ❓ Should we have an option to specify what happens to the first and last periods? Right now the first period is truncated with the nominal value kept, and the last period is omitted if it is truncated. Perhaps you can specify via drop down to keep, omit, or prorate these truncated periods. 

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

The sum of nominal minus actual for the past periods is $-80. The present and future periods both have nominal values of $200, so we distribute this amount evenly to both of them, subtracting $40 from each to get the adjusted nominal amount. 

> ❓ Should we roll over surpluses/deficits from future periods? For instance, if a transaction causes incurs a deficit in a future period, should that deficit be rolled over so we spend less? If so, which periods do we roll over to? How do we ensure that the adjusted nominal amount does not vary as transactions are added to the current period? 