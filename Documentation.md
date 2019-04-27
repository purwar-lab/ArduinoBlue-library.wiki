# ArduinoBlue-library
If you're looking for a guided tutorial (beginner friendly), please visit: https://sites.google.com/stonybrook.edu/arduinoble/

This library is designed to work with the ArduinoBlue iOS/Android application.

ArduinoBlue is an easy to use iOS/Android application that allows Arduino control over bluetooth. This app can be used to control your Arduino by sliders, buttons, and a joystick. Custom sliders and buttons can be used to interface with electronics components such as actuators and sensors connected to the Arduino. 

This app is compatible with iOS/Android devices with bluetooth low energy (BLE). It interfaces with the Arduino via any HM-10 bluetooth module. Here is a link to an HM10 bluetooth module available at amazon.com.

* [Play Store link](https://play.google.com/store/apps/details?id=com.snappyxo.mobileapp&hl=en_US)
* [App Store link](https://itunes.apple.com/us/app/arduinoblue/id1340487989?mt=8)
* [HM10 Module](https://www.amazon.com/s?k=HM10&i=electronics&ref=nb_sb_noss_2)

# ArduinoBlue class
__```phone(SoftwareSerial serial)```__ - Constructor pass SoftwareSerial object. Alternatively, you can pass any Serial. For example, on the Arduino Mega you can pass phone(Serial2) instead.
__```int getButton()```__ - Returns once the ID of the button that was pressed. Returns -1 otherwise. 
__```int getSliderId()```__ - Returns once the slider ID of the slider that was moved. Returns -1 otherwise.
__```int getSliderVal()``` __ - Returns the value of the slider of the slider that was moved.
__```int getThrottle()```__ - Returns the throttle value of the joystick.
__```int getSteering()```__ - Returns the steering value of the joystick.
__```void sendMessage(String text)```__ - Sends the text to the phone as a popup.
__```String getText()```__ - Returns the text that was sent from the app's text box.