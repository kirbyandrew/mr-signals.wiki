##loop() and is_active() functions
Most class interfaces include a public loop() function that is called periodically to update its internal state. There is typically only a single reference to these objects.

For objects to which several references can exist, such as those that are derived from Sensor_interface, the internal state is either updated through a function in the derived interface (such as Sensor_base::set_state()) or when the Sensor_interface::is_active() function is called.