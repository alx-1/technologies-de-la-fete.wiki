# Installing the development environment

1. [Download and Install the ESP-IDF (v.4.3.2)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html#get-started-set-up-tools)
2. [Download and Install Ableton Link (v.3.0.3)](https://github.com/Ableton/link)
3. [Download the Technologies de la fête](https://github.com/alx-1/technologies-de-la-fete)
4. If required, Run 'idf.py menuconfig' (configure partitions, TarableSSD1306, ESP32 Tick and frequency, NVS)
![Partitions](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_dev_partition.png)
![TarableSSD1306](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_dev_tarableSSD1306.png)
![Tick clock](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_dev_tick.png)
![ESP32 Frequency](https://github.com/alx-1/technologies-de-la-fete/blob/master/images/tdlf_dev_ESP32.png)
5. Compile and upload the code : 'idf.py -p /dev/cu.SLAB_USBtoUART flash monitor' 
6. You need to press the reset button at the back of the ESP32 for the upload to work
7. Make music 
