# PLANNING
## CIRCUIT DIAGRAM

![](https://user-images.githubusercontent.com/46956294/56564939-c71fe200-65cc-11e9-804c-a7623cfd8e28.png)

 FLOW CHART
![](https://user-images.githubusercontent.com/46956294/56597480-2f43e780-6610-11e9-8a13-fabad6cd5e4b.png)
 BOM
![](https://user-images.githubusercontent.com/46956294/56600905-74b7e300-6617-11e9-8380-0b7838d2475f.png)

# 3D MODEL
![](https://user-images.githubusercontent.com/46956294/57307509-561b1700-7102-11e9-8b79-2881ff429eca.png)
# BUIDING
The body panel was made with the acrylic sheet with laser cutting process. One stepper motor of 4kg torque is taken to rotate the base left and write.
# TESTING
The base will rotate left and write according to program. 

# Program for stepper
#include<stepper.h>
Const int stepsforRevolution=100;
stepper mystepper(stepsprRevolution, 8, 9, 10, 11);
Int count=0;
Void setup()
{
Serial. begin(9600);
}
Void loop
{
mystepper. steo(1);
Serial.print("steps;");
Serial.println(stepcount);
stepcount++;
delay(500);
}
# Base picture
![](https://user-images.githubusercontent.com/46956294/57325441-a8bafa00-7127-11e9-8573-a8843447df1d.png)