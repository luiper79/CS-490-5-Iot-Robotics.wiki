# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>

For this project our group was conform of 4 students(Luis Usseglio, Tonderia Kambarami, John Purk, and Bader Reed). The project consisted of creating our own weather station to monitor House temperature.

# **2)Objectives.-**<br/>
  These project consisted of three parts and a bonus part as follow below:<br/>
  ### Part 1:<br/>
 Assemble the following sensor according to schematics given in the lecture presentation slides:
   •Temperature sensor Module.<br/>
   •Barometer Module.<br/>
   •Light sensor module.<br/>
   •UV sensor module.<br/>
   •Dust sensor module  separately.<br/>
   •Display results in IDE monitor.<br/>
  ### Part 2:<br/>
   •Connect Wifi Module which should be able to transmit the data to cloud.<br/>
   •Using ThingSpeak API key, try to fetch the sensor data.<br/>
   •Using ThingSpeak, visualize the data.<br/>
  ### Part 3:<br/>
   •Integrate project 1 with the current.<br/>
   •If the heartbeat goes above 170, the red LED light should blink.<br/>
   •If it drops below 100, the green light should blink.<br/>
   •Have three functioning buttons. One to to reset, one to turn it off, and one to turn on the LCD.<br/>
  ### ICP Bonus Points:<br/>

# **3)Approaches/Methods.-**<br/>
We used a bread board to connect the 3 LEDs and switch to the Arduino, all 4 components required resistors to adjust the amps from the 5V power source ( 270 Ohm resistors for the LEDs, and 10 KOhm resistors for the switch). 

# **4)Workflow.-**<br/>
We then used the Arduino IDE to code the logic for the LEDs. Altering the source code provided to us for this ICP. During the LOW (Off) switch state we set all the LEDs to a HIGH (on). Then once the switch state is changed to HIGH (on) we toggle through each of light on then off using delays and the digitalWrite method native to Arduino. We use the goto method to loop this process indefinitely. 

# **5)Circuit Diagram.-**<br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/images5.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/image6.jpg)

# **6)Parameters.-**<br/>
None.
# **7)Evaluation.-**<br/>
**A photo of our code can be found below.**

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/SourceCode.png)

<br/>**Images of our set up and how we connected the Arduino board and the breadboard with the resistors and switcher can be found below.**<br/><br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/image1.jpeg)


![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/image3.jpeg)


![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/image4.jpeg)

# **Project Video:**<br/>

[![ Link for Video Project 1](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/355668012)

# **8)Conclusion.-**<br/>

This ICP was the first one of this semester, and it was fun. I didn't have any earlier experience with Arduino, and I really enjoyed it. This ICP was more about familiarizing ourselves with the Arduino interface, the bread board and components, as well as the logic involved in manipulating the ICPs. We had to connect the Arduino board, which is a microcontroller motherboard, to a bread board. A microcontroller is a simple computer that can run one program at a time, over and over again.  After we connected all the components together, we had to work in the Arduino Ide. We were provided with source code that had some syntax error, and that needed some extra coding. For this, we would add some statements with another method goto(goto is bad programming practice and was only used in this situation for its simplicity). We also tried to improve upon the logic so that the switch can start and stop the traffic light signal. There are a file and a photo of our last source code in the repository.


