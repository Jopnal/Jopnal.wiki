`Vibrator` is used when you want to use vibration in your project. Vibrator only works depending on if the device you are using has a vibrator. Currently there is support for Android devices solely.

## Usage
All methods in Vibrator are static and can be used like shown below:
```C++
unsigned int vibrateTime = 1000;
// vibrate method takes the time to vibrate as argument (in milliseconds)
jop::Vibrator::vibrate(vibrateTime); 

// By calling vibrate() without any arguments your device will vibrate indefinitely
jop::Vibrator::vibrate();

// Vibrating will stop when you exit your program or call the stop() method
jop::Vibrator::stop(); // Stop vibrating
```