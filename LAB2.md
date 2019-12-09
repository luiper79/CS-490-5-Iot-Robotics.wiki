# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **Introduction**<br/>
For this Lab 2 project our group was conform of 4 students(Luis Usseglio, Tonderia Kambarami, Tarik Salay, and Bader Reed). The objective of this lab was to build a raspberry pi based program to detect keywords from live streaming audio. The system will detect the keyword and display how many times it was repeated on the screen. Our system didnt read words from a wav file but rather live audio from a microphone. Completing the bonus

# **Objectives**<br/>
* Build a raspberry pi based program for speech recognition
* Allow for user to prompt keywords to parse
* Allow for live audio streams from microphones to be determined
# **Approaches/Methods**<br/>
We used python libraries to complete this LAB. This allowed us to develop the application on a laptop and port it to the raspberry pi. This is because all we needed to do was to install the libraries on python and run the code through Thonny IDE. Speech to text is very straightforward when utilizing Speech_Recognition and Pyaudio libraries so development was trivial. Porting to the raspberry pi was also trivial since the Speech_Recognition and Pyaudio libraries are native to the raspberry pi. All that is needed is a compatible microphone plugged into the raspberry pi and to run the program from the command line. Below the is a link for a our source code:<br/><br/>
[Source Code Link](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB2/SourceCode/SourCodeLAB2.txt)
# **Workflow**<br/>
Develop Program on Pycharm IDE on PC
Port program to Raspberry Pi
Run program on Raspberry Pi
# **Evaluation**<br/>
Below you will find a image of our code running:<br/>

![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB2/SourceCode/Image1.png)

# **LAB Video**<br/>

[Lab 2 video](https://vimeo.com/378198308)

# **Conclusion**<br/>
This lab was very straightforward, all that was required was to write a script using the python libraries which can be easily ported to the raspberry pi. They can be run natively on the raspberry pi through the IDE with an microphone plugged into the USB.