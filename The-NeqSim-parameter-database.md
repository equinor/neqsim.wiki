NeqSim gets is model parameters (such as Tc, Pc, acentric factor, kij, etc.) from a SQL database.

A Java [Derby database](https://github.com/equinor/neqsimsource/tree/master/src/main/resources/data) is embedded in the source code distribution, and is the default database used by NeqSim. The parameter database is accessed via the [NeqSimDatabase class](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/util/database/NeqSimDataBase.java). 

The user can create a new and change the database used by NeqSim in two steps: 

1. Create a new paramter database using the SQL script, 

2. Modifying the connection string in the [NeqSimDatabase class](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/util/database/NeqSimDataBase.java): 

`neqsim.util.database.NeqSimDataBase.setDataBaseType("mySQL");
neqsim.util.database.NeqSimDataBase.setConnectionString("jdbc:mysql://tr-w33:3306/neqsimthermodatabase");`


The most important tables in the parameter database is the COMP table with the pure component parameters and the INTER table with binary interaction coefficients. A new parameter databases can be connected and used by inserting required tables, and setting the JDBC connection in the NeqSimDatabase.class.


