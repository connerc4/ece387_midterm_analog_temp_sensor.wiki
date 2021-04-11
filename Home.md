> # Analog Temperature Sensor (TMP36)

* ## Introduction
         
For this project I wanted to replicate how temperature is measured and recorded in warehouses or factories. Companies use these sensors in order to find the average temp or measure the difference between two areas. This is an important thing to consider, especially when a product is sensitive to drastic changes in climate or needs to be stored in a specific range. 

* ## Description

When the code is uploading to the board, the LCD shows a main menu describing what each button does. Pressing either button initiates analog readings to be taken of the temperature by the sensors. This value is averaged and is converted into either Celsius or Fahrenheit depending on the button pressed. The temp is displayed for 5 seconds, then the menu comes back.

* ## Setup
For this project I used:
> * Arduino Uno (Atmega328p)
> * 3 TMP36 sensors
> * 2 Push buttons
> * LCD screen
> * 10k Potentiometer
> * 1 220 Ohm Resistor
> * 2 10K Ohm Resistor
> * 2 Breadboards
> * Jumper wires

The LCD and buttons are connected how we had them in our previous labs. The TMP36 sensors are connected to the analog pins. In the repository, I included the schematic diagram for the project ("diagram.pdf"). If you want to set this up yourself just note the code uses analog pins 1, 3, and 5 for the temp sensors.

* ## ADC

The most challenging part of the project was getting the ADC operations to work correctly. There is a lot of bit shifting involved with a couple different registers. Functionality that requires shifting includes clock speed, enabling ADC, starting the conversion, and pin selection. Incorrectly implementing the ADC caused me some trouble in the form of getting a 0 value for every reading. After a good amount of research, I was able to understand it better and got it running.

* ## Calibration

Another factor to consider is the accuracy of the sensor. When I began testing, I noticed the temp values were off by a good amount each reading. Usually by 10 degrees for Fahrenheit and 30 degrees for Celsius. To accommodate for this I altered the formulas used for converting the ADC value to the temperature. Readings are now much more accurate ranging from about +/- 3 degrees for error.

* ## Sources
ADC operations:
* https://sites.google.com/site/qeewiki/books/avr-guide/analog-input
* https://forum.arduino.cc/index.php?topic=331840.0
* https://youtu.be/51QJ_WHN7u0
* https://www.avrfreaks.net/forum/reading-multiple-adcs-clearing-bits
* http://echachik.blogspot.com/2014/08/avr-tutorial-adc-analog-to-digital.html

TMP36: 
* https://learn.adafruit.com/tmp36-temperature-sensor
* https://bc-robotics.com/tutorials/using-a-tmp36-temperature-sensor-with-arduino/