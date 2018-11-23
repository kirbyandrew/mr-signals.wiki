The following are notes on the development (code writing) style used for the package.  It does not include any information about how to use the package.

# Coding Standard
Base standard: https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md

## Memory preservation

## Object initialization
Objects' constructors take all of the required arguments for the object to interact with the rest of the system correctly. There should be no need to call an init() or setup() function, or associate the object with a collection after initialization.  

The primary objective of this is to reduce or eliminate the possibility that an object can be used without being fully initialized or otherwise configured and thus not functioning correctly.  

An example is the `Logic_collection` instance, whose `loop()` method is expected to be the only call to ensure that all of the signal logic (classes that inherit from `Logic_interface`) are executed.  This is achieved through requiring a reference to a `Logic_collection` instance in the constructor to any class that inherits from Logic_interface.  Within each 'Logic_interface' constructor, the passed 'Logic_collection' 'attach()' method is called to 'attach' that 'Logic_interface' to the 'Logic_collection.
This realizes the [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern), with the 'Logic_collection' as the subject which maintains a list of references to each 'Logic_interface'.  When the 'Logic_collection''s 'loop()' method is called, every observing 'Logic_interface''s is informed of this by their 'loop()' method (where the processing logic is realized) also being called.  

In this way, it is impossible for a `Logic_interface` to be accidentally not attached to the `Logic_collection`'s list and not called.  If needed (for some reason) it is still possible to pass a 'Logic_collection' that is never called, and call the 'Logic_interface''s 'loop()' function directly.



# Behavioural Model
## `loop()` and is_active() functions 
Most class interfaces include a public loop() function that is called periodically to update its internal state. There is typically only a single reference to these objects (such as the `Logic_collection` described above).

## Limiting 
For objects to which several references can exist, such as those that are derived from Sensor_interface, the internal state is either updated through a function in the derived interface (such as Sensor_base::set_state()) or when the Sensor_interface::is_active() function is called.