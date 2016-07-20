`Vibrator` is used when you want to use vibration in your project. Vibrator only works depending on if the device you are using has a vibrator. Currently there is support for Android devices solely.

## Usage
```C++
// All methods in Vibrator are static
int vibrateTime = 1000;
jop::Vibrator::vibrate(vibrateTime); // vibrate method takes the time to vibrate as argument (in milliseconds)
// By calling vibrate() without arguments your device will vibrate indefinitely
jop::Vibrate::vibrate();
// Vibrating will stop when you exit your program or call the stop() method
jop::Vibrate::stop(); // Stop vibrating
```