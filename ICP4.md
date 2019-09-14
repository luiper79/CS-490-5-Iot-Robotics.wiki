# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>

For this project, our group was conform of 3 students(Luis Usseglio, Kavin Arumugan, and Tonderia Kambarami). The project was a basic IoT project to control spaceship / Fire alarm by the blinks of LED’s.

# **2)Objectives.-**<br/>
It is a basic IoT project where you are going to design and program the circuit as follows:<br/>
•	Three LED’s <br/>
•	Green LED on<br/>
•	Button press<br/>
•	Two other LED’s starts blinking<br/>
•	Change the delay and compare the difference<br/>
•	Report it to your TA.<br/>

# **3)Approaches/Methods.-**<br/>
We used a bread board to connect the 3 LEDs and switch to the Arduino, all 4 components required resistors to adjust the amps from the 5V power source ( 270 Ohm resistors for the LEDs, and 10 KOhm resistors for the switch). 

# **4)Workflow.-**<br/>
We then used the Arduino IDE to code the logic for the LEDs. Altering the source code provided to us for this ICP. During the LOW (Off) switch state we set all the LEDs to a HIGH (on). Then once the switch state is changed to HIGH (on) we toggle through each of light on then off using delays and the digitalWrite method native to Arduino. We use the goto method to loop this process indefinitely. 

# **5)Circuit Diagram.-**<br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/Circuit%20Diagram.png)

# **6)Parameters.-**<br/>
None.
# **7)Evaluation.-**<br/>
**Photos of our code can be found below.**

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/MIT%20inventor%20CODE.png)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/MIT%20inventor%20CODE_2.png)

<br/>**Images of our set up and how we connected the Arduino board and the breadboard with the resistors and switcher can be found below.**<br/><br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/image1.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/image2.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/image3.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP4/Documents/image4.jpg)

# **Project Video:**<br/>

[![ Link for Video Project 1](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/360008019)

# **8)Conclusion.-**<br/>

This ICP was the first one of this semester, and it was fun. I didn't have any earlier experience with Arduino, and I really enjoyed it. This ICP was more about familiarizing ourselves with the Arduino interface, the bread board and components, as well as the logic involved in manipulating the ICPs. We had to connect the Arduino board, which is a microcontroller motherboard, to a bread board. A microcontroller is a simple computer that can run one program at a time, over and over again.  After we connected all the components together, we had to work in the Arduino Ide. We were provided with source code that had some syntax error, and that needed some extra coding. For this, we would add some statements with another method goto(goto is bad programming practice and was only used in this situation for its simplicity). We also tried to improve upon the logic so that the switch can start and stop the traffic light signal. There are a file and a photo of our last source code in the repository.


