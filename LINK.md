System Command

Usage:

LINK [node1] [+ | -] [node2]

LINK without any names does _?  LINK node1 node2 forms a directional connection from node1 to node2.  LINK with only 1 name lists all inbound connections to the node1.

+ connections are trusted (default), - connections are untrusted and will avoid connections to them as [[PEERS]].

Once a link is made, out messages/data goes to them.

Without any names, LINK is the same as DIR?, which

----
See also:
* [[COMMANDS]]

