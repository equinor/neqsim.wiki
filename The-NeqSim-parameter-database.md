The NeqSim parameter database....

All parameters used in NeqSim are read from a SQL database. A Java [Derby database](https://github.com/equinor/neqsimsource/tree/master/src/main/resources/data) is embedded in the source code distribution.

The parameter database is accessed via the [NeqSimDatabase class](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/util/database/NeqSimDataBase.java). The most important tables in the database is the COMP table with the pure component parameters and the INTER table with binary interaction coefficients. New parameter databases can be created by inserting required tables (in many cases COMP and INTER tables are the only ones required), and setting up the JDBC connection in the NeqSimDatabase.class.
