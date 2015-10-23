# Previous Design
There may be a few changes, but I expect the design of this software is going to follow the same path as what I have been using with the budgeting software Buddi, where several accounts are used to track the flow of money and balances.  For a 2-person household of Mary and Joseph:

* Household Account
  * Tracks the expenses for the entire household, regardless of who is living there.
  * The balance of this account is generally maintained at $0.00.  We’ll see how this is done in a bit.
* Mary’s Account
  * Tracks what Mary has paid to the Household Account.
  * Tracks Mary’s share of the expenses.
  * Tracks what other people (Joseph) should pay to Mary to reimburse her for contributions she made to the Household Account.
  * The balance of this account is generally maintained at $0.00.  We’ll see how this is done in a bit.
* Joseph’s Account
  * Tracks what Joseph has paid to the Household Account.
  * Tracks Joseph’s share of the expenses.
  * Tracks what other people (Mary) should pay to Joseph to reimburse him for contributions he made to the Household Account.
  * The balance of this account is generally maintained at $0.00.  We’ll see how this is done in a bit.
* Mary→Joseph Account
  * Tracks the flow of money from Mary to Joseph.  When Joseph pays a bill, Mary’s share of that bill will be taken from this account.
  * If the balance of the account is negative, Mary owes Joseph money.  If the balance is positive (pretty much never), Joseph owes Mary money.
* Joseph→Mary Account
  * Tracks the flow of money from Joseph to Mary.  When Mary pays a bill, Joseph’s share of that bill will be taken from this account.
  * If the balance of the account is negative, Joseph owes Mary money.  If the balance is positive (pretty much never), Mary owes Joseph money.

In addition, we have 3 sources of income which will be used to put money into the system.

* Mary’s Income
* Joseph’s Income
* Mutual Deficit

I’m starting to see this could be simplified a bit, but let me conclude this section with an example.

1. The household receives an electric bill for $200.
2. The Household Account pays the bill:
  1. Household Account = -$200
3. Mary pays the bill:
  1. Household Account = $0
  2. Mary’s Account = -$200
4. Mary and Joseph previously agreed that the electric bill would be split 50/50.  Therefore, Mary’s account will receive two transactions:
  1. +$100 to Mary’s Account from Mary’s Income
  2. +$100 to Mary’s Account from Joseph→Mary Account
  3. Household Account = $0
  4. Mary’s Account = $0
  5. Joseph→Mary Account = -$100
  6. Joseph’s Account = $0
5. Joseph now owes Mary $100.
6. When Joseph gets around to paying it:
  1. +$100 to Joseph→Mary Account from Joseph’s Income
  2. Household Account = $0
  3. Mary’s Account = $0
  4. Joseph→Mary Account = $0
  5. Joseph’s Account = $0
  6. Mary→Joseph Account = $0
7. …And all is right with the world.

This process continues.  As people pay bills, their share is taken from their income and the individuals are charged their shares from the flow accounts.  The $0 balances work nicely as math checks; if after punching in a transaction the balances aren’t $0, it is quite easy to find and resolve the error.

A unique situation is when both flow accounts—the Joseph→Mary Account and the Mary→Joseph Account—are at a negative balance, we encounter a “Mutual Deficit” situation.  Both parties owe each other money.  Therefore, rather than requiring a redundant transfer of money, we simply pull the smaller of the two debts from the “Mutual Deficit” income source and add that money to both flow accounts.

For example:

1. Mary owes Joseph $12 and Joseph owes Mary $22:
  1. Mary→Joseph Account = -$12
  2. Joseph→Mary Account = -$22
2. Both accounts will get +$12 from Mutual Deficit:
  1. +$12 to Mary→Joseph Account from Mutual Deficit
  2. +$12 to Joseph→Mary Account from Mutual Deficit
  3. Mary→Joseph Account = $0
  4. Joseph→Mary Account = -$10
3. Mary owes Joseph nothing, while Joseph owes Mary $10.

## Pros
* It works!
* Can be implemented in standard budgeting software.
* Accommodates different bills being paid by different people.
* Accommodates varying splits.  For example, if there were 3 parties and 2 parties bought pizza one night, they could log the pizza as an expense and split it with only the 2 parties that ate.

## Cons
* Flow of money is convoluted.
* The number of flow accounts needed increases exponentially, N * (N – 1), with the number of parties, N, because you need a flow account from each party to every other party.
* Prone to human error.  For example, a human user might accidentally charge the wrong flow account for an expense and there is no checking system for revealing that error.

## Ideas for Improvement
