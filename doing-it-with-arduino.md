### why am i doing this?
i want to create my own custom flight controller/ configurator
### what am using to do this?
arduino nano, 
MPU 6050,
2.4GH DSMX receiver
### how dd i do it?
firstly i read and calculate the pitch roll and yaw axes on the arduino and then just send it through the serial port so i can display it on the computer
ther code for arduino is [ArduinoFC_v1](https://github.com/YihiaShakly/VTOL/tree/master/ArduinoFC_v1)
and then for the processing program i read the serial port and ignore all “null”s with "try and catch" and then display the values on a aircraft 3d model 
and the code is [processingFC_v1](https://github.com/YihiaShakly/VTOL/tree/master/processingFC_v1) 
>
![](https://github.com/YihiaShakly/VTOL/blob/master/WhatsApp%20Image%202019-01-16%20at%2010.57.30%20AM.jpeg?raw=true)
![](https://github.com/YihiaShakly/VTOL/blob/master/WhatsApp%20Video%202019-01-16%20at%205.54.57%20PM.gif?raw=true)