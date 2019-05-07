# Circuit diagram
![](https://user-images.githubusercontent.com/46956294/57326170-7ad6b500-7129-11e9-82b7-d7cb2037f0fd.png)
# BOM
![](https://user-images.githubusercontent.com/46956294/57326330-e1f46980-7129-11e9-9411-381e1f86072a.png)
# Flow chart
![](https://user-images.githubusercontent.com/46956294/57327228-08b39f80-712c-11e9-8d75-e53df80296ca.png)
# FINAL MODEL

![](https://user-images.githubusercontent.com/46956294/57327078-a5297200-712b-11e9-9d7a-8f6f1bd2e796.png)


# PROGRAME
#include <Stepper.h>
#include <Servo.h>
Servo myservo1;  
Servo myservo2;
int pos1 = 0,pos2=0;
const int stepsPerRevolution = 50;
Stepper myStepper(stepsPerRevolution, 8, 9, 10, 11);
void setup() {
 Serial.begin(9600);
     
myservo1.attach(7);
  myservo2.attach(6);
  myStepper.setSpeed(60);
  Serial.begin(9600);
}

void loop()
{
  char data;
 data=Serial.read();
 
 if(data=='1')
 {
  for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
 myservo1.write(pos1);              
    delay(1);                       
  }
  
  delay(100);
  for (pos2 =70; pos2 <= 119; pos2 += 1) 
  { 
      myservo2.write(pos2);              
      delay(1);                       
  }

 for (pos2 =119; pos2 >= 70; pos2 -= 1) 
   { 
      myservo2.write(pos2);             
      delay(1);                       
 
   
   }
  
delay(100);
for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }
 delay(100); 
 for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }
 delay(100); 
for (pos2 =70; pos2 <= 119; pos2 += 1) 
  { 
      myservo2.write(pos2);              
      delay(1);                       
  }
 for (pos2 =119; pos2 >= 70; pos2 -= 1) 
   { 
      myservo2.write(pos2);             
      delay(1);                       
   }
  
delay(100);
 }
 if(data=='2')
 {
  for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }
  
  delay(100);
  for (pos2 =70; pos2 <= 119; pos2 += 1) 
  { 
      myservo2.write(pos2);              
      delay(1);                       
  }

 for (pos2 =119; pos2 >= 70; pos2 -= 1) 
   { 
      myservo2.write(pos2);             
      delay(1);                       
   }
  
delay(100);
for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }
 delay(100); 
 for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }
 delay(100); 
for (pos2 =70; pos2 <= 119; pos2 += 1) 
  { 
      myservo2.write(pos2);              
      delay(1);                       
  }
 for (pos2 =119; pos2 >= 70; pos2 -= 1) 
   { 
      myservo2.write(pos2);             
      delay(1);                       
   }
  
delay(100);
Serial.println("clockwise");
  myStepper.step(stepsPerRevolution);
  delay(500);

  // step one revolution in the other direction:
  Serial.println("counterclockwise");
  myStepper.step(stepsPerRevolution);
  delay(500);
   for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }
 delay(100);
  for (pos1 =119; pos1 >= 70; pos1 -= 1) 
  { 
     myservo1.write(pos1);              
     delay(1);                       
  }
  
  
for (pos1 =70; pos1 <= 119; pos1 += 1) 
  { 
     myservo1.write(pos1);              
    delay(1);                       
  }


  
 delay(100);
 for (pos2 =70; pos2 <= 119; pos2 += 1) 
  { 
      myservo2.write(pos2);              
      delay(1);                       
  }
 for (pos2 =119; pos2 >= 70; pos2 -= 1) 
   { 
      myservo2.write(pos2);             
      delay(1);                       
   }
  
delay(100);
 }
 
}