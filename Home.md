# Technologies de la fête -- _Faire ensemble est mieux_

## LF : Beta testers for the CV Clock Out

## Server : 
* Ableton Link enabled ESP32 midi clock and midi data server that connects to your modular or midi instruments. 
* As stand-alone can act as an Ableton Link midi clock start/stop module. 
* Sends midi note info, and CC messages (saves and recalls sequences) as well as midi clock, BPM and step indicator. TRS format.
* 3 CV Outputs ! CV Trigger works, CV Clock Out seems to work, need someone with a CV sequencer module to help test it. 
 
Basic operation :   
<img src="https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_basic_op.png" width="500">
<img src="https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_server_CV.JPG" width="500">



Sensor input configuration :   
<img src="https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_sensor_op.png" width="500">
<img src="https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_ecosysteme.JPG" width="500">



## Client : 
* Ableton Link enabled ESP32 modular sequencer that sends midi data to the server. 16 steps, up to 4 bars, choose midi note, bar, channel, note duration, mute and reset. Hold the pad to select the corresponding function.

[Short video demo ](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/link_tdlf_client.mp4)
[Playing together](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/link_tdlf_demo.mp4)
[On Youtube]  (https://youtu.be/PumZxMrdcCg)
![Wireless sequencer Ableton Link client](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf.gif)
Press and hold to select different functions : note number, bar length, midi channel, note duration, mute or reset.

# Node Ableton Link Sequencer![link_tdlf_client_assembled](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/link_tdlf_client_assembly.png)

# Node Ableton Link Javascript client to join the jam with phones [![Node Ableton Link Javascript client to join the jam with phones](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_js_client.png)](https://youtu.be/1P0QprrkzFk)

## Connecting the "Technologies de la fête" to your wireless network : 
0. Make sure your network is 2.4G, the ESP32 WiFI will not connect to a 5G network (D-Link works, Google nest doesn't)
1. Get [ESP-Touch](https://www.espressif.com/en/products/software/esp-touch/resources) for Android or iOS 
2. Connect your phone to your network, turn on the tdlf, open the app and enter the SSID password [ESPTOUCH SCREEN](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/ESPTOUCH.PNG) (press confirm)
3. Restart the tdlf, a 'Link!' message will appear briefly along with the IP address during the boot sequence when connected 
4. Tip : you can connect the tdlf to the Arduino serial monitor (baud rate 115200) to get serial messages



### TODO : 

* Update esp-idf to version 4.3.1 and Link 3.0.3
* Add a send of the mtmss[] array to a node-AbletonLink server 
* Establish a connection between the node-AbletonLink server and Freeliner (for a video mapping of the sequences)
* Export the mtmss[] array to a webpage for safekeeping
* Consider using the Arduino midi library -> https://github.com/FortySevenEffects/arduino_midi_library
* Cleaning and organizing the code, it's a flat file.
* Make music and more technologies de la fête

* (done) Add the code to send out Gates and triggers to the CV outputs
* (done) Add an expressive sensor interface able to send continuous 'CC' data in order to control envelopes
* (done) Hardware - Add a CV clock out and modify the midi input to adopt a 1/8" stereo input (in line with a modular system) (Adding opto isolators + diodes for protection of the ESP32
* (done) Adopt a more standard 10 pin modular power connection (adding a voltage regulator to obtain our 5v from the rack)
* (done) Save the sequences for further recall and retrieval (possibly other selectors on the tdlf server interface)
* (done) Add user feedback when sequences are loaded or saved
* (done) On the tdlf server, show the number of clients connected.
* (done) Add note length selector
* (done) Test the lead base array and corresponding notes.
* (done) Better UI for the buttons, implement short touch vs long touch as currently selecting the options also adds a midi note
* (done) Since this is socket based, a phone version of the client would enable others to join the jam
* (done) Investigate why, play sometimes stops when a new sequencer connects or sends.  Restarts once a sequence is sent anew. (It's the midi channel that changes, need to fix functions entry)
* (done) Solve the LEDinDicator() declaration
* (done) SmartConfig with ESPTouch app
* (done) Broadcast routine from the client at the start
* (done) Making sure the WiFi discovery routine works
* (done) Handling 8 arrays
* (done) Review of options routine, it makes sequencers lose a step.
* (done) Better integration of the LEDs, currently off a step 
* (done) LED[0] flickers, LEDs 4 and 5 linked. 

The tdlf are based on the ESP32 Ableton Link port by Mathias Bredholt https://github.com/mathiasbredholt/link-esp

LEDS driver from https://github.com/leonyuhanov/ESP32APA102Driver (thank you!)





