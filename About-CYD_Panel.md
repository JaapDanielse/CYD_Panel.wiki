## Credits
CYD_Panel was created by Jaap Daniëlse<br>

Functional, Application design, Development and Documentation: Jaap Daniëlse<br>
C++ and Object structure advice: Tim Daniëlse<br> 
Documentation review: Floor Daniëlse<br>

© 2026, J.C. Daniëlse, Published under GPL-3.0 License<br>

## In the beginning
...there was VirtualPanel running on Windows and providing a small control and display panel for a usb connected device.<br>
Then came the Cheap Yellow display, and it seemed a perfect basis to develop something similar but as hard panel rather than a virtual one.<br>
So I did some experiments with the CYD and found that the LVGL library gives pretty results but also makes big claims on the memory and performance.<br>
Then I tried to build a very simple panel using just the TFT_eSPI library by Bodmer (which is also used underneath LVGL).<br>
This worked fine for me, was relatively small and fast enough. So I transformed my small panel into an C++ library with Objects for each of the UI components in the panel.<br> This was OK but when I ran a somewhat more demanding user application on it, the panel became sluggish.<br>
Having two cores on the ESP-WROOM-3, I moved the panel to core 0 and left the user application on core 1 with a send / receive mechanism in between.<br>
This worked just fine.<br>

Then there was ESPNow. It was there long before but I never did anything with it.<br>
It occurred to me that it would be great to have the possibility of using the panel as a remote control over another MCU.<br>
So I figured out how to setup ESPNow to do a broadcast and auto-pair connection from a library to be used on the remote client.
This succeeded quite well. So now it is real easy to setup remote control of an experiment without a lot of breadboard wires.<br>
I managed to get this working on ESP8266 and Arduino Nano ESP32 as well.<br>

## Testing
For testing I have a number of Cheap Yellow Displays of the same makeon the panel side.<br>
On the Panel-Client side I used ESP32C3 Super Mini, ESP32D DevModule, ESP32 D1 mini, Arduino ESP32S3 Nano, ESP8266 D1 Mini and ESP12F DEVKIT V3<br>

On release I test with the latest version of the Arduino IDE and the latest version of the Used libraries.<br>
My test software is the Q_Panel_Demo example and its ESPNow equivalent which both use most of the available functionality.<br>
Furthermore I test all of the available examples.<br> 

## Next versions
Having covered the most important functionality I decided to put this on-line.<br>
I still have some ideas for future versions though:<br>

* Panel Timer(s)
* Icons
* User Layout
* Input screen
* SD card file handling
* Graph Draw 
* ...

Please contact me if you favor one of the idea's on the list or have additional ideas.<br>


<img width="640" alt="IMG20260502204912" src="https://github.com/user-attachments/assets/8dbee15c-cc4f-4e1c-b30f-b0b77a122d40" />





<img width="640" alt="IMG20260502204912" src="https://github.com/user-attachments/assets/374768a7-f9f7-48fd-b4c3-4792fe8ba230" />



