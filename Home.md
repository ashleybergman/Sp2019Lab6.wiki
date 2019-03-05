# Lab 6: Simple Robot Sensing and Movement
# By: Ashley Bergman, Spencer Givan, and Olivia Lohre

# Summary
In this lab we used an H-Bridge to operate the motors with the Arduino. The H-Bridge allows us to do several things including interfacing the motor, controlling the direction of motor rotation, enabling the power to add speed control to the motor, and allowing us to do the equivalent of swapping over the motor terminals to reverse the direction of the motor.  Each pin on the board has a different function. There are basically three types of pins: power, input, and output and they are all labeled on the back of the board. 
A summary of each pin and their functions are shown below: 

![screen shot 2019-03-04 at 6 58 01 pm](https://user-images.githubusercontent.com/46691767/53771478-aed6f500-3eb0-11e9-86a1-3bb50232a898.jpg)

In this lab we also learned how to control each of the channels. When the outputs are set to High/Low the motor will run and when they are set to Low/High the motor will run in the opposite direction. The speed is controlled by the PWM input. 

![screen shot 2019-03-04 at 7 42 21 pm](https://user-images.githubusercontent.com/46691767/53772774-b0ef8280-3eb5-11e9-81ee-cf3187ecd4e6.jpg)

# Materials
* Robot (chassis with included motors, wheels, and Arduino Pro Mini)
* Laptop with Arduino program

# Assembly Procedure
The only assembly required for this lab was completed prior to the experiment in Lab 2: Soldering where the robot was built.

# Test Equipment
* Arduino
* Digital Multi Meter

# Test Procedure
Part 1: 20/20 Vision
1. With the line sensors over the black table surface (ambient light) use the multi-meter to measure and record the voltage signal produced by the sensor with ambient light, flashlight, and covered.
2. With the robot on the ground, use the multimeter to measure and record the voltage signal produced by the line sensors over the black electrical tape and the white tiles for each sensor. 
3. Create a program that will read these sensors and display both of the values in separate columns on the serial monitor. 
4. Modify the program so that it displaces an "X" before the sensor value if the sensor is over tape and an "O" if it is no over tape. 

![20 20 vision](https://user-images.githubusercontent.com/46691767/53702806-00ac4c00-3dd9-11e9-955a-5eabe0b46914.jpg)

Part 2: Move It, Move It
1. Using the Arduino, write code to control both robot motors, moving the bot forward at 3 different speeds (slow, medium, fast). 

Slow, medium and fast speeds respectively:

- (Slow Speed)

![slow](https://user-images.githubusercontent.com/46691767/53702823-2b96a000-3dd9-11e9-8b56-7e256d95cdaf.jpg)

- (Medium speed)

![medium](https://user-images.githubusercontent.com/46691767/53702818-20437480-3dd9-11e9-93b5-aa2dac53a30f.jpg)

- (Fast Speed)

![fast](https://user-images.githubusercontent.com/46691767/53702816-191c6680-3dd9-11e9-80bc-59460b6328ed.jpg)

Drive in a square:
1) Using arduino, write a code to drive the robot forward for an allotted amount of time, make a 90° turn and repeat in order for it to drive in a complete square. This is easiest to do by creating a loop function with the first two tasks in order for the robot to continuously loop as long as it is run.
2) Within each step of the loop, make sure to add in a delay that will allow the robot to turn in the right amount of time and create even trips when it is driving straight. This task is found by trial and error.

![square](https://user-images.githubusercontent.com/46691767/53702813-102b9500-3dd9-11e9-9fde-a49f89c3827c.jpg)

Start-Stop:
1. Write code to make the robot drive straight for 5 feet and then stop when it drives over a piece of electrical tape.

![start stop](https://user-images.githubusercontent.com/46691767/53702811-09048700-3dd9-11e9-9978-5455db92c4a3.jpg)

# Results 

As far as our results go, everything worked fairly smooth. After tinkering the code several times for each individual one to get the right amount of speed, time delay, and turning issues, we arrived with successful codes. One note to make is one wheel is faster than the other to make the robot drive straight.

# Discussion

Part 1: Question: What is your cutoff value to distinguish between tape and no tape?
Using the DMM multimeter and arduino serial monitor, it was found that the cut off voltage between the tape and tile was 4.1V. This cut off voltage was defined where anything less than it meant the robot was driving on the tile and anything greater than it signified the robot was driving over the black tape.
 
Part 2: Question: What is the minimum output for the robot to move forward?
The minimum output needed to move the robot was found to be between 70 and 80 PWN.