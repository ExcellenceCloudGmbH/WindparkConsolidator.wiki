# Data Model

1. Table `Windparks`
   - `Windpark` (Primary Key)
   - `Windparkbetreiber` (Foreign Key, references `Windparkbetreiber.Country`)
   - `Erzeugung` (in Mio. khW/Jahr)

2. Table `Windparkbetreiber`
   - `Country` (Primary Key)
   - `Number_of_Windparks`
   - `Year`
   - `Investment` (in MM €)
   - `Mitarbeiter` (Number of employees)
   - `Fläche` (in m2)

3. Table `Cashflow_Report`
   - `ID` (Primary Key)
   - `Windparkbetreiber` (Foreign Key, references `Windparkbetreiber.Country`)
   - `Year`
   - `Cashflow`
