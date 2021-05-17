# Technologies de la fête 
Faire ensemble est mieux

Based on the ESP32 Ableton Link port by Mathias Bredholt https://github.com/mathiasbredholt/link-esp

LEDS driver from https://github.com/leonyuhanov/ESP32APA102Driver (thank you!)

## Client : 
Ableton Link enabled ESP32 modular sequencer that sends midi data to the server. 16 steps, up to 4 bars, choose midi note and channel, mute, reset. Hold the pad to select the corresponding function

## Server : 
Ableton Link enabled ESP32 midi clock and midi data server that connects to your modular or midi instruments.  Sends midi note info as well as midi clock, BPM and step indicator.

[Short video demo ](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/link_tdlf_client.mp4)
[Playing together](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/link_tdlf_demo.mp4)
[On Youtube]  (https://youtu.be/PumZxMrdcCg)

![Node Ableton Link Javascript client to join the jam with phones](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_js_client.png)

![Wireless sequencer Ableton Link client](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf.gif)
Press and hold to select different functions : note number, bar length, midi channel, mute or reset.

![Wireless sequencer Ableton Link client](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_11_04_2021_TOUCH_UI%20v5.png)

![link_tdlf_client_assembled](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/link_tdlf_client_assembly.png)


![Ableton Link midi clock and note server](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_server.jpeg)


### TODO : 

* (almost done) Better UI for the buttons, implement short touch vs long touch as currently selecting the options also adds a midi note
* Save the sequences for further recall and retrieval (possibly other selectors on the tdlf server interface)
* Test the lead base array and corresponding notes.
* On the tdlf server, show the number of clients connected.
* Cleaning and organizing the code, it's a flat file.
* Since this is socket based, a phone version of the client would enable others to join the jam
* Make music and more technologies de la fête

* (done) Investigate why, play sometimes stops when a new sequencer connects or sends.  Restarts once a sequence is sent anew. (It's the midi channel that changes, need to fix functions entry)
* (done) Solve the LEDinDicator() declaration
* (done) SmartConfig with ESPTouch app
* (done) Broadcast routine from the client at the start
* (done) Making sure the WiFi discovery routine works
* (done) Handling 8 arrays
* (done) Review of options routine, it makes sequencers lose a step.
* (done) Better integration of the LEDs, currently off a step 
* (done) LED[0] flickers, LEDs 4 and 5 linked. 




