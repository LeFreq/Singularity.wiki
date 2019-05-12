FLY is a programming language based on network flows.  Any non-trivial program is a set of flows.  If the program can be made to be concurrent, then it is a series of multiple flows which can be assigned to different processors.

A network is a set of SOURCES offering inputs (a keyboard buffer or file on disk), one or more nodes of processing (the "network"), and a set of SINKS where results are dumped (a screen for example or a speaker).

A network is a graph of nodes and edges connected in some non-arbitrary way in order to manage information flows and the results of computation.  An input is a static data structure composed of one or more machine language types (byte, double, float, etc.) which could represent a key typed or a pixel on the screen.  An output is the same and could become an input into another processing network.

FLY allows queuing of inputs using a comma-separated list inside () symbols or a non-comma separated list inside "" symbols.  Similarly, outputs can be given.

If all inputs of a processing node are subject to the same operation, then multiple inputs can be combined, such that a 

A sample network could consist of a "+" node, offering addition, taking any number of inputs (SOURCES), summing them, and outputting the result (SINK)