
<img alt="CYD_Panel Banner" src="https://github.com/user-attachments/assets/459c2a90-07a5-4a62-9d36-7b05db95afc7" /><br>

# Cheap Yellow Display (remote) Experiment Control Panel
**Current release: _CYD_Panel V1.0.1 (July 2026)_** See: [ReleaseNotes](https://github.com/JaapDanielse/CYD_Panel/wiki/ReleaseNotes)<br>

[Getting Started](https://github.com/JaapDanielse/CYD_Panel/wiki/Getting-Started)<br>

CYD_Panel a Cheap Yellow Display UI toolbox for experiment control and display.<br>
It is a quick and dirty user interface for experiments and prototyping, avoiding breadboard wiring to setup basic controls and display.<br>

### Cheap Yellow Display
The Cheap Yellow Display is a board containing an ESP-Wroom-32 and a 2.8 inch TFT panel with touch screen.
The ESP32-Wroom has two cores and supports Wifi and Bluetooth.
It is sold for around €12,- on AliExpress. You can find it searching "ESP32 Arduino LVGL".<br>
<br>
<img width="611" height="177" alt="CYD_Front and Back" src="https://github.com/user-attachments/assets/29ce9f52-3461-482f-a51b-46a43aab366c" /><br>
_Several CYD-like boards are sold. To avoid problems: this is the board, CYD_Panel has been developed for._<br>

### CYD_Panel
CYD_Panel is a UI toolbox for Experiment Controle running on the Cheap Yellow Display.
Based on VirtualPanel, which runs on Windows, CYD_Panel provides easy implementable display and control functionality running on a cheap and readily available development board with an abundance of functionality on board.

CYD_Panel provides 4 predefined screen layouts each of which can be configured selecting the available UI components: buttons, sliders, led's, displays and graphs. Next to this there is a monitor screen with 6 extra displays for monitoring and debug purposes. 

<img height="160" alt="CYD-Panel Layout_1 Buttons" src="https://github.com/user-attachments/assets/b4b79dc3-3fd6-44d3-9007-f6f2f21143c6" />
<img height="160" alt="CYD-Panel_Layout_2 Buttons" src="https://github.com/user-attachments/assets/fab634f3-de44-42bf-94a0-f3db2c4b678f" />
<img height="160" alt="CYD-Panel Layout_3 Buttons" src="https://github.com/user-attachments/assets/d0a67ea9-9277-4a2c-bba9-e0aefc1a9432" />
<img height="160" alt="CYD-Panel Layout_4 Buttons" src="https://github.com/user-attachments/assets/2cdd1055-f415-4d56-97ae-c38c64be84a7" />
<br>
<img height="160" alt="CYD-Panel Layout_1 Sliders" src="https://github.com/user-attachments/assets/9da3e41d-e7ce-46d4-bd29-1f4e9b484115" />
<img height="160" alt="CYD-Panel_Layout_2 Sliders" src="https://github.com/user-attachments/assets/cb8667c0-5326-484a-a737-2e4d68dac38c" />
<img height="160" alt="CYD-Panel Layout_3 Sliders" src="https://github.com/user-attachments/assets/8560805c-2a06-46c3-aa20-b54f4f0f4ce5" />
<img height="160" alt="CYD-Panel Layout_4 Sliders" src="https://github.com/user-attachments/assets/37c591a0-dab5-451f-a2d4-2cd119522042" />
<br>
<br>
This of course limits possibilities but it enables setting up quick control over your experiment without the need for breadboard wiring.<br> 

### Remote
Of course you can use the CYD_Panel stand-alone on the CYD itself. This gives a lot of functionality in one board.<br>
But, since the board is built around the ESP-WROOM-32 which supports WiFi, it was very appealing to use this to enable remote control.
For this the ESP-NOW protocols seemed a very good fit. 
So using a secondary library, CYD_Panel_ESPNow, CYD_Panel can be setup as remote display and control of a remote ESP32 or ESP8266.<br>
Apart from including the CYD_Panel_ESPNow library the same simple interaction that CYD_panel uses can be used remotely.<br>
There is no need to configure IP- or MAC addresses. The remote device will automatically connect and pair with the CYD_Panel.<br>
This allows you to turn your CYD_Panel into a remote control and display for your application.<br>
For a detailed description see: [Remote Control](https://github.com/JaapDanielse/CYD_Panel/wiki/Remote-Control)

### Example Code
To give you an idea of the simplicity of the coding this basic example of a button displaying text on one of the displays.<br>

```C
include “CYD_Panel.h” // includes the CYD_Panel libray

bool switch = false; // Global Boolean (true/false) variable

void setup() 
{
  Panel.begin(); // Start the CYD_Panel
}

void loop() 
{
  Panel.receive() // added in the loop to catch panel events (e.g. Button pressed)
}

void PanelCallback(CYD_Channel event) // panel events are sent here
{
  switch(event) 
  { // the switch is used to detect what has happend
    case CYD_PanelConnected: // the pannel is connected, we can configure it 
      Panel.send(CYD_Button_1, “on/off“); // write “on/off” to button_1 and make it visible
      break; // no more config needed for now

    case CYD_Button_1: // Button_1 has been pressed
      switch = !switch; // set the switch variable to what it was not (true>false / false>true)
      if(switch) // if switch is true
        Panel.send(CYD_Display_1, “switch on”); // send “switch on” to Dispay_1
      else // if switch is false
        Panel.send(CYD_Display_1, “switch off”); // send “switch off” to Dispay_1
      break; // that is all for the Button_1 pressed action
 
     default: break; // if anything else comes in from the panel, do nothing
  }
}
```
CYD_Panel does not use the LVGL library which is pretty but quite complex to use and demanding on the hardware.<br>
In stead CYD_Panel is built directly on the TFT_eSPI Libray by Bodmer which is also used underneath the LVGL-lib.<br>

### See also:
* [Getting Started](https://github.com/JaapDanielse/CYD_Panel/wiki/Getting-Started#getting-started)
* [Developing](https://github.com/JaapDanielse/CYD_Panel/wiki/Developing#programming)
* [Quick Reference Guide](https://github.com/JaapDanielse/CYD_Panel/wiki/Quick-Reference-Guide)
