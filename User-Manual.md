# Content
* Purpose
* Audience
* Scope
* Guide
* Getting Started (Developers)

## Purpose
Over 5000 land mine related casualties and injuries are reported every year, a majority of these being innocent civilians living their day to day lives, this presents a large humanitarian issue which must be dealt with. SafeSweeper is a creative and innovative solution of detecting mines in a harmful environment to ensure the utmost security and safety for the innocent civilians but also the defusal team. This allows SafeSweeper to replace any potentially dangerous interactions for humans or animals with the land mines, as SafeSweeper is an affordable, compact, and remote-controlled car which has been designed to offer the most out of its built-in functionalities: traversing a specific area, avoiding obstacles, and reporting the coordinates of found mines back to the operator, and would facilitate safer disposal of land mines.

## Audience
The target audience is professional organisations that handle land mine diffusion and disposal. We understand that these professionals have already acquired the necessary knowledge on how to safely deal with the situation. With our easy to learn interface and product, these professionals can utilize it to their advantage and improve their level of productivity almost instantaneously.

On the other hand, we discourage inexperienced individuals such as casual civilians to purchase our products even if their lives are affected by the land mines. Instead, they should contact the appropriate organisations and inform them of any potentially unexploded mines they have stumbled upon.

## Scope
During our design process, we focused on the essential features that were vital to making SafeSweeper a reliable and efficient product. As a result, these functions will be included:
1.	Android support.
2.	Manual control from application.
3.	Automatic obstacle avoidance facilitated by an ultrasonic sensor attached to the vehicle.
4.	The vehicle is equipped with a GPS module that returns a live location to the application.
5.	The vehicle is equipped with a RFID reader that constantly scans for RFID tags. 
6.	Upon detecting a RFID tag, coordinates of the tag are immediately sent to the application.
7.	Autonomous driving allowing to cover large areas without human interaction
8.	A protective case for the vehicle to withstand natural elements.

Also, during our design process, we stumbled upon certain features that would be beneficial but not crucial as they were out of scope. These features being:
1.	Apple support.
2.	Sound alert from the vehicle, upon detecting a RFID tag.
3.	Visual alert represented as a red LED from the vehicle, upon detecting a RFID tag.

## Guide
  ### Bluetooth Connection
![Screenshot_1](https://user-images.githubusercontent.com/43146257/58753616-35a46980-84c2-11e9-93f4-8d324da21d55.png)
![Screenshot_2](https://user-images.githubusercontent.com/43146257/58753617-3a691d80-84c2-11e9-856a-fac05dc86595.png)
![Screenshot_3](https://user-images.githubusercontent.com/43146257/58753618-3c32e100-84c2-11e9-8e6b-cf69d6fd1916.png)
  ### Controls & Map
![Screenshot_4](https://user-images.githubusercontent.com/43146257/58753959-eb25eb80-84c7-11e9-85b1-da49dbcb7265.png)
![Screenshot_5](https://user-images.githubusercontent.com/43146257/58753960-eb25eb80-84c7-11e9-8955-68268716f69b.png)
![Screenshot_6](https://user-images.githubusercontent.com/43146257/58753961-eb25eb80-84c7-11e9-937e-0f5f17d33cd8.png)
![Screenshot_7](https://user-images.githubusercontent.com/43146257/58753962-eb25eb80-84c7-11e9-9e9c-e228bfb69835.png)

## Getting Started (Developers)

* Setup the Android environment


   1. Install the IDE for the Android application, [Android Studio](https://developer.android.com/studio)

   2. Install the necessary libraries, first being [GSON](https://github.com/google/gson)- A Java serialization/deserialization library to convert Java Objects into JSON and back

   3. Install [Google Maps SDK](https://developers.google.com/maps/documentation/android-sdk/intro) - To implement a google map in application

   4. Install [Mockito](https://site.mockito.org/) - Mocking framework for java unit tests

* Setup the Arduino environment


   1. Install the IDE for the Ardunio application, [Arduino IDE](https://www.arduino.cc/en/main/software)

   2. Install the necessary libraries, first being [smartcar](https://github.com/platisd/smartcar_shield)- Library for Arduino based vehicles

   3. Install [RFID-RC522](https://github.com/song940/RFID-RC522) - Library for the RFID-reader
