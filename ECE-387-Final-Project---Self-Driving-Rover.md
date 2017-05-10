![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/Rover11.JPG)
# The Idea
## Overview
The goal for this project was to build a self driving rover.  It also has bluetooth controls, but I wanted to be able to use multiple ultrasonic sensors, and be able to self navigate.  It has an algorithm in it that avoids objects, and is able to navigate around them successfully.  After getting around the objects, it gets back on its original path.  The project uses 2 Arduino Unos and is coded in Arduino Language.  

## Detailed Description
The bluetooth chip enables the rover to be remote controlled by a phone app.  Once the self driving button is pressed on the controller, the rover starts traveling on its own. The rover has 3 ultrasonic sensors on what, one on the front, and two on either side of it.  The rover travels in a straight path on its own.  When an object is detected by it, it either turns left or right depending on what the side sensors detect, and how close an object is.  If there is only an object in front of the rover, its default to navigate around the object is right.  While navigating around the object, the rover will still check the data from the sensors to ensure it takes a collision free route around the object. A rover kit was used to create the vehicle. This included a rover shield to operate the 2 tracks that were powered by 2 DC motors. The kit also consisted of a chassis and base that housed the Arduino.  The front ultrasonic sensor was also connected to that Arduino.  After that I ran out of pins to use on the first Arduino Uno due to the rovershield, bluetooth module, and ultrasonic sensor.  So I used another Arduino Uno to connect the remaining Ultrasonic Sensors too.  This Arduino then sent its data collected from the sensors through a wire connection to the other Arduino.  This Arduino is programmed with the [Sender.ino](https://github.com/collingardner/DrivingRover/blob/master/Sender.ino).  It takes the data, and sends it byte by byte through pins A4 and A5 to the other Arduino.  

# The Chips
## **Bluefruit LE UART Friend**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/bluetoothchip.jpg?raw=true)
* Created by: Adafruit
* Cost: $17.50
* Operates at 5V
* 6 pins

* VIN: for power supply. Connected to 5V pin on the Arduino Board
* GND: The common GND pin for power and logic.  Connected to GND pin on the Arduino Board
* TXO: This is the UART Transmit pin out of the breakout. Connected to Pin 11 on the Arduino Board. 
* RXI: This is the UART Receive pint into the breakout. Connected to Pin 10 on the Arduino Board.
* CTS: Clear to Send hardware flow control pin into the breakout. Connected to Pin 12 on the Arduino Board.  This pin is used to send dtat back the microcontroller over the TXO pin
* RTS: Read to Send flow control pin out of the module. Connected to Pin 4 on the Arduino Board.
* MOD: Mode selection. The Bluefruit has two modes Command and Data. Connected to Pin 13 on the Arduino Board. This project only has the chip in command mode
* DFU:  This is for the firmware update of the chip.  This project does not use this pin
* IOS and Andriod apps to use with it
This chip is used in the project to get the users input for the controls.  The Adafruit IOS app is used to get the users input.  I used code from the controller library in my module.  This helped to easily interface the bluetooth chip to the Arduino.  The code borrowed sets up the chip with the Arduino, and allows devices to detect it and connect with it.  Once connected, I use the portion of the controller code that waits for the packets to be sent from the application via the Controller mode in the app.  This allows the rover to be driving, speeds to be changed, and set it into self driving mode  
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/bluetoothschematic.png?raw=true)
***

## **HC-SRO4 Ultrasonic Ranging Sensor**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/HC-SR04-Ultrasonic-Sensor.jpg?raw=true)
* Cost: $2.99
* Created by: Banana Robotics
* Operates at 5V
* Range from 3 cm - 4m
* Accurate within 3mm
* 4 Pins
* VCC - for power supply. Connected to 5V pin on the Arduino Board
* GND: The common GND pin for power and logic.  Connected to GND pin on the Arduino Board
* Echo- The signal that receives the returned radio wave from the sensor after it is deflected from an object. Connected to Pin 3 on the Arduino board
* Trig -The signal that sends out the radio wave from the sensor. Connected to Pin 2 on the Arduino board 
This chip is used in the project to detect objects for object collision.  It operates when the vehicle is in selfdriving mode, after the user has pressed button 3 in the controller mode of the app.  If an object is detected within 10 cm in front of the rover, it tells the rovershield to stop.  The chip works by sending a radio wave from one of the sensors on front of it, and then other sensor waits for the radio wave to be deflected.  A calculation is then done to determine the distance of the objects in cm.   I used and modified some code from a library to use the sensor in my project. 

![](https://github.com/collingardner/RoverProject/blob/master/Pictures/ultrasonic%20sensor%20sch.png?raw=true)
***

## **DFRobotShop Rover Mobile Robot Shield**
![](https://github.com/collingardner/RoverProject/blob/master/Pictures/rovershield.jpg?raw=true)
* Created by: Robotshop
* Cost: $34.99
* Includes on board 3.7V Lipo charger, On/Off Switch, XBee headers, IR receiver
* Arduino Shield-compatible
* The project uses 4 pins
* Pin 5 = Right Motor Pin.  For Speed control
* Pin 6 = Left Motor Pin.  For Speed control
* Pin 7 = Right Direction Pin. For Direction Control
* Pin 8 = Left Direction Pin. For Direction Control
* Pin 9 - IR Receiver Pin.  This is not used in this project. 
The Rover Shield is used with a Rover kit.  It allows the Arduino to be powered using a 3.7 LiPo battery, and also an onboard charger for that battery. It charges via micro USB. The shield allows for control of two small, low voltage gear motors. These motors give full control over speed and direction.  These power the twin motor gear box, which in turn powers the rubber tracks.  The Arduino is housed in a the rover's frame.  DFRobot shop provided a very basic library for the rover to drive forward at full speed.  Using this libary, I created driving methods for the rover to drive forward, reverse, turn left, turn right, and stop.  I also was able to give the rover 2 operating speeds. 

# The Circuit
![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/AllTheParts.PNG)
Above is the schematic for the circuit.  The rover shield uses pins 5-9, and the Bluetooth shield uses pins 10-13 and 4.  The ultrasonic sensor uses pins 2 and 3.  The other Arduino has two Ultrasonic sensors connected to it in pins 2 and 3,and 4 and 5, respectively.  Then pins A4 and A5 were used in wire connection to allow the data to be sent from the one Arduino to the other.  This Ardiuno was powered by a 9 volt battery, while the Rover's Arduino was powered by a 3.7 V Lipo Battery. 

# The Code
The code for the bluetooth controls, and the rovers movements are from a previous project of mine that can be found [here](https://github.com/collingardner/RoverProject/wiki)
## Arduino to Arduino Communication
### Sender Arduino
![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/Sender2.PNG)
The [Sender.ino](https://github.com/collingardner/DrivingRover/blob/master/Sender.ino) file is programmed to the other Arduino that has the two ultrasonic sensors in it, and the 9 volt battery. This method is used to send the information for this Arduino to the rover connection over wire connection via pins A4 and A5.  The distances for the distances calculated in centimeters are saved to variables distanceR, distanceL, and distanceF for right, left, and front respectively.  These are calculated by using the code from my previous project.  The wire library and its methods are also used.  The wire transmission starts by first beginning the transmission to send to device 8, the other Arduino.  Then an R is written with the wire.  Using wire.write, writes strings or integers and automatically accounts for the bytes that need to be used to send those pieces of information.  The distance from the ultrasonic sensors as an integer is written to the wire.  Finally, the transmission is ended with wire.endTransmission(). A 100 ms is used to ensure the wire is given enough to account for its throughput for the data transmission.  This methodology is used to send all the distance data from the 3 sensors in a continuous sequence.  

### Receiver Ardiuno
![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/Recieve1.PNG)

The [DrivingRover.ino](https://github.com/collingardner/DrivingRover/blob/master/DrivingRover.ino) has a function in it called receiveEvent().  This is the function that receives the data from the other Arduino with the Ultrasonic sensors connected to it to determine what to do with it.  In this function, it first uses a while loop to read the incoming string values each as sepererate chars, and then using the concat function they can be made into a string.  The Wire.read() is used to read in this, and reads in the data byte by byte.  That is why the while loop goes to Wire.available() to read through all but the last amount of data sent to the Arduino.  That last piece of data is the integer sent over from the Arduino that is the calculated distance from one of the sensors. 


![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/recieve2.PNG)
The distance from the sensors is saved in variable x. So the if statements starting on line 640 work with a string called passback.  This string is used in the self driving algorithm to determine whether or not the rover should turn left or right once an object is detected in front of it with the front sensor. The self driving algorithm uses the string value saved to passback to determine what to do.  

### The Self Driving Algorithm
![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/selfDrive1.PNG)
The [DrivingRover.ino](https://github.com/collingardner/DrivingRover/blob/master/DrivingRover.ino) has the selfdriving algorithm in it. This while loop, is the self driving loop.  The distance variable is the number in cm that is calculated by the front distance sensor.  When an object is detected within 10 cm in front of the rover, the conditional statements of what to do next take place.  If an object is not within 10 cm of the rover, then it keeps traveling forward in a straight direction at the same speed.  The distance sensor can sometimes return a negative number, thus ensuring that the distance is greater than zero.

![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/SelfDrive2.PNG)
The first conditionnal where an object is detected on the right and the rover needs to navigate around it.  It chooses the left path.  It calls the turnLeft, and forward methods with delays to give enough time for movement to happen.  The rover then ensures that there is enough room in front to navigate further around the initial object. If not, the rover stops and turns back right.  It then uses the distance from the front ultrasonic sensor to determine  if the path is clear or not.  If not, the self driving mode is broken out of thus, allowing the user to gain back control of the vehicle via Bluetooth controls.  On line 186, is the else statement if the distance was not less than 20 once the rover turned left, and went forward briefly in attempt to navigate around the original object.  This else statement creates more clearance from the original object by traveling further ahead, and then turning right. If there is still an object in the way, line 194.  Then the rover goes out of self driving mode, allowing the user to take back control of it.  If that if statement is not true, the rover then turns right to start making its way back to its original course that it was traveling on.  If an object is detected on its way back to that original course, and the rover cannot turn left, the rover has to be put into user control.  Else, on line 212, the code allows the rover to make it back to its main course by going further forward then turning left back on its original course.

There is an else if statement that checks for an object being on the left, that makes the rover use this same method of travel to navigate around the right side of an object.  The default case for these two conditionals statements is for the rover to use the same set of code and conditionals that the rover uses to travel around the right side of an object. 


# Results and Video Demos
I was successfully able to implement a self driving algorithm, and use 3 ultrasonic sensors together to navigate through various obstacles, and courses.  I also was able to get data from one Arduino to another Arduino using wire connection.  This process was not as easy as it looks.  I had to be careful I was getting all the correct data transferred, and had to correctly use the wire library to do so.  Below are videos of the demonstrations. 
[Here](https://youtu.be/A7RMgG7P4Ng) is the first video of the Rover in action.  This is the default turn right, and navigating right around an object.  
[Here](https://youtu.be/XFm46rDld4Q) is the other video of the Rover in action.  This is the turn left around an object, and it turning left around another object, where a third object like a foot gets in the way of it, and it has to immedietly turn right to navigate around it. 
![](https://github.com/collingardner/DrivingRover/blob/master/Pictures/Rover12.JPG)



# Sources
I borrowed the movement for the rover, and the distance calculation for the Ultrasonic Sensors from my [project](https://github.com/collingardner/RoverProject/)