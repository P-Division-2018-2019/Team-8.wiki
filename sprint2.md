# circuit diagram
![](https://user-images.githubusercontent.com/46956294/57325710-4dd5d280-7128-11e9-955c-ce1bbb26098a.png)
# Flow chart
![](https://user-images.githubusercontent.com/46956294/57325788-82e22500-7128-11e9-91f8-aac1125deaa0.png)
# BOM
![](https://user-images.githubusercontent.com/46956294/57325850-aefda600-7128-11e9-8cd6-b09f49b68470.png)
# 3D diagram
![](https://user-images.githubusercontent.com/46956294/57326057-2f240b80-7129-11e9-9bfc-6606c1a0e9ad.png)
# Building
The holding system is done by using 2 aluminium rod of respective length. And sticks are attached to it.
# Testing
After fixing sticks prog

# program for servo
/* Sweep
 by BARRAGAN <http://barraganstudio.com>
 This example code is in the public domain.

 modified 8 Nov 2013
 by Scott Fitzgerald
 http://www.arduino.cc/en/Tutorial/Sweep
*/

#include <Servo.h>

Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 0;    // variable to store the servo position

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}
# Model
![](https://user-images.githubusercontent.com/46956294/57325959-f421d800-7128-11e9-8b19-9e432063aaba.png)