Prime is the language (potentially) used for PositionOS.  It is provably optimal within a small constant difference (provided no one implements a sub-byte programming language).

Objects all follow a simple, universal, [[GOOP|API]].  If an object tries to 

A graph hold the current state of executions.  Each object or process is a node in the graph.  Nodes can connect to hardware inputs or outputs.  If an action value at a node is positive, it is in a RUN state.  If the value is high, it is a priority.  If it is 0 (idle), it is still capable of queuing up a small amount of data from other processes or hardware.  [[STUB]] If we store our objects in a hashable object "space", then this data can just hover around the object.

XXXconsider: So rather than deal with a buffer in hardware, each object could have a buffer of, say, 4 words.  Objects that are higher up the change have access to theirs plus all other lower down to stash data.

FUTURE:  If the action value of a node is negative, it is in a pull state and will query a hardware element for state data.