The following are notes on the development (code writing) style used for the package.  It does not include any information about how to use the package.

# Coding Standard
Base standard: https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md

## Memory preservation
When working with an Arduino, every byte of SRAM is a valuable resource to be conserved.  However there is always a tension between programming convenience and the most RAM efficient implementation.  The following points are general rules that are used in mr-signals:
- The F() macro is used where possible for debug strings to store the strings in Flash (program space) 
- Bitfields are used when multiple boolean (or simple) fields are required in a single class
- `std::vector` is used extensively throughout the implementation for the convenience offered by the C++ containers library; both `push_back()` for adding to the list and the simplified iteration logic.  However in the C++ Arduino library used when a vector is resized the memory previously used is not actually freed back to the heap.  That is, if a std::vector starts with size 1, and three elements are pushed onto it, the memory consumed is equivalent to 6 elements: The size of 1 is not freed when re-allocated to 2, and the same again when re-allocated to 3.  

For cases where the `push_back()` is called repeatedly an argument is added to the class holding the container that dimensions the `std::vector` (using `std::vector.reserve()`, and another function is provided to check how large the vector is (normally called in the Arduino `init()` function) to ensure that an inefficient re-allocation has not occurred (see code examples).  

For cases where all elements that will be added to the vector are known at the same time, an `std::initializer_list` is used to push all of the elements onto the vector at one time.

In both cases the loss of the memory allocated to the initial single element when the vector is re-dimensioned is deemed an acceptable compromise for the improved coding simplicity.

## Object initialization
Objects' constructors take all of the required arguments for the object to interact with the rest of the system correctly. There should be no need to call an init() or setup() function, or associate the object with a collection after initialization.  

The primary objective of this is to eliminate the possibility that an object can be declared but left in an incomplete state and thus not functioning correctly.  

An example is the `Logic_collection` instance, whose `loop()` method is expected to be the only call to ensure that all of the signal logic (classes that inherit from `Logic_interface`) are executed.  This is achieved through requiring a reference to a `Logic_collection` instance in the constructor to any class that inherits from `Logic_interface`.  Within each `Logic_interface` constructor, the passed `Logic_collection::attach()` method is called to 'attach' that `Logic_interface` to the `Logic_collection`.
This realizes the [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern), with the `Logic_collection` as the subject which maintains a list of references to each 'Logic_interface'.  When the `Logic_collection::loop()` method is called, every observing `Logic_interface`'is informed of this by their `loop()` method (where the processing logic is realized) also being called (`loop()` replaces the `update()` method in the formal Observer Pattern definition).

In this way, it is impossible for a `Logic_interface` to be accidentally not attached to a `Logic_collection` list and not called.  If needed (for some reason) it is still possible to pass a `Logic_collection` whose `loop()` function is never called, and call the `Logic_interface:: loop()` function directly.



# Behavioural Model
## `loop()` and is_active() functions 
Most class interfaces include a public loop() function that is called periodically to update its internal state. There is typically only a single reference to these objects (such as the `Logic_collection` described above).

## Limiting 
For objects to which several references can exist, such as those that are derived from Sensor_interface, the internal state is either updated through a function in the derived interface (such as Sensor_base::set_state()) or when the Sensor_interface::is_active() function is called.