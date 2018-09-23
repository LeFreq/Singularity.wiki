The Object Storage System generalizes the concept of storage without constraining the files/objects into any particular hierarchy or ontology.

Since there is no tree, we'll use a hash function (Kademlia?) to get O(1) performance to get a file.  If the storage system is large enough we can plop the files anywhere within the large address space of most harddisks without a hash collision.

Each object in the system must have a unique name.  The system can scan all objects on the network for collisions and put them in a globally-available collided-object dictionary.  The hash function for our OSS, could simply output an address, then, based on the NAME of the object.
----
A hash for each object name.

Something like

LEFT$(name, 4) + XXXPOS$(name, LEN(name),XXX two more characters or so  + RIGHT$(name, 1)