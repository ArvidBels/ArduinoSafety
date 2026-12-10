# ArduinoSafety
A rep to hold my project where I learn about security and embedded technology

My plan is to connect my Arduino r4 to the internet, and publish some sort of sensor data from this.
Afterwards, I will on another PC scan the network data, and see if I can intercept the data from my arduino.
From there, I will work to secure my arduino from that type of interception.
After that, see in what other way I might access my arduino data unauthorized, and secure myself from that, and in that way teach myself about security within embedded technology, piece by piece. 

My plan is to use AI to help me structure the work, so I know what path to go, but make sure all my actual code is from non AI-sources.

Day 1:
Ive completed a course in Digital Systems and Microcontrollers at Høyskolen i Østfold (https://www.hiof.no/studier/emner/iio/itk/2026/host/itd13019.html), where I was taught how to use an Arduino offline, where I only published the sensor data to the Arduino IDE or a display connected directly to the Arduino.
My first course of action is to find a suitable sensor for my arduino, something where I can measure (light, temperature, something). I need to connect this to my Arduino, make sure I understand how it works, and publish it locally first.
Step two is connecting my Arduino to wifi (Ive never done this so far), and from there, find out how to publish this data to a suitable place, where its through network traffic. 

I found a DHT11 sensor, that can read temperature and humidity. I added a script that reads those two measurements, and prints to serial monitor.
The script I created was from an example script in the library, but I took out the fluff I didnt need like measurements in farenheit, and perceived temperature.

