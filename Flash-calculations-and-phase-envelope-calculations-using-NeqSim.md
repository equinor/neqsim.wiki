Thermodynamic operations are access via the [ThermodynamicOperations](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermodynamicOperations/ThermodynamicOperations.java) class.

Examples of thermodynamic operations are TPflash (specified temperature and pressure), PHflash (specified enthalpy and pressure) and phase envelope calculations. Examples of calculations are given [here](https://github.com/equinor/neqsimsource/tree/master/src/main/java/neqsim/thermodynamicOperations/util/example).


A thermodynamic operations object is created using:

>  ThermodynamicOperations testOps = new ThermodynamicOperations(testSystem);

A TP flash calculation is run by calling the TPflash method:

> testOps.TPflash();

The results of the calculations can be seen by calling:

> testSystem.display();


