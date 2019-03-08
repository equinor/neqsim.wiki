Creating a fluid using NeqSim


***

A fluid is created using a constructor specifying the Equation of State to be used. All fluids inherits from the SystemInterface class. A fluid using the SRK-EoS is created using the code:

SystemInterface testSystem = new SystemSrkEos(273.15+10.0, 450.0);