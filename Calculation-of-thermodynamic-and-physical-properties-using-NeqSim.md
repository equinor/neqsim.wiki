Examples of reading thermodynamic and physical properties can be seen in [the example](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/util/example/TestFlash.java).

> fluidProperties[t][k++] = (double) fluid.getNumberOfPhases(); // Mix Number of Phases
            fluidProperties[t][k++] = fluid.getPressure("Pa"); // Mix Pressure [Pa]
            fluidProperties[t][k++] = fluid.getTemperature("K"); // Mix Temperature [K]
            fluidProperties[t][k++] = fluid.getMoleFractionsSum() * 100; // Mix Mole Percent
            fluidProperties[t][k++] = 100.0; // Mix Weight Percent
            fluidProperties[t][k++] = 1.0 / fluid.getDensity("mol/m3"); // Mix Molar Volume [m3/mol]
            fluidProperties[t][k++] = 100.0; // Mix Volume Percent
            fluidProperties[t][k++] = fluid.getDensity("kg/m3"); // Mix Density [kg/m3]
            fluidProperties[t][k++] = fluid.getZ(); // Mix Z Factor
            fluidProperties[t][k++] = fluid.getMolarMass() * 1000; // Mix Molecular Weight [g/mol]
            //fluidProperties[t][k++] = fluid.getEnthalpy()/fluid.getNumberOfMoles(); // Mix Enthalpy [J/mol]
            fluidProperties[t][k++] = fluid.getEnthalpy("J/mol");
            //fluidProperties[t][k++] = fluid.getEntropy()/fluid.getNumberOfMoles(); // Mix Entropy [J/molK]
            fluidProperties[t][k++] = fluid.getEntropy("J/molK");
            fluidProperties[t][k++] = fluid.getCp("J/molK"); // Mix Heat Capacity-Cp [J/molK]
            fluidProperties[t][k++] = fluid.getCv("J/molK");// Mix Heat Capacity-Cv [J/molK]
            //  fluidProperties[t][k++] = fluid.Cp()/fluid.getCv();// Mix Kappa (Cp/Cv)
            fluidProperties[t][k++] = fluid.getKappa();// Mix Kappa (Cp/Cv)
            fluidProperties[t][k++] = Double.NaN; // Mix JT Coefficient [K/Pa]
            fluidProperties[t][k++] = Double.NaN; // Mix Velocity of Sound [m/s]
            fluidProperties[t][k++] = fluid.getViscosity("kg/msec"); // Mix Viscosity [Pa s] or [kg/(m*s)]
            fluidProperties[t][k++] = fluid.getConductivity("W/mK"); // Mix Thermal Conductivity [W/mK]