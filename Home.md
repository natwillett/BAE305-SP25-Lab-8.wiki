# Laboratory Report for Lab 8 of BAE305 Spring 2025
# Lab 8– There’s an App for That: App Development
* By: Abbie Davidson, Jilly Fortwengler, and Natalie Willett
* April 2nd, 2025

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

To begin the lab, we rebuilt our circuit from lab 6, attached wheels to the motors, and attached a battery pack to the bottom with Velcro. The diagram for the circuit is shown in figure 1. Our robot that we built is shown in figure 2. We ran our code from lab 6 to control the circuit, but we ran into some problems. Our code was not communicating with the circuit like it did the week before. It would only travel forward and would only go one speed. Instead of wasting time troubleshooting, Dr. Jarro suggested we use the code he had stored in his repository. The code is shown below figures 1 and 2. Then we tested our robot to determine the minimum speed required to move. We determined the minimum speed was 76.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/CircuitDiagram1.png">
</p>
<p align="center">
  <em>Figure 1: Diagram of Circuit 1 from Lab 6 Manual</em>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/circuit1.jpg">
</p>
<p align="center">
  <em>Figure 2: Circuit 1</em>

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

For the second part of the lab, we created an app that controlled our car. To do this, we used MIT App Inventor’s drag and drop coding website. Our strategy was to allow the user to first select the direction (forward, backward, right, or left), then select one of three speeds (slow, medium, or fast). These options were coded as buttons. We initially thought that after pressing the two buttons, the robot would automatically move; however, we realized our commands were not being sent to the Serial Monitor correctly. We determined that it was sending commands separately ("f" and "s") instead of together ("f s"). To resolve this issue, we added a "send command" button. Pictures of the code we developed is shown in figures 3 and 4. A picture of our user interface is shown in figure 5.

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/App1.png">
</p>
<p align="center">
  <em>Figure 3: First Part of App Build</em>
</p>
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/App2.png">
</p>
<p align="center">
  <em>Figure 4: Second Part of App Build</em>
</p>
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/GUI.png">
</p>
<p align="center">
  <em>Figure 5: App User Interface</em>
</p>


**Part 3**

For part 3, we began to modify our app and the hardware of our circuit to include Bluetooth controls. We did not finish this part of the lab, but we did adjust our hardware and some of the code. First, we added a HC-05 Bluetooth UART Module to our circuit using the diagram supplied by Dr. Jarro in the Lab 8 Manual. His diagram for the integration of Bluetooth control is shown in figure 6. This diagram does not show all the components in our final circuit, it only shows how to include the HC-05 Bluetooth UART Module. Our altered build is shown in figure 7. Next, we modified the code in Arudino IDE to include Bluetooth connection. The modified code can be found under Part 3 in Test Results.


<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/CircuitDiagram2.png">
</p>
<p align="center">
  <em>Figure 6: Diagram of Circuit 2 from Lab 8 Manual</em>

<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/bluetoothcircuit.jpg">
</p>
<p align="center">
  <em>Figure 7: Picture of Circuit with Bluetooth Control</em>

## Test Equipment

- A computer running Arduino IDE
- Chrome browser
- A smartphone running an Android OS with the MIT AI2 Companion app installed

## Test Procedures

**Part 1**

To verify that our circuit from Lab 6 still worked, we input commands such as “f 2,” which would tell our motors to turn forward at medium speed. We had issues with our original code, so we ended up downloading Dr. Jarro’s code (located at https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/RobotSerialRC_BLU_Complete.ino ). We didn't waste much time trouble shooting our own code, but our robot would only go forward at one speed no matter what the user input into the Serial Monitor. Dr. Jarro's code was different than ours. His worked by inputting a direction followed by speed. For example, “f 250” would tell the motor to move forward at a speed of 250.


We wanted to determine the minimum speed to move our car on its own. We first tried to do this with our own code by altering the variable that stored the slow speed. We started low (speed = 10), then gradually increased the value until we got our car to move on its own. When we realized our code was having problems, we started testing speeds with Dr. Jarro’s code that was stored in his repository, we followed the same procedure, except we would input speeds directly into the serial monitor. We determined that the minimum speed to move our car without any human touch was approximately 76. This is different from our previous lab, whose minimum was 24.

**Part 2**

To test the application that we developed with the MIT APP inventor, we would first download the app on an Android device. Then, we would connect the robot to the phone with a cord and input commands. Then we would observe the behavior of the circuit and make adjustments to the code. For example, at one point during the lab, we wanted our circuit to move forward at a slow speed. We pressed forward and slow, then observed no movement. This led us to the realization that our current code was sending commands separately ("f" then "s") to Arduino IDE instead of in the correct notation ("f s"). When we found mistakes like this, we would adjust our code and repeat the testing process until the robot behaved as expected. The robot worked correctly when it traveled the correct direction and speed from the user's input.


**Part 3**

We ran out of time to test the circuit that utilized a Bluetooth connection; however, if we were to test it, we would have had a very similar procedure as part 2. First, we would have an android device download our app. Then, we would use the buttons on our user interface to send commands to our circuit. We would then observe the behavior of our circuit to troubleshoot issues. The only thing that would differ is that the phone would no longer have to be connected to the robot with a cord.


# Test Results

**Part 1**

To verify the robot moved with our base code, we tested commands including all four different directions and all three speeds. To test the minimum speed, we altered the speed defined by the slow variable. We changed it lower and lower until the car was no longer able to move itself forward with the speed imputed for the slow variable. We found the minimum speed to move the complete car to be 72.

**Part 2**

To test our completed app, we connected the battery pack to the arduino and the Arduino cord to his phone. He scanned a QR code and downloaded our app to his phone, allowing him to test our app. The image below shows this testing process. 
<p align="center">
<img width=50% src="https://github.com/natwillett/BAE305-SP25-Lab-8/blob/main/Testing.jpg">
</p>
<p align="center">
  <em>Figure 8: Image of the Testing Process</em>
</p>

**Part 3**

Unfortunately, due to time constraints, we were unable to complete this portion of the lab. This portion would have altered our app so we could connect the phone to the robot through bluetooth serial communications. The code we have modified for this is shown below. 

```cpp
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


  // pinMode(RED,OUTPUT);
 // pinMode(GREEN,OUTPUT);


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
    if (botDirection == "f")                         //if the entered direction is forward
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

# Discussion

In this lab we learned a simple method for creating a program or “app” for mobile devices. This method included the MIT app inventor, where we created an intuitive interface that allowed us to send directional commands to the robot via serial communication. We included buttons to control forward, backward, left, and right movement at multiple speeds, and we verified that these commands could reach the robot through a direct USB connection.

We started this lab by assembling and testing the robot to ensure it responded to commands sent from the Arduino serial monitor. This helped us confirm that our circuit and code was functioning as expected. In this portion of the lab, we also found the minimum speed that will move the complete car. In lab 6, we tested and found what the minimum speed was to move just the motors, which was 26. Now, to move the complete car, we found the minimum speed to be 72. This change is due to the added load of the full assembly. The wheels, battery pack, sensors, etc. add to the total weight of the car, the inertia, and friction of the full car, and it has to overcome increased static friction from rest. The motor driver also has a small voltage drop, combined with resistance in wires, leading to the actual voltage reaching the motors to be lower than expected. The weight of the complete robot amplifies this, requiring higher input speeds to compensate. 

After this portion of the lab, we started to design the app interface with buttons and labels, added the serial communication component, and used blocks to send commands from the phone to the Arduino. We used the ```.WriteSerial``` function to transmit commands, and verified the robot’s movement. 
Due to time constraints, we were unable to complete part 3, which would have transitioned our system from USB-based communication to bluetooth. While we didn’t implement the bluetooth functionality, Part 1 and 2 of the lab gave us a good understanding of how apps interact with embedded systems using serial communication.


# Conclusion

We became familiar with the MIT App Inventor in this lab. The setup steps in the lab connected the app to the Arduino, then we got to build the components. We messed around with the buttons and controls to figure out what would be efficient for the user. We added several buttons and a submit button that will submit the entire message to Arduino. After we added the components, we coded the connections of those buttons and their purpose which was direction and speed. The Arduino IDE code controlled speed and direction, so the app just triggered these controls. 
At the end of this lab, we were able to control the code for the running motors using an app we developed on MIT App Inventor. We learned the importance of keeping past circuits built as well as keeping the working code! Overall it was important to keep working on the button setup within MIT App Inventor to see what works for your code. There are multiple correct ways to code the result. 
