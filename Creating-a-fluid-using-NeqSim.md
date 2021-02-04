A fluid is created using a constructor specifying the Equation of State to be used. All fluids inherit from the SystemInterface class. A fluid using the SRK-EoS is created using the code:

> SystemInterface testSystem = new SystemSrkEos(273.15+10.0, 450.0);

Components are added to the fluid using the addComponent method, eg.:

> testSystem.addComponent("nitrogen", 0.616);

Examples of components in the embedded database are; methane, CO2, nitrogen, ethane, propane, i-butane, n.butane, water, methanol, etc.

The mixing rule is set using:

> testSystem.setMixingRule("classic");

Classic means using temperature independent kij interaction parameters. By setting the mixing rule to "no" - all kij are set to zero.


Methods available after creating a fluid can be see in the [fluid, phase and component interfaces](
https://github.com/equinor/neqsim/wiki/Methods-for-a-fluid,-phase-and-component)


Pure component names in embedded neqsim database:
https://github.com/equinor/neqsim/blob/master/src/main/resources/neqsim_component_names.txt