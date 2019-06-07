### why am I doing this?
I want to create my own custom flight controller/ configurator for the aircraft so I can develop a better knowledge of the software and writing my own code gave me more capabilities and customization potion.
### what am I using to do this?
Arduino nano, 
MPU 6050,
2.4GH DSMX receiver
### how did I do it?
firstly I read and calculate the pitch roll and yaw axes on the Arduino and then just send it through the serial port so I can display it on the computer
the code for Arduino is [ArduinoFC_v1](https://github.com/YihiaShakly/VTOL/tree/master/ArduinoFC_v1)
and then for the processing program, I read the serial port and ignore all “null”s with "try and catch" and then display the values on an aircraft 3d model 
and the code is [processingFC_v1](https://github.com/YihiaShakly/VTOL/tree/master/processingFC_v1) 
>
![](https://github.com/YihiaShakly/VTOL/blob/master/WhatsApp%20Image%202019-01-16%20at%2010.57.30%20AM.jpeg?raw=true)
![](https://github.com/YihiaShakly/VTOL/blob/master/WhatsApp%20Video%202019-01-16%20at%205.54.57%20PM.gif?raw=true)

then read the PWM signal from the receiver because I need it to set my desired angle of the craft, having a desired angle and an error value from the IMU will able me to implement a PID loop that will try to hold the plane angle in a hover or cruise.  