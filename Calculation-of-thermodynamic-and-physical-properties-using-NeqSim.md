Examples of reading thermodynamic and physical properties can be seen in [the example](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/util/example/TestFlash.java).

Reading fluid properties (sum of all phases):

> fluid.getNumberOfPhases(); // Mix Number of Phases
>fluid.getPressure("Pa"); // Mix Pressure [Pa]
>fluid.getTemperature("K"); // Mix Temperature [K]
>fluid.getMoleFractionsSum() * 100; // Mix Mole Percent
>1.0 / fluid.getDensity("mol/m3"); // Mix Molar Volume [m3/mol]
>fluid.getDensity("kg/m3"); // Mix Density [kg/m3]
>fluid.getZ(); // Mix Z Factor
>fluid.getMolarMass() * 1000; // Mix Molecular Weight [g/mol]
>fluid.getEnthalpy()/fluid.getNumberOfMoles(); // Mix Enthalpy [J/mol]
>fluid.getEnthalpy("J/mol");
>fluid.getEntropy()/fluid.getNumberOfMoles(); // Mix Entropy [J/molK]
>fluid.getEntropy("J/molK");
>fluid.getCp("J/molK"); // Mix Heat Capacity-Cp [J/molK]
>fluid.getCv("J/molK");// Mix Heat Capacity-Cv [J/molK]
>fluid.Cp()/fluid.getCv();// Mix Kappa (Cp/Cv)
>fluid.getKappa();// Mix Kappa (Cp/Cv)
