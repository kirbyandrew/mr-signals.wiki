Base standard:
https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md

## Object initialization
Objects' constructors take all of the required arguments for the object to interact with the rest of the system correctly.  There should be no need to call an init() or setup() function, or associate the object with a collection after initialization.  

See for example passing a Logic_collection() instance to the various concrete Logic_interface classes such as Simple_ryg_logic().  The logic is then added to the collection's list of logic interfaces at initialization so that the association cannot be accidentally overlooked.

Similarly, a derived Loconet_interface_adapter much be passed to the constructor of each Loconet_sensor, where the same process occurs.