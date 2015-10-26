Now that we have the algorithm down, let's figure out how to implement it so that Fair'n<sup>2</sup> becomes a living, breathing program!

## Components
I am a huge fan of the MVC design patter, so here we go!
1. Model: SQL Database
  * As much as I love MongoDB, I think an SQL database makes the most sense for this application because it has a fairly static schema.  Plus, one of the companies I'm interviewing with uses MySQL so it'd be good to get some applied experience with it.
2. Controller: Python program
  * We need a system between the database and the UI that knows how to manipulate the model.  For now, I'll use Python since I know it well and it's good for rapid development.
3. Interface: Custom shell for now, and (eventually) a GUI
  * The user interface well just be a shell for now.  The plan is to create a web application frontend once the design has been proven.

##Database

Tables:

1. **tbl_party** - Records of the parties involved in finances.  For now, I'm just going to assume a party is a single person.
  * `id` - Identity column.  Autonum.
  * `lastname` - VarChar()
  * `firstname` - VarChar()
1. **tbl_household** - Records of the individual households represented in the system.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
1. **tbl_account** - Records of accounts.  This includes two types of accounts: "household" and "party".  The type is dictated by whether or not `party_id` is provided.  We always require `household_id` to enable parties to exist in multiple households.
  * `id` - Identity column.  Autonum.
  * `household_id` - Foreign key to `tbl_household`.
  * `party_id` - Foreign key to `tbl_party`.  If `NULL`, this is the household account.
3. **tbl_expense** - Records of expenses charged to a Household.
  * `id` - Identity column.  Autonum.
  * `account_id` - Foreign key to `tbl_account`.
  * `expensesrc_id` - Foreign key to `tbl_expensesrc`.
  * `expensetype_id` - Foreign key to `tbl_expensetype`.
  * `name` - VarChar()
  * `amount` - Amount in U.S. dollars of the expense.  For global consistency, we'll use negative numbers for losing money (expenses) and positive numbers for gaining money (refunds; house has solar panels and turns a profit).
4. **tbl_expensesrc** - Records of sources for expenses.  For example, a particular electric company.
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
5. **tbl_expensetype** - Records of types of expenses.  For example, "Electric Bill" and "Water Bill".
  * `id` - Identity column.  Autonum.
  * `name` - VarChar()
6. **tbl_expensesplit** - Records of expense splits.
  * `id` - Identity column.  Autonum.
  * `expensetype_id` - Foreign key to `tbl_expensetype`.
  * `account_id` - Foreign key to `tbl_account`.  We key off `tbl_account` rather than `tbl_household` to enable personalized defaults or multiple accounts per household, though I don't anticipate us using either of those functions.
  * `splitfxncodetype_id` - Foreign key to `tbl_codetype`.  Tells the controller how to execute the code.
  * `splitfxn` - VarChar().  Code used to generate the function for calculating the split.
7. **tbl_expensesplitper** - Records of splits for each person for each expense split.
1. **tbl_codetype** - Records of types of code.
  * `id` - Identity column.  Autonum.
  * `language` - VarChar().  For example, "Python".
  * `version` - VarChar().  For example, "3.5".

**<<<< UNDER CONSTRUCTION >>>>**