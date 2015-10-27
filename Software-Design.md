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

### Tables:

1. **tbl_ledger** - Records of movements of money between accounts.
  * `id` - Identity column.  Autonum.
  * `src_account_id` - Foreign key to `tbl_account`.
  * `dst_account_id` - Foreign key to `tbl_account`.
  * `amount` - Amount in U.S. dollars of the transaction.  Since we have a direction already defined, there should never be a negative amount (indicating a backwards flow).
  * `datecreated` - Date/Time.  When the expense was charged to the account.
  * `parent_ledger_id` - Foreign key to `tbl_ledger`.  Indicates the transaction that initiated the transfer.
  * `split_id` - Foreign key to `tbl_split`.  Indicates what split was used to distribute the amount to the party accounts.  `NULL` if transaction does NOT go to/from a household account.
  * `dateupdated` - Date/Time.  When the expense was last modified.
  * `notes` - VarChar().  May be `NULL`.
1. **tbl_account** - Records of accounts.  We always require `household_id` to enable parties to exist in multiple households.  Finally, this doubles as a M:M relationship table between `tbl_household` and `tbl_party`.
  * `id` - Identity column.  Autonum.
  * `accounttype_id` - Foreign key to `tbl_accounttype`.
  * `party_id` - Foreign key to `tbl_party`.
  * `datecreated` - Date/Time.  When the account was created.
  * `expensetype_id` - Foreign key to `tbl_expensetype`.  `NULL` if the account is not of type "expense".
1. **tbl_accounttype** - Records of account types.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  There will be 4 types of accounts: "expense", "household cash", "party cash", and "income".
1. **tbl_person** - Records of the people involved with this system.
  * `id` - Identity column.  Autonum.
  * `lastname` - VarChar().
  * `firstname` - VarChar().
  * `dateadded` - Date/Time.
  * `email` - VarChar().
1. **tbl_party** - Records of financial parties.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().
  * `partytype_id` - Foreign key to `tbl_partytype`.
1. **tbl_partytype** - Records of types of financial parties.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  Right now, will only be "household" or "financial".
1. **tbl_party_person** - Records of people belonging to a given party.  For "household" party types, this will indicate residents of that household.  For "financial" party types, this will indicate members of the party.
  * `id` - Identity column.  Autonum.
  * `party_id` - Foreign key to `tbl_party`.
  * `person_id` - Foreign key to `tbl_person`.
  * `datestart` - Date/Time.  Starting point for the relationship.
1. **tbl_party_party** - For now, records of parties belonging to a given household.
  * `id` - Identity column.  Autonum.
  * `parent_party_id` - Foreign key to `tbl_party`.  Should only point to "household" party types.
  * `child_party_id` - Foreign key to `tbl_party`.  Should only point to "financial" party types.
  * `datestart` - Date/Time.  Starting point for the relationship.
1. **tbl_expensetype** - Records of types of expenses.  For example, "Electric Bill" and "Water Bill".
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
1. **tbl_expensesplitdefault** - Records of default expense splits.
  * `id` - Identity column.  Autonum.
  * `user_account_id` - Foreign key to `tbl_account`.  Indicates the user this default is associated with.  Important for providing defaults on a per-person/per-household basis.
  * `expense_account_id` - Foreign key to `tbl_account`.  Indicates the expense account this default is associated with.
  * `split_id` - Foreign key to `tbl_split`.
1. **tbl_split** - Records of various expense splits.
  * `id` - Identity column.  Autonum.
  * `splittype_id` - Foreign key to `tbl_splittype`.  Tells the controller how to generate the split.
1. **tbl_splittype** - Records of types of expense splits.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  Name for the type.  For example, "Per Party", "Per Person", "Per Square Footage", "Custom Percentage", "Function".
1. **tbl_splitcustpercent** - Records of splits for each person for each expense split.
  * `id` - Identity column.  Autonum.
  * `split_id` - Foreign key to `tbl_split`.
  * `account_id` - Foreign key to `tbl_account`.
  * `percentage` - Float.  The sum of `percentage`s across all `account_id`s for a single `expensesplit_id` should always be 100%.
1. **tbl_splitcustfunction** - Records of functions for conducting splits of expenses.
  * `id` - Identity column.  Autonum.
  * `split_id` - Foreign key to `tbl_split`.
  * `codetype_id` - Foreign key to `tbl_codetype`.  Tells the controller how to execute the contents of `splitcode`.
  * `code` - VarChar().  Code used to generate the function for calculating the split.  Should be `NULL` for `splittype_id`s that aren't for "Function".
1. **tbl_codetype** - Records of types of code.
  * `id` - Identity column.  Autonum.
  * `language` - VarChar().  For example, "Python".
  * `version` - VarChar().  For example, "3.5".

### Applied Example

Let's consider a $200 electric bill from Appalachian Power for a household with Joseph and Mary.

1. Initialize rows:
  * `tbl_person` has 2 records: one for Joseph and one for Mary.
  * `tbl_party` has 4 records:
    1. `name="Appalachian Power", partytype="financial"`
    1. `name="Joseph is Awesome", partytype="financial"`
    1. `name="Mary is More Awesome", partytype="financial"`
    1. `name="Awesomest House on Earth", partytype="household"`
  * `tbl_party_person` has 2 records associating Mary and Joseph to their respective parties "Mary is More Awesome" and "Joseph is Awesome".
  * `tbl_party_party` has 2 records associating parties "Mary is More Awesome" and "Joseph is Awesome" as child parties of the household party.
  * `tbl_account` has 6 records:
    1. `accounttype="household cash", party="Awesomest House on Earth"`
    1. `accounttype="party cash", party="Joseph is Awesome"`
    1. `accounttype="party cash", party="Mary is More Awesome"`
    1. `accounttype="expense", party="Appalachian Power", expensetype="Electric Bill"`
    1. `accounttype="income", party="Joseph's Income"`
    1. `accounttype="income", party="Mary's Income"`
  * `tbl_expensetype` has 1 record "Electric Bill".
  * `tbl_splittype` has 1 record "By Person".
  * `tbl_split` has 1 record: the `splittype_id` for "By Person".
  * `tbl_expensesplitdefault` has 1 record:
    1. `user_account="Awesomest House on Earth", expense_account="Appalachian Power", split="By Person"`
1. Log expense:
  * `tbl_ledger` gets 1 new record:
    1. `src_account="Awesomest House on Earth", dst_account="Appalachian Power", amount="$200", split="By Person"`
1. Split expense:
  * `tbl_ledger` gets 2 new records:
    1. `src_account="Joseph is Awesome", dst_account="Awesomest House on Earth", amount="$100", split=NULL`
    1. `src_account="Awesomest House on Earth", dst_account="Appalachian Power", amount="$200", split="By Person"`
    1. Mary's `account_id`, the `expense_id` for the household's expense record, `NULL` for `expensesrc_id` (no duplicate data!), `NULL` for `expensetype_id` (no duplicate data!!), `NULL` for the date (no duplicate data!!!), amount of `-$100` (determined by $200 being split between 2 residents as indicated by "Per Person"), and `NULL` for `expensesplit_id` (no duplicate data!!!!).
    1. Joseph's `account_id`, the `expense_id` for the household's expense record, `NULL` for `expensesrc_id` (no duplicate data!), `NULL` for `expensetype_id` (no duplicate data!!), `NULL` for the date (no duplicate data!!!), amount of `-$100` (determined by $200 being split between 2 residents as indicated by "Per Person"), and `NULL` for `expensesplit_id` (no duplicate data!!!!).
1. Joseph paid the bill:
  * `tbl_expense` gets 1 new record:
    1. Joseph's `account_id`, the `expense_id` for the household's expense record, `NULL` for `expensesrc_id` (no duplicate data!!!), `NULL` for `expensetype_id` (no duplicate data!!!), date of Joseph's payment, amount of `+$200`, and `NULL` for `expensesplit_id`.


At this point.

**<<<< UNDER CONSTRUCTION >>>>**