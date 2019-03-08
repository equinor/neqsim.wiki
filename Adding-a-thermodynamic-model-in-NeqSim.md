A thermodynamc model is added to NeqSim by adding three classes:

1. A system class implementing the SystemInterface interface
2. A phase class implementing the PhaseInterface
3. A component class implementing the Component interface.

An example of this is the SRK-EoS, which is implemented by adding the classes:
[SystemSrkEos](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/system/SystemSrkEos.java), [PhaseSrkEos](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/phase/PhaseSrkEos.java)and [ComponentSrk](https://github.com/equinor/neqsimsource/blob/master/src/main/java/neqsim/thermo/component/ComponentSrk.java)
