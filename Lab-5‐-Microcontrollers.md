# Lab 5- Microcontrollers
***

### By: Will Faulkner and Lauren Lanham
### March 5, 2025

***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; The purpose of this lab was to learn the basics of microcontrollers through the hardware platform Arduino. The lab involved using the Arduino IDE software to program, compile, and upload code to the RedBoard controller.  The lab exercises included tasks such as blinking an LED, converting analog inputs to digital signals, and exploring the concept of PWM. Key components and concepts covered in the lab were the Arduino system, LEDs, photoresistors, and PWM. Participants assembled circuits, connected the RedBoard to a computer, selected the appropriate board and COM port, and uploaded sample programs. The lab also involved controlling an LED with a potentiometer and a photoresistor, adjusting LED blinking rates, and dimming an LED using PWM.
## Materials 
* A 330 ohm resistor
* Redboard
* Photoresistor
* A Led
* 10k ohm potentiometer
* Momentary button
* 10k ohm resistors 
## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; Before starting this lab, assemble the RedBoard and breadboard onto the base provided in the Sparkfun kit. Then, connect your RedBoard to the computer and run Arduino IDE. Next, you need to wire a 330-ohm resistor in series with the LED (Figure 1). Connect the power to pin 13 in the RedBoard. Do not tear apart the previous circuit when you are finished with each part. Alter the circuit by connecting the potentiometer to power and the variable resistance pin to A0 on the RedBoard (Figure 1). After you have finished with part two, you need to replace the potentiometer with a 10 kiloohm and photoresistor (Figure 4). The photoresistor and resistor must be in series with each other. The node between the photoresistor and resistor needs to be connected to A0. The photoresistor will be connected to the 5V pin, and the resistor should be connected to ground. Lastly, circuit four will be created by using the same setup as circuit 2, except for the pin that controls the LED needs to be PWM compatible. For this lab, we used pin 3; however, pins 3, 5, 9, 10 or 11 are all also PWM compatible. This will vary depending on the brand of Arduino you use. PWM pins are marked with a tilde.
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Blink%20Skematc.png?raw=true" width="600" height="600" 
alt=" Schematic used to create Circuit One"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Analog%20Read%20Potentiometer.png?raw=true" 
alt="Schematic used create circuit two, three, and four"> 
<figcaption> <h6> Figure 1. Schematics of the blink LED (top) and potentiometer-based circuit (bottom) used throughout this lab. The potentiometer-based circuit was modified for use in circuits three and four. Be sure to note changes to these circuits. </figcaption> 
</figure> 
</p> 

## Test Equipment
* An oscilloscope
* A computer with Arduino IDE

## Testing Instructions
&nbsp;&nbsp;&nbsp;&nbsp; To start this lab, build the first circuit: a LED and 330 ohm resistor in series. Connect the circuit to power using pin 13 on the Redboard. Next, connect the Redboard to your computer and open Arduino IDE. Select your board by going to Tools>Board>Arduino Uno and pick the correct COM port by going to Tools>Port>COM?. Open the blink program in IDE by going to File>Examples>Basics>Blink and download it to your Arduino board. After making sure that the LED lights up, change the delay in the code until the LED stops blinking to the human eye and stays constantly illuminated. Record the value of the delay. Add a potentiometer to the circuit in part one. Connect power, ground, and the variable resistance pin. The variable resistance pin should be connected to A0 on the RedBoard. Open the sample program called Analog Read Serial by going to Examples>Basics>AnalogReadSerial in the IDE program and download the code to your RedBoard. To check the cirucit, go to Tools>Serial Monitor. The Baud Rate will be 9600bps if everything is connected properly. Use your code in Arduino IDE to control the LED and set the blinking time to the values being read by the potentiometer.  Once you are finished with part two, replace the potentiometer with a photoresistor and a 10 kiloohm resistor. The resistor and photoresistor need to be placed in series. The 5V pin must be connected to the photoresistor. Then connect ground to the resistor. Lastly, connect the node between the resistor and photoresistor to A0. Use different objects to block the light of the resistor and see what different values you can get. Then, add an if else statement to the code to turn the LED on when the brightness is low according to the photoresistor. You may need to adjust your threshold value to get the LED to turn off with different objects. This is the value that is read from the analog pin that turns the LED on or off, when it is above or below the value. For part four, we need to use the circuit from part two that has the potentiometer. You must also change the LED to a pin that is PWM capable. Create a map function in your code that maps the value from 0 to 1023 and 0 to 255 (map (value, fromLow, fromHigh, toLow, toHigh)). Then, write the mapped value using an analog write function (analogWrite(pin, mappedValue)). Lastly, connect the oscilloscope to the circuit. Record your observations for what happens to the signal and LED brightness as you change the resistance on the potentiometer. 
## Test Results

### Circuit 1: Blink LED
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Blink%20Code.png?raw=true" 
alt=" Code used to delay LED Blinking"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Basic.jpg?raw=true”
alt="Image of circuit one created on a prototyping breadboard"> 
<figcaption> <h6> Figure 2. The code (top) provided by Arduino IDE to create the blinking LED circuit seen on a prototyping breadboard (bottom). The highlighted sections of code are what we adjusted during this lab. </figcaption> 
</figure> 
</p> 

### Circuit 2: Controlling LED with a Potentiometer
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Code%202.png?raw=true"
alt=" Code used to control LED with potentiometer"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Potentiometer.jpg?raw=true”
alt="Image of circuit two created on a prototyping breadboard"> 
<figcaption> <h6> Figure 3. The code (top) provided by Arduino IDE to create the blinking speed of the LED using a potentiometer(bottom). The highlighted sections of code are what we adjusted during this lab. </figcaption> 
</figure> 
</p> 

### Circuit 3: Controlling an LED with a Photoresistor
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Part%203.png?raw=true”
alt=" Code used to control LED with a photoresistor"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Potentiometer%202.jpg?raw=true”
alt="Image of circuit three created on a prototyping breadboard"> 
<figcaption> <h6> Figure 3. The modified code (top) from Circuit 2 that allowed us to control an LED using a photoresistor (bottom). The highlighted sections of code are what we adjusted during this lab. </figcaption> 
</figure> 
</p> 

### Circuit 4: LED Dimmer with PWM
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/p4.png?raw=true"
alt=" Code used to delay LED Blinking"> 
<figcaption> <h6> Figure 4. The modified code from Circuit 2 that allowed us to control an LED using a potentiometer and PWM signal. The highlighted sections of code are what we adjusted during this lab.</figcaption> 
</figure> 
</p> 

### Circuit 4: Oscilloscope Pictures
<figure> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab5/blob/main/Mid-Range.jpg?raw=true”
width="600" height="600" 
alt=" Oscilloscope Screen"> 
<figcaption> <h6> Figure 5. A picture of how turning the knob of the potentiometer affects the output voltage on the oscilloscope.</figcaption> 
</figure> 
</p> 


## Discussions
### Circuit 1: Blinking an LED
&nbsp;&nbsp;&nbsp;&nbsp; The program used for this circuit was used to control the blinking speed of an LED by outputting a digital code that would turn the LED to a high or low function. This high or low function would turn the LED off or on, respectively. The program for this was relatively simple. As with all codes written in Arduino IDE, there is a setup function and a loop function (Figure 2). The setup function is what initializes the Arduino. When the reset button is pressed on the board or the code is newly uploaded to the Arduino, this is what runs first to set up everything used later in the code. The loop function is the next section. In this section, you will find the meat and potatoes of the code. In a loop function, unlike the setup, the code runs continuously until power is removed from the circuit. For this reason, you will find code using if-else and a variety of other functions that are made to run continuously in your circuit. Inside the loop section, we changed the delay of the blinking to see how short of a delay we could achieve before the LED appeared to be constantly illuminated (Figure 3). In our case, we adjusted the delay down to 10 milliseconds and we could barely tell the LED was blinking. This type of optical illusion is typically used in the animation field. Using this illusion, you can make cartoons and films that trick viewers into thinking pictures are moving. The human eye is only equipped to view 10 to 12 images per second, with a retention rate of one-fifteenth of a second (Adobe). 
### Circuit 2: Controlling an LED with a potentiometer
Analog and digital signals are two fundamental types of signals used to convey information. An analog signal is continuous over time and represents a wide range of values. There is an infinite number of values that analog signals can represent. Common examples of analog signals include sound waves captured by a microphone, light intensity measured by a photoresistor, and temperature changes recorded by a thermocouple. These signals are particularly useful in scenarios where capturing subtle variations is important. On the other hand, a digital signal is discrete and represents information using binary values, typically 0s and 1s. There are two states that can be conveyed by a digital signal. The first is a low state (0) this is a low voltage level. On the other hand, a high state (1) is represented by a high voltage level. Digital signals are ideal for transmitting data. They are used in electronics such as computers and smartphones. Additionally, they can be copied perfectly. The key difference between the signals are their representation and transmission of information—analog signals provide a continuous spectrum of values, while digital signals offer distinct, separate states for accurate data conveyance. During the experiment, we observed the serial monitor refresh rate as we moved the potentiometer. We discovered that when the LED blinks faster, the serial monitor updates faster to reflect the rapid changes. The less resistance in the circuit, the faster the LED will blink. Likewise, the refresh rate was slower when the LED blinks slower. Increasing the resistance lengthened the blinking interval. 
### Circuit 3: Controlling an LED with a Photoresistor
&nbsp;&nbsp;&nbsp;&nbsp; When working with this circuit, we noticed that the LED appeared to turn off immediately to our eyes. However, upon further research, we found the photoresistor does have a response time of about 10 milliseconds. This relates to the phenomenon we saw in Circuit One. The response time is too short for our eyes to pick up on whether we are turning the light on or off. It appears to us as the switch from on to off or off to on is instantaneous; however, truthfully, there is a slight delay that we are incapable of seeing without the use of special equipment.
### Circuit 4: LED dimmer using PWM
&nbsp;&nbsp;&nbsp;&nbsp; As seen in figure 5, using an oscilloscope and PWM pin on our Arduino, we were able to generate a square wave voltage function.  Using a potentiometer, we were able to adjust the resistance in our circuit, thus lowering the voltage and dimming the LED. This was first investigated in circuit 2; however, for this circuit, we wanted to see how turning the potentiometer affected our PWM signal read on the oscilloscope. In this case, we discovered that turning the potentiometer either increased or decreased our period of the measured signal, depending on which way we turned the potentiometer. While this was occurring, the LED brightness was also being changed. We noticed that as we decreased resistance with the potentiometer, the period got shorter, and it was the other way around when we increased the resistance.
## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, this lab provided a comprehensive introduction to microcontrollers through the use of the Arduino platform. By engaging in hands-on activities, we gained practical experience in programming, assembling circuits, and utilizing key components such as LEDs, photoresistors, and potentiometers. The exercises demonstrated the versatility and functionality of the Arduino system, enabling us to control an LED's behavior through various inputs and methods, including PWM. The lab reinforced the fundamental concepts of analog and digital signals and illustrated the practical applications of microcontroller technology. Overall, this lab served as a valuable foundation for understanding and working with microcontrollers, paving the way for more advanced explorations in electronics in the future. 
## Citations
Persistence of vision (POV) animation guide | adobe. (n.d.). [https://www.adobe.com/uk/creativecloud/animation/discover/persistence-of-vision.html ](https://www.adobe.com/uk/creativecloud/animation/discover/persistence-of-vision.html )

[https://docs.arduino.cc/built-in-examples/basics/Blink/. ](https://docs.arduino.cc/built-in-examples/basics/Blink/. )

[https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/](https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/)
