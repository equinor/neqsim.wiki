NeqSim reads the model parameters (such as Tc, Pc, acentric factor, kij, etc.) from a SQL database via a JDBC connection.

A Java [Derby database](https://github.com/equinor/neqsim/tree/master/src/main/resources/data/neqsimthermodatabase) is embedded in the source code distribution, and is the default parameter database used by NeqSim. The acess to the parameter database is done in the [NeqSimDatabase class](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/util/database/NeqSimDataBase.java). 

A new parameter databases can be used by inserting required tables, and setting the JDBC connection in the NeqSimDatabase.class. A simple way to create a new parameter database used by NeqSim is: 

1. Create a new paramter database using the [SQL script](https://github.com/equinor/neqsim/releases/tag/v1.0) (creates a copy of the embedded Derby database and populates it with the default parameters) 

2. Modify the connection string in the [NeqSimDatabase class], eg.(https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/util/database/NeqSimDataBase.java): 

`neqsim.util.database.NeqSimDataBase.setDataBaseType("mySQL");
neqsim.util.database.NeqSimDataBase.setConnectionString("jdbc:mysql://tr-w33:3306/neqsimthermodatabase");`


The most important tables in the parameter database is the COMP table with the pure component parameters and the INTER table with binary interaction coefficients.


