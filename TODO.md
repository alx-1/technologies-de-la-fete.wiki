* Correctly implement the random mode
* Find out how to send an entire sequence from the server to another application for a connection between tdlf server and Freeliner (for a video mapping of the sequences)
* Switch to an event-based system for the touch buttons
* Send the clock and BPM as messages through UDP
* Add a send of the mtmss[] array to a node-AbletonLink server 
* Export the mtmss[] array to a webpage for safekeeping
* Consider using the Arduino midi library -> https://github.com/FortySevenEffects/arduino_midi_library
* Cleaning and organizing the code, it's a flat file.
* Make music and more technologies de la fête

* (doing) Move the config part to a .h file, actually split the code in : midi and link, wifi cfg, sockets, etc.
* (done) Move all wifi cfg events to a separate file
* (done) Add mDNS service
* (done) Receives OSC midi messages from sensor
* (done) Test the CV Clock out
* (done) Test the CV Pitch output from a sensor input
* (done) Update ESP-IDF to version 4.3.2 and Link 3.0.3
* (done) Add the code to send out Gates and triggers to the CV outputs
* (done) Add an expressive sensor interface able to send continuous 'CC' data in order to control envelopes
* (done) Hardware - Add a CV clock out and modify the midi output to adopt a TRS output (in line with a modular system) (Adding opto isolators + diodes for protection of the ESP32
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