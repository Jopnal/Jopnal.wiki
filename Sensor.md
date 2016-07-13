`Sensor` is used when you want to use the different type of sensors you have in your device. Which sensors are available for use depends on the devices. Most commonly used and available sensors are Accelerometer and Gyroscope.

**Supported sensors:**
* **Accelerometer**      - Measures the raw acceleration (gravity included) [meter / second^2]
* **Gyroscope**          - Measures the raw rotation rates [degree / second]
* **Magnetometer**       - Measures the ambient magnetic field [micro-teslas]
* **Gravity**            - Measures the direction and intensity of gravity [meter / second^2]
* **LinearAcceleration** - Measures the direction and intensity of acceleration (gravity excluded) [meter / second^2]
* **Orientation**        - Measures the absolute 3D-rotation [degrees]

# Usage
To use sensors in your project all you need to do is call use method with sensor type as a parameter. 
```C++
// Call use (returns true if sensor is available for use, false if not)
if(jop::Sensor::use(jop::Sensor::Type::Gyroscope))
{
    //Gyroscope successfully taken into use.
}
```
When you want to access the data in your sensor you call getData method with sensor type as a parameter. 
```C++
// create a storage for your data and call getData (returns glm::vec3)
glm::fvec3 data = jop::Sensor::getData(jop::Sensor::Type::Gyroscope);
```


