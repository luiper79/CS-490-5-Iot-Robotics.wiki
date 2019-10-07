# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>
For this project, our group was conform of 3 students(Luis Usseglio, Reed Bader, and Tarik Salay). The project consisted of Building Node-RED Node and Interfacing Arduino with Node-RED
# **2)Objectives.-**<br/>
• Node Properties: Some general  principles  to follow when  creating new nodes. <br/><br/>
1.Nodes should:be well-defined  in their purpose<br/>
2.Nodes should:be simple  to use,  regardless  of the underlying  functionality<br/>
3.Nodes should:be forgiving  in what types  of message  properties  it accepts<br/>
4.Nodes should:be consistent  in what they send<br/>
5.Nodes should:sit at the beginning,  middle  or end of a flow -not all at once<br/>
6.Nodes should:catch errors<br/>

# **3)Approaches/Methods.-**<br/>
We integrate the block code with node red, and got the SensorTag to sent data for each of its sensors. SensorTag is a Bluetooth LE device hosting the following sensors: Humidity and Temperature, Ambient & IR Temperatures, Barometric Pressure, Accelerometer, Gyroscope, Magnetometer, and a Luxometer. The readings from these sensors will be sent as a JSON object payload with the sensor name appended to the topic provided:

Humidity - { topic: [topic_prefix]/humidity , payload: { temp: 21.2, humidity: 88} }
Temperature - { topic: [topic_prefix]/temperature, payload: { ambient: 21.2, object: 33.0 } }
Barometric Pressure - { topic: [topic_prefix]/pressure, payload: { pres: 1000 } }
Accelerometer - { topic: [topic_prefix]/accelerometer , payload: { x:0.0, y:9.8, z:0.0 } }
Magnetometer - { topic: [topic_prefix]/magnetometer , payload: { x:0.0, y:0.0, z:0.0 } }
Gyroscope - { topic: [topic_prefix]/gyroscope , payload: { x:0.0, y:0.0, z:0.0 } }
Luxometer - { topic: [topic_prefix]/luxometer , payload: { lux: 212 } }
Buttons - { topic: [topic_prefix]/keys , payload: { left: true, right: false} }

# **4)Workflow.-**<br/>
For this project, we decided to work with our own computers, and try to find a way to build a workable code. We were helping each other and comparing our solutions until we come up with a final solution for all the objectives.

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



