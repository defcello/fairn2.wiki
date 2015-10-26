

# TL;DR

The new system design is going to employ `N + 1` accounts, where `N` is the number of paying parties.  Ultimately, Fair'n<sup>2</sup> is a ledger system tracking money between the following accounts:

1. Expense accounts (places where money goes away forever)
1. The household cash account (community pool of money)
  1. Money is withdrawn from the household cash account to pay expenses.
1. Individual party cash accounts (typically each paying entity involved in the household)
  1. Money is withdrawn from party cash accounts to give the household cash account enough money to pay expenses.  How expenses get split between parties is determined on a per expense basis, though usually handled by default rules for certain expense types (e.g. electric bill, water bill, food, etc.).
  1. Parties include 0 to many residents.  Most parties will consist of 1 resident each (the resident is also the paying party) but can be 2 or more residents for families.  I can't really think of a good scenario for a 0-resident party other than maybe a landlord.
1. Individual party income sources (for now just a single cash source, but maybe in a full site scenario we could integrate bank accounts, credit cards, and Bitcoin).
  1. Income sources are used to replenish party cash accounts.
  1. In rare cases, the household account might have an income source (e.g. solar panels or other shared resource).  I don't plan on supporting this scenario right now.

# For the cool readers

Reflecting on the old design, let's now work out the new design.

Recall the ideal logic we're trying to use:

1. Household Account gets charged for $20.
1. Mary gets charged for $10; Joseph gets charged for $10.
1. Mary pays $5; Joseph pays $15.
1. Mary owes Joseph $5.

The key step we need to fix is "Mary owes Joseph $5".  There is a LOT of complexity that comes from implementing that.  Let's consider creating flow accounts from individuals to the Household Account:

1. Household Account gets charged for $20:
  1. Household Account = -$20
  1. Mary->Household = $0
  1. Joseph->Household = $0
1. Mary gets charged for $10; Joseph gets charged for $10:
  1. Household Account = $0
  1. Mary->Household = -$10
  1. Joseph->Household = -$10
1. Mary pays $5; Joseph pays $15:
  1. Household Account = $0
  1. Mary->Household = -$5
  1. Joseph->Household = +$5
1. Mary owes Household $5; Household owes Joseph $5.
1. Mary pays Household $5:
  1. Household Account = $0
  1. Mary->Household = $0
  1. Joseph->Household = +$5
1. Joseph sees the positive Household balance and withdraws his $5 overpay from the coffers.
  1. Household Account = $0
  1. Mary->Household = $0
  1. Joseph->Household = $0

MUCH BETTER!  The number of accounts is now `N + 1` where `N` is the number of parties in the house.  We eliminate individual accounts as well as flow accounts between parties.  The odd part is figuring out when Joseph can cash out his $5 surplus from the coffers and where that money ultimately comes from.

1. Mary and Joseph have been charged for $10 each, the Household Account is at $0.
1. Mary pays $5 and Joseph pays $15 and that money goes to the pizzeria.  Not returnable!
1. Mary pays another $5 to pay off her deficit and return the "Mary->Household" balance to $0.  Realistically, this $5 goes into the household coffers such that the coffers have a $5 surplus.
1. Joseph can then pull his $5 overpay out of his "Joseph->Household" account, which in reality will be Joseph taking the $5 most recently paid by Mary.

If we think of the household coffers as the sum of all the account balances, it works, as Joseph may not withdraw his $5 overpay until the sum of all accounts is >$5.  In a budgeting program, this sum could be captured by nesting the "Household Account", "Mary->Household", and "Joseph->Household" accounts inside of a single "Coffers" account.  Alternatively, the household coffers could be represented by an actual bank account.

Okay!  This is looking really good!  Let's check how this works with a mutual deficit scenario.  Let's say Joseph bought $20 in pizza and Mary later bought $20 in beer:

1. Household Account gets charged for $20 of pizza:
  1. Household Account = -$20
  1. Mary->Household = $0
  1. Joseph->Household = $0
1. Mary gets charged for $10; Joseph gets charged for $10.
  1. Household Account = $0
  1. Mary->Household = -$10
  1. Joseph->Household = -$10
1. Mary pays $0; Joseph pays $20.
  1. Household Account = $0
  1. Mary->Household = -$10
  1. Joseph->Household = +$10
1. Mary owes Household $10; Household owes Joseph $10.
1. Household Account gets charged for $20 of beer:
  1. Household Account = -$20
  1. Mary->Household = -$10
  1. Joseph->Household = +$10
1. Mary gets charged for $10; Joseph gets charged for $10.
  1. Household Account = $0
  1. Mary->Household = -$20
  1. Joseph->Household = $0
1. Mary pays $20; Joseph pays $0.
  1. Household Account = $0
  1. Mary->Household = $0
  1. Joseph->Household = $0

SO MUCH BETTER!!!!  And scalable, too!  Let's say the household has 4 parties: Mary, Joseph, John, and Ezra.  The household receives a $200 electric bill that Mary pays for.  Previously, the 4 of them agreed to split the electric bill an even 4 ways:

1. Household Account gets charged for $200 of electricity:
  1. Household Account = -$200
  1. Mary->Household = $0
  1. Joseph->Household = $0
  1. John->Household = $0
  1. Ezra->Household = $0
1. Each person gets charged $50 for electricity.
  1. Household Account = $0
  1. Mary->Household = -$50
  1. Joseph->Household = -$50
  1. John->Household = -$50
  1. Ezra->Household = -$50
1. Mary pays $200.
  1. Household Account = $0
  1. Mary->Household = +$150
  1. Joseph->Household = -$50
  1. John->Household = -$50
  1. Ezra->Household = -$50
1. Joseph, John, and Ezra all owe the Household $50; Mary has overpaid $150 but can't withdraw until more money is in the Coffers.
1. Joseph, John, and Ezra pay their $50 deficits.
  1. Household Account = $0
  1. Mary->Household = +$150
  1. Joseph->Household = $0
  1. John->Household = $0
  1. Ezra->Household = $0
1. Coffers (sum of all account balances) now has a surplus of cash.  Mary may withdraw her money, or leave it as a credit for future expenses.

Let's test what happens if Mary leaves in the credit!  Let's say Joseph buys $40 of pizza:

1. Household Account gets charged for $40 of pizza:
  1. Household Account = -$40
  1. Mary->Household = +$150
  1. Joseph->Household = $0
  1. John->Household = $0
  1. Ezra->Household = $0
1. Each person gets charged $10 for pizza.
  1. Household Account = $0
  1. Mary->Household = +$140
  1. Joseph->Household = -$10
  1. John->Household = -$10
  1. Ezra->Household = -$10
1. Joseph pays $40.  No-one else pays anything
  1. Household Account = $0
  1. Mary->Household = +$140
  1. Joseph->Household = +$30
  1. John->Household = -$10
  1. Ezra->Household = -$10
1. John and Ezra both owe the Household $10, while Mary and Joseph have overpaid.  Adding everything together, we see that the household coffers still have the $150 surplus, but Mary is now only entitled to $140 of that money since $10 of that automatically went to reimbursing Joseph for her share of the pizza.
1. John and Ezra pay their $10 deficits.
  1. Household Account = $0
  1. Mary->Household = +$140
  1. Joseph->Household = +$30
  1. John->Household = $0
  1. Ezra->Household = $0
1. And now the household coffers have enough money that Mary and Joseph could withdraw their overpay, or leave it in the coffers so they don't have to bother paying future deficits.
