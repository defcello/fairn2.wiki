Now that we have the algorithm down, let's figure out how to implement it so that Fair'n<sup>2</sup> becomes a living, breathing program!

## Components
I am a huge fan of the MVC design pattern, so here we go!

1. **Model**: SQL Database
  * As much as I love MongoDB, I think an SQL database makes the most sense for this application because it has a fairly static schema and I can't imagine it being easy to handle the ledger of expenses with MongoDB's max document size.
1. **View**: Custom shell for now, and (eventually) a GUI.
  * The user interface well just be a shell for now.  The plan is to create a web application frontend once the design has been proven.
1. **Controller**: Python program
  * We need a system between the database and the UI that knows how to manipulate the model.  For now, I'll use Python since I know it well and it's known as a good language for rapid development.

## Database

This is a initial design of the database.  For an up-to-date design, please see the "P:\coding\2015.07.17 - Fairn2\fairn2\user\default\mysqlmodel.mwb"

### Core Tables
1. **tbl_account** - Records of accounts.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().
  * `accounttype_id` - Foreign key to `tbl_accounttype`.
  * `expensetype_id` - Foreign key to `tbl_expensetype`.  `NULL` if the account is not of type "expense".
  * `household_account_id` - Foreign key to `tbl_account`.  Indicates which "household cash" account this account belongs to.
  * `datecreated` - Date/Time.  When the account was created.
1. **tbl_account_person** - Associates people to accounts.  Done here since household accounts may have multiple persons (residents).
  * `id` - Identity column.  Autonum.
  * `account_id` - Foreign key to `tbl_account`.
  * `person_id` - Foreign key to `tbl_person`.  Indicates who owns this account.  May be `NULL` for "expense" accounts.
1. **tbl_ledger** - Records of movements of money between accounts, a.k.a. transactions.
  * `id` - Identity column.  Autonum.
  * `src_account_id` - Foreign key to `tbl_account`.  Source of the money being moved.
  * `dst_account_id` - Foreign key to `tbl_account`.  Destination of the money being moved.
  * `amount` - Amount in U.S. dollars of the transaction.  Since we have a direction already defined, there should never be a negative amount (indicating a backwards flow).
  * `datecreated` - Date/Time.  When the transaction was created.
  * `dateupdated` - Date/Time.  When the transaction was last modified.
  * `parent_ledger_id` - Foreign key to `tbl_ledger`.  Indicates the transaction that initiated the transfer.
  * `split_id` - Foreign key to `tbl_split`.  Indicates what split was used to distribute the amount to the party accounts.  `NULL` if this transaction does NOT get split.
  * `notes` - VarChar().  May be `NULL`.
1. **tbl_person** - Records of the people involved with this system.
  * `id` - Identity column.  Autonum.
  * `lastname` - VarChar().
  * `firstname` - VarChar().
  * `datecreated` - Date/Time.
  * `email` - VarChar().
1. **tbl_split** - Records of various expense splits.  This table will get populated as I get into the implementation and see possible approaches for implementing splits.
  * `id` - Identity column.  Autonum.
  * `splittype_id` - Foreign key to `tbl_splittype`.  Tells the controller how to generate the split.

### Modifier Tables
1. **tbl_accounttype** - Records of account types.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  There will be 4 types of accounts: "expense", "household cash", "party cash", and "income".
1. **tbl_expensesplitdefault** - Records of default expense splits.
  * `id` - Identity column.  Autonum.
  * `user_account_id` - Foreign key to `tbl_account`.  Indicates the user this default is associated with.  Important for providing defaults on a per-person/per-household basis.  May be `NULL` for a generic default.
  * `expense_account_id` - Foreign key to `tbl_account`.  Indicates the expense account this default is associated with.
  * `split_id` - Foreign key to `tbl_split`.
1. **tbl_expensetype** - Records of types of expenses.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  For example, "Electric Bill" and "Water Bill".
1. **tbl_splitcustpercent** - Records of splits for each person for each expense split.
  * `id` - Identity column.  Autonum.
  * `split_id` - Foreign key to `tbl_split`.
  * `account_id` - Foreign key to `tbl_account`.
  * `percentage` - Float.  The sum of `percentage`s across all `account_id`s for a single `expensesplit_id` should always be 100%.
1. **tbl_splittype** - Records of types of expense splits.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  Name for the type.  For example: "Per Account", "Per Resident", "Per Square Footage", or "Custom Percentage".

### Probably not going to use these tables...
1. _**tbl_splitcustfunction** - Records of functions for conducting splits of expenses._
  * _`id` - Identity column.  Autonum._
  * _`split_id` - Foreign key to `tbl_split`._
  * _`codetype_id` - Foreign key to `tbl_codetype`.  Tells the controller how to execute the contents of `splitcode`._
  * _`code` - VarChar().  Code used to generate the function for calculating the split.  Should be `NULL` for `splittype_id`s that aren't for "Function"._
1. _**tbl_codetype** - Records of types of code._
  * _`id` - Identity column.  Autonum._
  * _`language` - VarChar().  For example, "Python"._
  * _`version` - VarChar().  For example, "3.5"._

### Applied Example

Let's consider a $200 electric bill from Appalachian Power for a household with Joseph and Mary.

1. Initialize rows:
  * `tbl_person` has 2 records: one for Joseph and one for Mary.
  * `tbl_account` has 8 records:
    1. `name="Appalachian Power", accounttype_id="expense", expensetype="Electric Bill"`
    1. `name="Awesomest House on Earth", accounttype_id="household cash"`
    1. `name="Joseph's Account", accounttype_id="party cash", household_account_id="Awesomest House on Earth"`
    1. `name="Joseph's Income", accounttype_id="income"`
    1. `name="Joseph's Withdraw", accounttype_id="expense", expensetype="Withdraw"`
    1. `name="Mary's Account", accounttype_id="party cash", household_account_id="Awesomest House on Earth"`
    1. `name="Mary's Income", accounttype_id="income"`
    1. `name="Mary's Withdraw", accounttype_id="expense", expensetype="Withdraw"`
  * `tbl_account_person` has 8 records:
    1. `account_id="Awesomest House on Earth", person_id="Joseph"`
    1. `account_id="Awesomest House on Earth", person_id="Mary"`
    1. `account_id="Joseph's Account", person_id="Joseph"`
    1. `account_id="Joseph's Income", person_id="Joseph"`
    1. `account_id="Joseph's Withdraw", person_id="Joseph"`
    1. `account_id="Mary's Account", person_id="Mary"`
    1. `account_id="Mary's Income", person_id="Mary"`
    1. `account_id="Mary's Withdraw", person_id="Mary"`
  * `tbl_expensetype` has 2 records:
    1. `name="Electric Bill"`
    1. `name="Withdraw"`
  * `tbl_splittype` has 1 record "By Resident".
  * `tbl_split` has 1 record: the `splittype_id` for "By Resident".
1. Log expense:
  * `tbl_ledger` gets 1 new record:
    1. `id=0, src_account_id="Awesomest House on Earth", dst_account_id="Appalachian Power", amount="$200.00", parent_ledger_id=NULL, split_id="By Person"`
1. Split expense:
  * `tbl_ledger` gets 2 new records:
    1. `src_account_id="Joseph's Account", dst_account_id="Awesomest House on Earth", amount="$100.00", parent_ledger_id=0, split_id=NULL`
    1. `src_account_id="Mary's Account", dst_account_id="Awesomest House on Earth", amount="$100.00", parent_ledger_id=0, split_id=NULL`
1. Joseph paid the bill, a.k.a. the balance on his account +$100.00:
  * `tbl_ledger` gets 1 new record:
    1. `src_account_id="Joseph's Income", dst_account="Joseph's Account", amount="$200", parent_ledger_id=NULL, split=NULL`
1. Mary pays her share of the bill, a.k.a. the balance on her account:
  * `tbl_ledger` gets 1 new record:
    1. `src_account_id="Mary's Income", dst_account_id="Mary's Account", amount="$100", parent_ledger_id=NULL, split_id=NULL`
1. Joseph withdraws his $100 overpay, which can only be done once the sum of balances on all "party cash" accounts associated with the "household cash" account reaches a value >$100:
  * `tbl_ledger` gets 1 new record:
    1. `src_account_id="Joseph's Account", dst_account_id="Joseph's Withdraw", amount="$100", parent_ledger_id=NULL, split_id=NULL`

Looks good!  A few ideas I have that I'm not going to apply right now:

1. Move the `src_account_id` and `dst_account_id` columns of `tbl_ledger` to a new table `tbl_accounttransfer` that `tbl_ledger` references.  This way, the model has built-in protection against invalid transfers by only supporting pre-approved routes defined in `tbl_accounttransfer`.
1. The logic for splits is most likely going to change since I want to be able to support complex splits such as "First $50 of water bill splits by square footage and the rest splits per resident".
