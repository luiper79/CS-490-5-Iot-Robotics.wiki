# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>

For this project our group was conform of 4 students(Luis Usseglio, Tonderia Kambarami, and Bader Reed). The project consisted of creating our own weather station to monitor temperature, humidity, UV light, air quality (how much dust is in the air), and the air pressure. All the data from the sensors should be uploaded to the website ThingSpeak, to be compare it.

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
   •Connect LCD with each component  and display resultsConnect WIFI with each module.<br/>
   •Transmit  the results for individual modules to ThingSpeak Server separately.<br/>
   •Visualize  the results  in Mobile.<br/>
  ### Part 3:<br/>
   •Integrate all of the modules together and the complete circuit should be able to transmit the data to ThingSpeak for visualization.<br/>
  ### ICP Bonus Points:<br/>
   •The bonus part will be announced in the class according to class progress in the specific ICP or ICE.<br/>

# **3)Approaches/Methods.-**<br/>
We tested each sensor separately first, so we could make sure everything was working properly. After, we connected all sensors together, so we could upload the data to the website ThingSpeak. 
# **4)Workflow.-**<br/>
We split our group into 3, one worked on completing the code, other one worked on connected different sensors, and the third one was helping with with both code and connections. We then came back together at the end and put our results together. Photos of our work are shown below on the evaluation part and a video for the ThingSpeak data upload. Also, there is a link to the source code below.

[Source Code Link](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Source%20Code/ICP3.txt)

# **5)Circuit Diagram.-**<br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Temperature.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/DHT22-PinOut_Temperature.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/schematics_2_Dust.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Schemetics_UV.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Sketch_Dust.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/SketchBarometer.jpg)

# **6)Parameters.-**<br/>
None.
# **7)Evaluation.-**<br/>

<br/>**Images of our set up and how we connected the Arduino board and the breadboard with the Sensors, cable connections, and resistors can be found below.**<br/><br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board1.jpeg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board2.jpeg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board3.jpeg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board4.jpeg)


# **Project Video:**<br/>

[![ Link for Video Project 1](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/358702949)

# **8)Conclusion.-**<br/>

We didn't manage to complete the whole ICP. We ran into the same issues as last time, which is connecting the WiFi to the WiFi hotspot from our phones. We did not manage to test out our setup on a home WiFi network this time due work constraints. We did manage to connect all of the components to the Arduino and show the results on the LCD. With the exception of the Barometer (because the sensor was broken, and there was only one working sensor in class) and the UV sensor (time constraints of the class). All im not the happiest with our results, as the road blocks which we spent the most time on was the WiFi and connecting to the ThingSpeakServer, like the majority of the class. I think if we continue to use the Wifi Sensor we need to find out why it is unable to connect to various WiFi hotspots in the class so that we don't end up spending hours troubleshooting something which may infact not be possible to do.

