A thermodynamc model is added to NeqSim by adding three classes:

1. A system class implementing the SystemInterface
2. A phase class implementing the PhaseInterface
3. A component class implementing the ComponentInterface.

A number of attractive/repulsive/mixing rules are implemented in NeqSim. If new terms (eg. attractive/repulsive) of EoS should be implemented, see the description below.

The SRK-EoS is implemented by adding the classes:
[SystemSrkEos](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/system/SystemSrkEos.java), [PhaseSrkEos](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/phase/PhaseSrkEos.java)and [ComponentSrk](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/component/ComponentSrk.java)

The implementation of an Equation of State is typically based on Michelsen F-functions - and is described in this thesis:
https://ntnuopen.ntnu.no/ntnu-xmlui/handle/11250/231326

Most F-function implementation details are found in the [PhaseEoS](https://github.com/equinor/neqsim/blob/e9a3afdc0daca1ef9ca814e6821d538f4d275a65/src/main/java/neqsim/thermo/phase/PhaseEos.java#L19) class and the [ComponentEoS](https://github.com/equinor/neqsim/blob/e9a3afdc0daca1ef9ca814e6821d538f4d275a65/src/main/java/neqsim/thermo/component/ComponentEos.java#L37) class.

Alternative examples of adding a new EoS are:
1. The sSAFT-EoS ([system](https://github.com/equinor/neqsim/blob/master/src/main/java/neqsim/thermo/system/SystemPCSAFT.java), [phase](https://github.com/equinor/neqsim/blob/e9a3afdc0daca1ef9ca814e6821d538f4d275a65/src/main/java/neqsim/thermo/phase/PhasePCSAFT.java), [component](https://github.com/equinor/neqsim/blob/master/src/main/java/neqsim/thermo/component/ComponentPCSAFT.java))
2. UMR-EoS ([system](https://github.com/equinor/neqsim/blob/master/src/main/java/neqsim/thermo/system/SystemUMRPRUMCEos.java), [phase](https://github.com/equinor/neqsim/blob/master/src/main/java/neqsim/thermo/phase/PhaseGEUnifacUMRPRU.java), [component](https://github.com/equinor/neqsim/blob/master/src/main/java/neqsim/thermo/component/ComponentGEUnifacUMRPRU.java))


A new alpha term of the EoS is added as described in the following examples:
https://github.com/equinor/neqsim/tree/master/src/main/java/neqsim/thermo/component/atractiveEosTerm

Mixing rules are implemented in the following classes:
https://github.com/equinor/neqsim/tree/master/src/main/java/neqsim/thermo/mixingRule


