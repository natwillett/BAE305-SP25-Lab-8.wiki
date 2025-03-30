# Laboratory Report for Lab 8 of BAE305 Spring 2025
# Lab 8– There’s an App for That: App Development
* By: Abbie Davidson, Jilly Fortwengler, and Natalie Willett

# Introduction

The goal of this lab was to learn a simple method for creating an app for mobile devices. Using our circuit and code from lab 6, as well as App Inventor 2 Web-based tool, we built an app that was able to be tested on a phone. We made two versions; the first requires the arduino to be connected directly to your phone with a USB-C to USB-A adapter. The second connects the robot and cell phone through Bluetooth serial communications. Finally, we created a repository in github to store the lab report. This report is stored in this repository as a wiki.

# Materials
From the instructor:
- A cable/adaptor to connect the smartphone to the RedBoard
- An HC-05 Bluetooth UART Module

From our SparkFun Inventor’s kit:
- RedBoard
- Ultrasonic sensor
- Two motors
- Motor Driver
- Battery pack

# Methods
## Assembly Procedures

**Part 1**
To begin the lab, we rebuilt our circuit from lab 6. The diagram for the circuit is shown in figure _____. What we built is shown in figure ____.


```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code

  Modified by:
  Carlos Jarro for University of Kentucky's BAE305 Lab 6
  02/28/2024
*/
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

const int trigPin = 6;        //trigger pin for distance snesor
const int echoPin = 7;        //echo pin for distance sensor
//const int RED = 5;
//const int GREEN = 4;


String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String motorSpeedStr;

int motorSpeed;               //speed integer for the motors
float duration, distance;     //duration and distance for the distance sensor

int counter = 0;

/********************************************************************************/
void setup()
{
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  
  //set the distance sensor trigger pin as output and the echo pin as input
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(RED,OUTPUT);
  pinMode(GREEN,OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer
  //prompt the user to enter a command
  Serial.println("Enter a direction followed by speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 50 or s 0");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*340/10000)/2; // Units are cm
  counter = counter + 1;
  if (counter%200 == 0) 
  {
    mySerial.print("Distance: ");
    mySerial.println(distance);
    Serial.print("Distance: ");
    Serial.println(distance);
    delayMicroseconds(100);
  }

  if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
  {
    botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
    motorSpeedStr = Serial.readStringUntil('\n');           //read the characters in the command until you reach the second space
    motorSpeed = motorSpeedStr.toInt();
    Serial.print(botDirection);
    Serial.print(" ");
    Serial.println(motorSpeedStr);
  }

  recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    botDirection = botDir;
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDirection);
    Serial.println(motorSpeed);
  }

  if (distance > 10)
  {                                                     //if the switch is in the ON position
    if (botDirection == "for")                         //if the entered direction is forward
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "b")                    //if the entered direction is backward
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "r")                     //if the entered direction is right
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(motorSpeed);                                 //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "l")                   //if the entered direction is left
    {
      rightMotor(-motorSpeed);                                //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
//      digitalWrite(GREEN,HIGH);
//      digitalWrite(RED,LOW);
    }
    else if (botDirection == "s")
    {
      rightMotor(0);
      leftMotor(0);
//      digitalWrite(GREEN,LOW);
//      digitalWrite(RED,HIGH);
    }
  }
  else if (distance < 10)
  {
    if (botDirection == "b")
    {
      rightMotor(motorSpeed);                               //drive the right wheel forward
      leftMotor(-motorSpeed);                                //drive the left wheel forward
    }
    else
    {
      Serial.print("Object Detected at ");
      Serial.print(distance);
      Serial.println(" cm");
      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending sepeed as an integer

}
```


**Part 2**
For the second part of the lab, we created an app that controlled our car. To do this, we used MIT App Inventor’s drag and drop coding website. Our strategy was to allow the user to first select the direction (forward, backward, right, or left), then select one of three speeds (slow, medium, or fast). These options were coded as buttons.


**Part 3**
For part 3, we modified our app and the hardware of our circuit to include bluetooth controls. First, we added a HC-05 Bluetooth UART Module to our circuit. The diagram for the new circuit is shown in figure _____. Our altered build is shown in figure _____. Next, we took code from Dr. Jarro’s repository and modified it to _________. The modified code is shown below. 


ADD JILLY’S CODE— modified code goes in test results

## Test Equipment
- A computer running Arduino IDE
- Chrome browser
- A smartphone running an Android OS with the MIT AI2 Companion app installed

## Test Procedures

**Part 1**
To verify that our circuit from Lab 6 still worked, we input commands such as “f 2,” which would tell our motors to turn forward at medium speed. We had SOME ISSUES (BE MORE SPECIFIC LATER)  with our original code, so we ended up downloading Dr. Jarro’s code (located https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/RobotSerialRC_BLU_Complete.ino ). His code worked by inputting a direction followed by speed. For example, “f 250” would __________. 


We wanted to determine the minimum speed to move our car on its own. To do this, we input ______.

**Part 2**

**Part 3**


# Test Results

**Part 1**
To verify the robot moved with our base code, we tested commands including all four different directions and all three speeds. To test the minimum speed, we altered the speed defined by the slow variable. We changed it lower and lower until the car was no longer able to move itself forward with the speed imputed for the slow variable. We found the minimum speed to move the complete car to be 72.

**Part 2**
To test our completed app, we connected the battery pack to the arduino and the Arduino cord to his phone. He scanned a QR code and downloaded our app to his phone, allowing him to test our app. Figure X shown below shows this testing process. 


**Part 3**
Unfortunately, due to time constraints, we were unable to complete this portion of the lab. This portion would have altered our app so we could connect the phone to the robot through bluetooth serial communications. The code we have modified for this is shown below. 

```cpp
MODIFIED CODE
```

# Discussion



# Conclusion

We became familiar with the MIT App Inventor in this lab. The setup steps in the lab connected the app to the Arduino, then we got to build the components. We messed around with the buttons and controls to figure out what would be efficient for the user. We added several buttons and a submit button that will submit the entire message to Arduino. After we added the components, we coded the connections of those buttons and their purpose which was direction and speed. The Arduino IDE code controlled speed and direction, so the app just triggered these controls. 
At the end of this lab, we were able to control the code for the running motors using an app we developed on MIT App Inventor. We learned the importance of keeping past circuits built as well as keeping the working code! Overall it was important to keep working on the button setup within MIT App Inventor to see what works for your code. There are multiple correct ways to code the result. 
