Before we go attempting to design the system, it would be good to clarify the operations we need to support in this program:

## Required Operations

1. View Party Balance
1. View Household Balance
1. Add/Remove/Edit Expense
  1. Edit Expense Split
1. Contribute Money as Party
1. Add/Remove/Edit Parties
1. Add/Remove/Edit Households

## Definitions

* **Household** - A single residence of one or more parties.  Households receive bills, which are paid for collectively by the parties in that household.
* **Party** - A single paying entity in a household, typically a single person, but may also be a family whose income and expenses are considered collectively.
* **Expense** - Any expense applied to the household.  This typically takes the form of a utility bill or other household-wide expense.  Each expense will have a defined split between the parties of the household, either a static percentage or a procedure of calculation.
