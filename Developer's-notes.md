The following are notes on the development (code writing) style used for the package.  It does not include any information about how to use the package.

# Coding Standard
Base standard: https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md

## Object initialization
Objects' constructors take all of the required arguments for the object to interact with the rest of the system correctly. There should be no need to call an init() or setup() function, or associate the object with a collection after initialization.

The primary objective of this is to reduce or eliminate the possibility that an object can be used without being fully initialized or not associated with the collection that is expected to activate it.  An example is the `Logic_collection` instance, whose `loop()` method is expected to be the only call to ensure that all of the logic (classes that inherit from `Logic_interface`) are executed.

This is achieved through requiring a reference to a `Logic_collection` instance in the constructor to any class that inherits from Logic_interface.  A method from the Logic_collection is then called so that the Logic_interface derivation 'observes' that loop() is called.  In this way, it is impossible for a `Logic_interface` to be accidentally not attached to the `Logic_collection`'s list and not called.

Similarly, a derived Loconet_interface_adapter much be passed to the constructor of each Loconet_sensor, where the same process occurs.

# Behavioural Model
`loop()` and is_active() functions 
Most class interfaces include a public loop() function that is called periodically to update its internal state. There is typically only a single reference to these objects (such as the `Logic_collection` described above).

For objects to which several references can exist, such as those that are derived from Sensor_interface, the internal state is either updated through a function in the derived interface (such as Sensor_base::set_state()) or when the Sensor_interface::is_active() function is called.