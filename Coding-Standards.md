Base standard:
https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md

## Object initialization
Objects' constructors take all of the required arguments for the object to interact with the rest of the system correctly.  There should be no need to call an init() or setup() function, or associate the object with a collection after initialization.  

See for example passing a Loconet_adapter_interface() to the Loconet_sensor() constructor; the instance of the sensor is added to the adapter's list of sensors at initialization so that the association cannot be accidentally overlooked.