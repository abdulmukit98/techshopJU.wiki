Welcome to the swe wiki!

In this course we will create a home appliance monitoring system based on Android application. This Application help the user to get access to his home appliance. <br>
This project have two basic parts. the peripheral part and software part. The peripheral part include different microcontroller (Arduino UNO, MEGA, DUE, NANO, ESP8266 NodeMCU ) which is used to get connected with different appliances and sensors in the house.
The software part consists of Mobile Application that used to monitor the devices condition. <br>

User needs to login and verify his ownership. The he will be provided the access of his home appliance. The APP will communicate through Bluetooth API with the microcontroller. Arduino will get connected with Bluetooth communication module HC05. <br>
After user logged into the system, it requests to pair with Arduino HC05.  Then user can communicate with peripherals. User send signal to peripherals.
Based on the signal, Peripherals decide what to do with the appliance connected with it.
Different types of peripheral can be used, such as Arduino UNO, DUE, NANO, ESP8266 (NodeMCU).
These peripheral devices is based on micro-controllers. Such as Arduino UNO is centralized with ATMEGA328P micro-controller.   <br> 
Micro controller connected with AC appliance such light, fan , power outlet through RELAY module, User also get temperature and Humidity through difference sensors as DHT11/ DHT22.



