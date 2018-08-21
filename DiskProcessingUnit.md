Disks cost 1000x more for dealing with so offload storage with a dedicated processor to do journaled file systems.  If a typical user session uses, say 100,000 [mostly code] objects, then we'll probably use hashes to store these and flat, monolithic storage for large data sets.

Objects must have unique names, so we can hash off the name.  For structured data, instead of trees and splitting the data, we can write it all at once.



