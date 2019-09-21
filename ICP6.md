# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>
For this project, our group was conform of 3 students(Luis Usseglio, Kavin Arumugan, and Tonderia Kambarami). The project consisted of connecting NodeRED with sensortag and visualizing the data.
# **2)Objectives.-**<br/>
• Perform all examples that are taught during the lecture.<br/>
• Create a node-red flow of your choice which should combine all the flows that are done during lecture-4 and lecture-5. The use case designed should be usable and must make sense at the end of deployments. Include all theflows e.g RBE, HTTP, Weather, Change etc<br/>

# **3)Approaches/Methods.-**<br/>
We used a bread board to connect the 3 LEDs and switch to the Arduino, all 4 components required resistors to adjust the amps from the 5V power source ( 270 Ohm resistors for the LEDs, and 10 KOhm resistors for the switch). 

# **4)Workflow.-**<br/>
We then used the Arduino IDE to code the logic for the LEDs. Altering the source code provided to us for this ICP. During the LOW (Off) switch state we set all the LEDs to a HIGH (on). Then once the switch state is changed to HIGH (on) we toggle through each of light on then off using delays and the digitalWrite method native to Arduino. We use the goto method to loop this process indefinitely. 

# **5)Circuit Diagram.-**<br/>
None.
# **6)Parameters.-**<br/>
None.
# **7)Evaluation.-**<br/>
**A photo of our code can be found below.**

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/SourceCode.png)

<br/>**Images of our set up and how we connected the Arduino board and the breadboard with the resistors and switcher can be found below.**<br/><br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP1/Documentation/image1.jpeg)


# **Project Video:**<br/>

[![ Link for Video Project 1](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/355668012)

# **8)Conclusion.-**<br/>



