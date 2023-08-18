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

This allows us to specify a weekly amount for an expense.

