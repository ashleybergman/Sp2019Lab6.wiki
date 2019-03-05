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

Slow, medium and fast speeds:

![slow](https://user-images.githubusercontent.com/46691767/53702823-2b96a000-3dd9-11e9-8b56-7e256d95cdaf.jpg)

![medium](https://user-images.githubusercontent.com/46691767/53702818-20437480-3dd9-11e9-93b5-aa2dac53a30f.jpg)

![fast](https://user-images.githubusercontent.com/46691767/53702816-191c6680-3dd9-11e9-80bc-59460b6328ed.jpg)

start stop:

![start stop](https://user-images.githubusercontent.com/46691767/53702811-09048700-3dd9-11e9-9978-5455db92c4a3.jpg)


Drive in a square:

![square](https://user-images.githubusercontent.com/46691767/53702813-102b9500-3dd9-11e9-9fde-a49f89c3827c.jpg)
# Results 

# Discussion

Part 1: Question: What is your cutoff value to distinguish between tape and no tape?

Part 2: Question: What is the minimum output for the robot to move forward?