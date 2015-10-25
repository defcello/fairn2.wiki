Now that we have the algorithm down, let's figure out how to implement it so that Fair'n<sup>2</sup> becomes a living, breathing program!

## Components
I am a huge fan of the MVC design patter, so here we go!
1. Model: SQL Database
  * As much as I love MongoDB, I think an SQL database makes the most sense for this application.
2. Controller: Python program
  * We need a system between the database and the UI that knows how to manipulate the model.  For now, I'll use Python since I know it well and it's good for rapid development.
3. Interface: Custom shell for now, and (eventually) a GUI
  * The user interface well just be a shell for now.  The plan is to create a web application frontend once the design has been proven.

##Database

Tables:

1. **Party** - Records of the parties involved in finances.  For now, I'm just going to assume a party is a single person.
  * id - Identity row.  Autonum.
  * lastname - VarChar()
  * firstname - VarChar()
2. **Household** - Records of the individual households represented in the system.
  * id - Identity row.  Autonum.
  * name - VarChar()
3. **Transaction** - Records of individual transactions being applied to Household.
  * id - Identity row.  Autonum.
  * name - VarChar()


**<<<< UNDER CONSTRUCTION >>>>**