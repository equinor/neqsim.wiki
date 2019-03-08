Creating a fluid using NeqSim


***

A fluid is created using a constructor specifying the Equation of State to be used. All fluids inherit from the SystemInterface class. A fluid using the SRK-EoS is created using the code:

_SystemInterface testSystem = new SystemSrkEos(273.15+10.0, 450.0);_

Components are added to the fluid using the addComponent method, eg.:

_testSystem.addComponent("nitrogen", 0.616);_
_testSystem.addComponent("water", 0.616);_


The mixing rule is set using:

_testSystem.setMixingRule("classic");_

Classic means using temperature independent kij interaction parameters.
