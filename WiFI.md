## Connecting the "Technologies de la fête" to your wireless network : 
0. Make sure your network is 2.4G, the ESP32 WiFI will not connect to a 5G network (D-Link model DIR-605L works, Google Nest doesn't)
1. Get [ESP-Touch](https://www.espressif.com/en/products/software/esp-touch/resources) for Android or iOS 
2. Connect your phone to your network, turn on the tdlf, open the app and enter the SSID password [ESPTOUCH SCREEN](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/ESPTOUCH.PNG) (press confirm)
3. Restart the tdlf, a 'Link!' message will appear briefly along with the IP address during the boot sequence when connected 
4. Tip : You can connect the tdlf to the Arduino serial monitor (baud rate 115200) to help troubleshoot with serial messages
5. Tip : You can turn an ESP32 into a WiFI Access Point "Arduino > Examples > WiFI > WiFIAccessPoint"
![Arduino WiFI Access Point screen capture](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_ESP32_WIFI_AP.png width="300")
![Success!](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_ESP32_WiFI_access_point.jpeg)

![My trusted 2.4 Ghz access point](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_wifi_mydlink.jpeg)



