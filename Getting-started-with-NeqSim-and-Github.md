The NeqSim library as a jar files can be downloaded from the [NeqSim release pages](https://github.com/equinor/neqsimsource/releases). A shaded library is distributed including all dependent libraries used by NeqSim.

The NeqSim source code should be cloned to a local directory on the developer computer. Building the code is done using JDK (8+). NeqSim uses a number of libraries (jar files) for various calculations. These libraries must be available as part of the compilation process. The required libraries are listed in the [pom.xml](https://github.com/equinor/neqsimsource/blob/master/pom.xml) file.


NeqSim can be built using the Maven build system (https://maven.apache.org/). All NeqSim build dependencies are given in the pom.xml file.