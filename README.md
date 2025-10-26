How to build a basic project (using Arduino IDE)
* Hardware: You need an ESP32 development board and a micro USB cable. 
* Software:
Set up your Arduino IDE for the ESP32. 
Load the built-in example sketch: File > Examples > WiFi > WiFiScan. 
Connect the ESP32 to your computer via USB. 



Functionality:
* The sketch will scan for networks and print the results to the serial monitor, showing SSIDs and RSSI values. 
* The WiFi.scanNetworks() function performs the scan and returns the number of networks found. 
* You can then use functions like WiFi.SSID(i) and WiFi.RSSI(i) to get the details for each network. 
