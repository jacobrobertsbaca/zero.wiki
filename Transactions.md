Transactions represent cash flow into or out of a [budget](Budgets). In zero, you'll log a transaction for all income and purchases you make so that all of your cash flow is accounted for. 

Since every transaction is logged, it is **critical** that it take as little time and as few taps for you to add a new transaction.

## Details

Every transaction has

- An amount
- A budget
- A category belonging to that budget
- A date
- An optional name
- An optional note

### Amount

The amount of the transaction is how much was contributed toward this category. The meaning of this value differs depending on the type of the category:

- **Income**: Positive values represent income made. Negative values represent income lost.
- **Expense, Investment, and Savings**: Positive values represent income lost. Negative values represent income gained.

### Budget and Category

Every transaction is associated with one budget and one category within that budget. The budget defaults to the first budget found which overlaps with today's date.

> ❓ Should you be able to add an uncategorized transaction to a budget? In this case, the transaction would contribute to/draw from leftovers.

### Date

This is the date the transaction was **made**. Even when purchasing an item for later, such as a plane ticket several months in advance, this date should still reflect when the money actually left your bank account. This defaults to today's date.

Any date can be selected, even those that fall outside of the selected budget. For example, if I buy a plane ticket now but know it will correspond to a later budget (e.g. next month's budget), I can categorize it as such. What's important is that the transaction is logged *somewhere*, not that it must correspond exactly to the dates included in the budget.

As a corollary to this, even future dates can be chosen. If I know I will spend money in two weeks, I can make a future transaction to plan for my expenses. This could eventually allow [category rollovers](Categories#rollovers) to account for that expense and adjust spending goals accordingly. Note that this is only for planned spending: if I buy something today that is meant for later, the transaction should have today's date, not a later one. 

> 🌠 We can have notifications for future expenses. Once the date of a future expense arrives, we ask you whether or not the listed value was correct. This could help prevent you from forgetting about future expenses, especially if the initial value was only an approximation of what will be spent. 

### Name and Note

These are for logging purposes, and only if you want to include them. The name is a short title, whereas the note is a longer form description of the transaction where any additional info/reminders/context can be written.