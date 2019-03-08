NeqSim (Non-Equilibrium Simulator) is a Java library for estimation of fluid behavior and process design for oil and gas production. The fundamental theory including the object oriented structure of NeqSim is described in [a PhD thesis](https://brage.bibsys.no/xmlui/handle/11250/231326) from NTNU.

This Wiki describes the steps needed to get familiar working with NeqSim in the Java programming language. Use the right menu to navigate in the documentation.

NeqSim toolboxes are avalable via GitHub for alternative programming languages.
* [Matlab](https://github.com/equinor/neqsimmatlab)
* [Python](https://github.com/equinor/neqsimpython)
* [.NET (C#)](https://github.com/equinor/neqsimcapeopen)
 
NeqSim
NeqSim is an abbreviation for Non-equilibrium Simulator. It is a tool for thermodynamic and fluid-mechanic simulations. 
NeqSim enables simulation of the most common unit operations you find in the petroleum industry. 
The basis for NeqSim is a library of fundamental mathematical models related to phase behavior and physical properties of oil and gas.  NeqSim is easilly extended with new methods.
NeqSim is built upon six base modules:
1. Thermodynamic Routines
2. Physical Properties Routines
3. Fluid Mechanic Routines
4. Unit Operations
5. Chemical Reactions Routines
6. Statistics/parameter fitting routines
7. Process simulation routines

NeqSim is organized in modules. Some of the basic modules are:
neqsim/thermo/: Main path for thermodynamic routines
neqsim/thermodynamicOperation: Main path for flash routines (TPflash, phase envelopes, etc.)
neqsim/physicalProperties: Main path for Physical Property methods
neqsim/physicalProperties: Main path for Physical Property methods
neqsim/processSimulation: Main path for Process Simulation Calculations


How to build NeqSim from source code
NeqSim can be built using the Maven build system (https://maven.apache.org/). All NeqSim build dependencies are given in the pom.xml file.