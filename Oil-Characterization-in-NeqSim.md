An example of an oil characterization calculation is given in [the file](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/util/example/TestCharacterizationCondensate.java).

An oil fraction is added using:

> testSystem.addTBPfraction("C7", 1.0, 187.0 / 1000.0, 0.84738);

Where the parameters are name, moles, molar mass (kg/mol), density (gr/cm^3)

The oil can be characterized by calling:

> testSystem.getCharacterization().characterisePlusFraction();


