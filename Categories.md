# Categories

Every budget is comprised of categories. A category represents a single goal to be achieved over the course of the budget ("invest $1000", "spend $200 on food", etc.).

## Details

Every category has

- A unique name
- An optional description
- A type
- An amount

### Type

A category is of one of four types: income, investment, expense, or savings. Income represents cash flow into the budget, while the other three types represent cash flow out of the budget.

### Amount

Every category has a dollar amount indicating the total amount to be contributed to it over the course of the budget. This amount can be specified in multiple ways.

## Periods

Category amounts can be specified according to a recurrence, defining regularly occurring expense periods over which the category is to be tracked. As an example, consider a budget which runs from August 1st, 2023 to October 1st, 2023.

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