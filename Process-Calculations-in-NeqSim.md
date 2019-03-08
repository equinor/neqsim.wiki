Examples of process simulations using NeqSim are given in [these examples](https://github.com/equinor/neqsimsource/tree/master/src/main/java/neqsim/processSimulation/util/example).

A stream is created using the stream object:

> Stream stream_1 = new Stream("Stream1", testSystem);

A separartor is added using the following method

> Separator separator = new Separator("Separator 1", stream_1);

More unit operations can be seen in the [process equipment package](https://github.com/equinor/neqsimsource/tree/master/src/main/java/neqsim/processSimulation/processEquipment).