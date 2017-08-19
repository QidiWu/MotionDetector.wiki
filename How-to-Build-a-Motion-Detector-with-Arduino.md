## _Welcome to the MotionDetector wiki!_

**Required Materials**

Hardware:
1.	Arduino Uno
2.	PIR Motion Sensor
3.	Grove – Red LED
4.	Connecting wires.

Software:
1.	Arduino IDE
2.	Source code (included)
![Motion Detector](http://a2.qpic.cn/psb?/V119D2Mq3oJSr3/ObWk*Spvq.hd0P7BY7kjviCExZoeyIdhdRusnn8EOaQ!/b/dD0BAAAAAAAA&ek=1&kp=1&pt=0&bo=IAMgAwAAAAARFyA!&vuin=245980226&tm=1503115200&sce=60-4-3&rf=viewer_4)

**Hardware Connections**

1. Connect the Vcc and GND on the motion sensor to the Arduino’s 5V and GND pins. 
2. Connect the Output signal pin on the motion sensor to the Arduino’s digital pin 2, so that the input signal goes HIGH after detecting the motion.
3. Connect the Vcc and GND on the LED to the Arduino’s 5V and GND pins.
4. Connect the SIG pin on the LED to the Arduino’s digital pin 9. If the motion sensor detects the movement, the input of pin 9 is HIGH and then the LED blinks. If there’s no movement within the detective range, the input of pin 9 is LOW and the LED will not emit light.

**Test Run**

1. Copy and paste the code into Arduino IDE.
2. From the IDE, load the code to Arduino with upload button.
3. Move your hand in front of the motion sensor. 
4. The LED will blink after detecting your hand movement.




