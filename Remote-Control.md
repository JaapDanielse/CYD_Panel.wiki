<img alt="CYD_Panel_ESPNow Banner" src="https://github.com/user-attachments/assets/7ec4566f-d60f-4f40-9514-9ab36c3b1368" /><br>

**Using the CYD_Panel_ESPNow library and a connection sketch the Panel can be used as a remote control.**<br>
You can download the CYD_Panel_ESPNow library here [CYD_Panel_ESPNow](https://github.com/JaapDanielse/CYD_Panel_ESPNow).<br>

To avoid confusion let's call the CYD_Panel "Panel" and the MCU using the Panel the "Panel-client".<br>

### On the Panel
To setup for remote use the panel must be loaded with the AA_ESPNow_Connection.ino sketch.<br>
You can find this sketch in the CYD_Panel_ESPNow examples.<br>
When you load this into the panel it will startup showing a message it is waiting for a connection on channel 1.

### On the Panel-client
To start on the Panel-Client you can load any of the examples from the CYD_Panel_ESPNow examples.<br>
These are the same examples as the ones in the CYD_Panel with the difference that they use the CYD_Panel_ESPNow library in stead of the CYD_Panel library.<br>
This is also the only thing that needs to change when developing for a remote connection.<br>

### ESPNow (Wifi) channel
Default the channel used is channel 1. You may want to set a different channel.<br>
This <i>must be set to the same channel</i> on both the Panel and the Panel-client.<br>
On the Panel side you can change the value of `const int WiFiChannel = 1;` in the AA_ESPNow_Connection.ino just below the #includes.<br>
On the Panel-client side you must add `WiFiChannel = <your channel>;` within `Setup()` before `Panel.begin()`.<br>
The available channels are 1 - 14 where 14 is not legal in some countries (including Europe).<br>

**_Example:_**
```C
setup(){
  WifiChannel = 6;

  Panel.begin();
}
```
You can also find this construction in the CYD_Panel_ESPNow/examples in the Q_Panel_demo.ino example.<br>

### Debugging
If you have connection problems, it may help to activate the serial output and monitoring what happens in the console.<br>
Adding `Serial.begin(115200);` in `setup();` will show ESPNow connection info and errors on the Arduino IDE console.<br>

**_Example:_**
```C
setup(){
  Serial.begin(115200);
  Panel.begin();
}
```
You can also find this construction in the CYD_Panel_ESPNow/examples in the Q-Panel_demo.ino example.

NOTE!<br>
When working with ESP32 and WiFi I found that information on channel and station setup on ESP32 is (sometimes?) retained over software changes.
When this happens try setting "Erase All Flash Before Sketch Upload" to"Enabled". You will find this setting under tools after selecting the correct board.<br>

### Connection behavior
When the CYD_Panel is switched on it waits for a connection on the channel set.<br>
When the client is started sends a pairing request.<br>
If the Panel receives a pairing request with the right version id. It responds with a pairing request back to the client.<br>
The Panel and client are now paired.<br>
The panel will only connect with this client until it is reset.<br>
The paired client may be reset or reloaded and will reconnect directly after boot.<br>
This prevents (most) unwanted connections when working with multiple pannels.<br>

### Testing
The CYD_Panel_ESPNow software has been tested on:

* ESP WROOM 32
* ESP32 C3 Super Mini
* Arduino Nano ESP32
* ESP8266 D1 Mini
* ESP8266 12F Devkit

If you have used the software on another ESP32 type I would be grateful if you let me know how it went. And of course if you find problems with it too!



