`Sensor` class is used when you want to use the different type of sensors you have in your device. Which sensors are available for use depends on the device that you are using. Most commonly used and available sensors are Accelerometer and Gyroscope. There is currently support for android devices solely.

**Supported sensor types:**
* **Accelerometer**      - Measures the raw acceleration (gravity included) [meter / second^2]
* **Gyroscope**          - Measures the raw rotation rates [degree / second]
* **Magnetometer**       - Measures the ambient magnetic field [micro-teslas]
* **Gravity**            - Measures the direction and intensity of gravity [meter / second^2]
* **LinearAcceleration** - Measures the direction and intensity of acceleration (gravity excluded) [meter / second^2]
* **Orientation**        - Measures the absolute 3D-rotation [degrees]

# Usage
To use sensors in your project all you need to do is to call the use method with sensor type as a parameter. 
```C++
// Call use (returns true if sensor is available for use, false if not)
if(jop::Sensor::use(jop::Sensor::Type::Gyroscope))
{
    // Gyroscope successfully taken into use.
}
```
When you want to access the data in your sensor you have to call getData method with sensor type as a parameter. 
```C++
// Create a storage for your data and call getData (returns glm::vec3)
glm::fvec3 data = jop::Sensor::getData(jop::Sensor::Type::Gyroscope);
```
## Good-to-know
It is important to note that sensors use a fair bit of power on your device and can affect your battery life negatively. One thing you can do to avoid this problem is to only use sensors when you really need them and disable them when you do not. The engine will also automatically do this for you when your application loses focus or is terminated.

The methods for doing so are: _enable_ and _disable_, both of them work like _use_ and _getData_ methods and similarly take sensor type as parameter. After calling _use_ you do not need to call _enable_ to enable the sensor unless you have disabled it first by calling _disable_. You can also check the sensor status if its enabled or disabled by calling the _getStatus_ method which returns true if a sensor is enabled and false if not.