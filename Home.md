# The Idea
## Overview
The goal for this project was to build a self driving rover.  It also has bluetooth controls, but I wanted to be able to use multiple ultrasonic sensors, and be able to self navigate.  It has an algorithm in it that avoids objects, and is able to navigate around them successfully.  After getting around the objects, it gets back on its original path.  The project uses 2 Arduino Unos and is coded in Arduino Language.  

## Detailed Description
The bluetooth chip enables the rover to be remote controlled by a phone app.  Once the self driving button is pressed on the controller, the rover starts traveling on its own. The rover has 3 ultrasonic sensors on what, one on the front, and two on either side of it.  The rover travels in a straight path on its own.  When an object is detected by it, it either turns left or right depending on what the side sensors detect, and how close an object is.  If there is only an object in front of the rover, its default to navigate around the object is right.  While navigating around the object, the rover will still check the data from the sensors to ensure it takes a collision free route around the object. A rover kit was used to create the vehicle. This included a rover shield to operate the 2 tracks that were powered by 2 DC motors. The kit also consisted of a chassis and base that housed the Arduino.  The front ultrasonic sensor was also connected to that Arduino.  After that I ran out of pins to use on the first Arduino Uno due to the rovershield, bluetooth module, and ultrasonic sensor.  So I used another Arduino Uno to connect the remaining Ultrasonic Sensors too.  This Arduino then sent its data collected from the sensors through a wire connection to the other Arduino.  This Arduino is programmed with the [Sender.ino](https://github.com/collingardner/DrivingRover/blob/master/Sender.ino).  It takes the data, and sends it byte by byte through pins A4 and A5 to the other Arduino.  



# Welcome to the DrivingRover wiki!
# Talk about sender code, basically gets distance from distance sensor, then sending the data, and packing it

Then talk about recieving the data, bluetooth controls, and driving methods. from old wiki is where you can get all that

Then discuss the self driving algorithm
Also discuss the sender module











