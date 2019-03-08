Creating a fluid using NeqSim


***

A fluid is created using a constructor specifying the Equation of State to be used. All fluids inherit from the SystemInterface class. A fluid using the SRK-EoS is created using the code:

> SystemInterface testSystem = new SystemSrkEos(273.15+10.0, 450.0);

Components are added to the fluid using the addComponent method, eg.:

> testSystem.addComponent("nitrogen", 0.616);
> testSystem.addComponent("water", 0.616);


The mixing rule is set using:

> testSystem.setMixingRule("classic");

Classic means using temperature independent kij interaction parameters. By setting the mixing rule to "no" - all kij are set to zero.
