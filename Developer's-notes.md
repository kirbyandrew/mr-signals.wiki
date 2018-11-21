The following are notes on the development (code writing) style used for the package.  It does not include any information about how to use the package.

# Coding Standard
Base standard: https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md

## Object initialization
Objects' constructors take all of the required arguments for the object to interact with the rest of the system correctly. There should be no need to call an init() or setup() function, or associate the object with a collection after initialization.

The primary objective of this is to reduce or eliminate the possibility that an object can be used without being fully initialized or not associated with the collection that is expected to activate it.

See for example passing a reference to a `Logic_collection` instance to the various concrete classes that inherit from `Logic_interface`, such as `Simple_ryg_logic`.  The `Logic_collection` acts as a observer pattern's subject which contains a list of `Logic_interface` derivations (observers), each of whose `loop()` function is called when the `Logic_collection`'s `loop()` function is called.  In this way, it is impossible for a `Logic_interface` to be accidentally not attached to the `Logic_collection`'s list and not called.

Similarly, a derived Loconet_interface_adapter much be passed to the constructor of each Loconet_sensor, where the same process occurs.

# Behavioural Model