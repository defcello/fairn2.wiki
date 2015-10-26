Now that we have the algorithm down, let's figure out how to implement it so that Fair'n<sup>2</sup> becomes a living, breathing program!

## Components
I am a huge fan of the MVC design patter, so here we go!
1. Model: SQL Database
  * As much as I love MongoDB, I think an SQL database makes the most sense for this application because it has a fairly static schema and I can't imagine it being easy to handle the ledger of expenses with MongoDB's max document size.
2. Controller: Python program
  * We need a system between the database and the UI that knows how to manipulate the model.  For now, I'll use Python since I know it well and it's known as a good language for rapid development.
3. Interface: Custom shell for now, and (eventually) a GUI.
  * The user interface well just be a shell for now.  The plan is to create a web application frontend once the design has been proven.

## Database

### Tables:

1. **tbl_resident** - Records of the residents of the household.
  * `id` - Identity column.  Autonum.
  * `lastname` - VarChar()
  * `firstname` - VarChar()
1. **tbl_party** - Records of the parties involved in finances.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
1. **tbl_party_resident** - Records of residents belonging to a given party.
  * `id` - Identity column.  Autonum.
  * `party_id` - Foreign key to `tbl_party`.
  * `resident_id` - Foreign key to `tbl_resident`.
  * `startdate` - Date/Time.  Starting point for the relationship.
  * `enddate` - Date/Time.  Ending point for the relationship.
1. **tbl_household** - Records of the individual households represented in the system.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
1. **tbl_household_party** - Records of parties belonging to a household.
  * `id` - Identity column.  Autonum.
  * `household_id` - Foreign key to `tbl_household`.
  * `party_id` - Foreign key to `tbl_party`.
  * `datestart` - Date/Time.  Starting point for the relationship.
  * `dateend` - Date/Time.  Ending point for the relationship.
1. **tbl_account** - Records of accounts.  This includes two types of accounts: "household" and "party".  The type is dictated by whether or not `party_id` is provided.  We always require `household_id` to enable parties to exist in multiple households.  Finally, this doubles as a M:M relationship table between `tbl_household` and `tbl_party`.
  * `id` - Identity column.  Autonum.
  * `household_id` - Foreign key to `tbl_household`.
  * `party_id` - Foreign key to `tbl_party`.  If `NULL`, this is the household account.
  * `datecreated` - Date/Time.  When the account was created.
1. **tbl_expense** - Records of expenses charged to a Household.
  * `id` - Identity column.  Autonum.
  * `account_id` - Foreign key to `tbl_account`.
  * `expensesrc_id` - Foreign key to `tbl_expensesrc`.
  * `expensetype_id` - Foreign key to `tbl_expensetype`.
  * `date` - Date/Time.  When the expense was charged to the account.
  * `amount` - Amount in U.S. dollars of the expense.  For global consistency, we'll use negative numbers for losing money (expenses) and positive numbers for gaining money (refunds; house has solar panels and turns a profit).
  * `expensesplit_id` - Foreign key to `tbl_expensesplit`.  Indicates what split was used.  `NULL` if expense is not going to a household account (a.k.a. split is only applied to household expenses).
  * `notes` - VarChar().  May be `NULL`.
1. **tbl_expensesrc** - Records of sources for expenses.  For example, a particular electric company.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
1. **tbl_expensetype** - Records of types of expenses.  For example, "Electric Bill" and "Water Bill".
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
1. **tbl_expensesplitdefault** - Records of default expense splits.
  * `id` - Identity column.  Autonum.
  * `expensetype_id` - Foreign key to `tbl_expensetype`.
  * `account_id` - Foreign key to `tbl_account`.  We key off `tbl_account` rather than `tbl_household` to enable personalized defaults or multiple accounts per household, though I don't anticipate us using either of those functions.
  * `expensesplit_id` - Foreign key to `tbl_expensesplit`.
1. **tbl_expensesplit** - Records of various expense splits.
  * `id` - Identity column.  Autonum.
  * `expensesplittype_id` - Foreign key to `tbl_expensesplittype`.  Tells the controller how to generate the split.
  * `codetype_id` - Foreign key to `tbl_codetype`.  Tells the controller how to execute the contents of `splitcode`.
  * `splitcode` - VarChar().  Code used to generate the function for calculating the split.  Should be `NULL` for `splittype_id`s that aren't for "Function".
1. **tbl_expensesplittype** - Records of types of expense splits.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar().  Name for the type.  For example, "By Party", "By Person", "By Square Footage", "Custom Percentage", "Function".
1. **tbl_expensesplitcustpercent** - Records of splits for each person for each expense split.
  * `id` - Identity column.  Autonum.
  * `expensesplit_id` - Foreign key to `tbl_expensesplit`.
  * `account_id` - Foreign key to `tbl_account`.
  * `percentage` - Float.  The sum of `percentage`s across all `account_id`s for a single `expensesplit_id` should always be 100%.
1. **tbl_codetype** - Records of types of code.
  * `id` - Identity column.  Autonum.
  * `language` - VarChar().  For example, "Python".
  * `version` - VarChar().  For example, "3.5".

**<<<< UNDER CONSTRUCTION >>>>**