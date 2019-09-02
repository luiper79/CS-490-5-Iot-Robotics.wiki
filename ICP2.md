# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>
  For this project our group was conform of 4 students(Luis Usseglio, Tonderia Kambarami, John Purk, and Bader Reed). The project was a IoT Heart Beat Monitoring over Internet using Arduino, LCD screen, pulse sensor and ThingSpeak website to upload and compare our results.

# **2)Objectives.-**<br/>
  These project consisted of three parts and a bonus part as follow below:<br/>
  ### Part 1:<br/>
   •Create a heartbeat module which should display heartbeats on LCD.<br/>
   •Change the delay between heartbeats and compare the results.<br/> 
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
   •When there is no finger on the pulse sensor the reading should be reset to zero. For example if the BPM drops below 50 or boosts above 300 the BPM rate should be reset to zero or you can make your own scenario according to your feasibility. 

# **3)Approaches/Methods.-**<br/>
For this project, we jump from simple things to more advanced things. For the first project, we had to connect a three-light circuit to the Arduino, and for this second project, we had to connect the Arduino to an LCD, wifi connection, pulse sensor, and load the readings in ThingSpeak for comparison. We had to connect all the components with the Arduino and with the Breadboard. For the Wi-Fi, we made a connection to the Arduino on the 3.3 volt pin. For the rest of the components, we used the 5 volt pin. We had to download and install a new library to work with the LCD. Our connections are shown in the circuit diagram. In the code, we added the LCD library and made two extra connections for the lights if the heartbeat changes to more than 170 or less than 100. These changes are shown in our source code which is attached in to the source code in the repository and just click on link below to open it.

[Source Code Link](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/SourceCode/ICP2_SourceCode.txt)

# **4)Workflow.-**<br/>
For this project, we divided the team into two groups of two. One group was in charge of the LCD connections and the other for the Wi-Fi and pulse sensor. Later, we all worked together on the code to run the device and connections.

# **5)Circuit Diagram.-**<br/>

<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/Diagram.png" width="1700" height="500">

# **6)Parameters.-**<br/>
None.
# **7)Evaluation.-**<br/>

1<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/1.jpg" width="1700" height="500">

2<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/2.jpg" width="1700" height="500">

3<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/3.jpg" width="1700" height="500">

4<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/4.jpg" width="1700" height="500">

5<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/5.jpg" width="1700" height="500">

6<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/6.jpg" width="1700" height="500">

7<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/7.jpg"  width="1700" height="500">

8<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/8.jpg"  width="1700" height="500">

9<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/9.jpg" width="1700" height="500">

10<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/101.jpg" width="1700" height="500">

11<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/111.jpg" width="1700" height="500">

# **Project Video:**<br/>

[![ Link for Video # 1 Project 2](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/357280615)

[![ Link for Video # 2 Project 2](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/357147561)

# **8)Conclusion.-**<br/>
In conclusion, I had a lot of fun with this project. We had many challenges, but in the end, we managed to make all the parts work and finish all the objectives of the project. All results are shown in the videos, code, and in the photos that were attached to the ICP2 wiki.