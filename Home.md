# Intro
Apart from the ESP8266 modules being hardware marvels, with the recent appearance of the Arduino IDE, this hardware/software combination is a winner which is going to revolutionize IoT.

Having wifi, a 80MHz processor, 200k flash and 32k RAM and albeit limited I/O - all for $5 - hell why not buy a bucket full of them - for many applications the ESP module easily replaces the Arduino, Raspberry Pi and Beaglebone.

Some of the languages that have been ported to the ESP (eg micropython, LUA etc) are OK, but for a platform to be really good it has to be accessible - and what better platform than the Arduino IDE?

The problem is that the ESP documentation is not yet that comprehensive  - but it is improving by the day - if not hour.

This wiki is an attempt to clearly and simply document using the ESP module with Chris Fraser's Development board - under the newly announced [Arduino IDE](https://github.com/esp8266/Arduino)
# Getting started
I was first alerted to this ESP Arduino IDE by Alasdair Allan [Maker](http://makezine.com/2015/04/01/esp8266-5-microcontroller-wi-fi-now-arduino-compatible/) article. Although well written I found it fairly wordy so I will attempt to condense it down to a number of clear steps.
This how-to will unashamedly assume you are a Mac fanboy and have Chris Fraser's development board or similar.

* Download the [prebuild Arduino release](https://github.com/esp8266/Arduino/releases) from GitHub.
* Unzip it and copy the Arduino directory into your Mac Applications folder. No need to overwrite your already existing Arduino app - just rename that eg ArduinoOLD.
* Now connect the ESP board to your 3.3V FTDI adapter - NB it must be 3.3V! The connections are fairly obvious: GND-GND, 3.3V-3.3V, RX-TX, TX-RX. I did worry that the FTDI couldn't deliver enough current - but it seems to be fine.
* Run your new Arduino app and Select “Generic ESP8266 Board” from the Tools → Boards menu, and the serial port your board is connected to from the Tools → Ports menu. Finally select “esptool” from the Tools → Programmer menu.
* Now, in the Arduino app, go to the menu File → Examples → section and you will see a number of ESP?? examples. Choose the ESPwebserver file. At the top of the file, edit in your wifi's SSID and Password.
* Now select verify as usual - low and behold, ut compiles with no errors.
* Now, the tricky part: **push AND HOLD DOWN** the PGM microswitch. Then push the reset switch and release it to pit the ESP into _Download mode_. Now select Upload on the Arduino app - keeping the PDM switch depressed. The dots will apepar on the Arduino console and after a while it will declare "Download complete". Only now should you release the PGM button. Finally push the Reset button and wait.
* At this stage you can confirm that the ESP has successfully logged onto yoir local WiFi by runnin a LAN scanner program such as LanScan. This will also tell you the ESP's allocated IP address.
* NOW (drum roll) browse to that IP address and you should see a very exciting: **hello from esp8266!**
* Thank goodness it is the Easter weekend - who knows how many devices I will be able to build in the next 3 days.
* There is one problem though: Even though the correct baus rate (115200) has been selected, there does not seem to be any serial output as the ESP services its HTTP request - any ideas?







