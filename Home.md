<img width="1002" height="229" alt="CYD_Panel Banner" src="https://github.com/user-attachments/assets/a8361c93-649a-4ada-b093-41546465ad85" /><br>

# Cheap Yellow Display (remote) Experiment Control Panel
**Current release: _CYD_Panel V1.0.0 (April 2026)_** See: 

[Getting Started](https://github.com/JaapDanielse/VirtualPanel/wiki/Developing#getting-started)<br>

CYD_Panel is a UI toolbox running on the Cheap Yellow Display for experiment control and display.

### Cheap Yellow Display
The Cheap Yellow Display is a board containing an ESP-Wroom-32 and a 2.8 inch TFT panel with touch screen.
The ESP32-Wroom has two cores and supports Wifi and Bluetooth.
It is sold for around €12,- on AliExpress. You can find it searching "ESP32 Arduino LVGL".
<br>
<img width="611" height="177" alt="CYD_Front and Back" src="https://github.com/user-attachments/assets/29ce9f52-3461-482f-a51b-46a43aab366c" /><br>
_Multiple versions are being sold. This is the one CYD_Panel has been developed for._<br>

### CYD_Panel
CYD_Panel is a UI toolbox for Experiment Controle running on the Cheap Yellow Display.
Based on VirtualPanel, which runs on Windows, CYD_Panel provides easy implementable display and control functionality running on a cheap and readily available development board with an abundance of functionality.

CYD_Panel provides 4 predefined screen layouts each of which can be configured selecting the available UI components: buttons, sliders, led's, displays and graphs. Next to this there is a monitor screen with 6 extra displays for monitoring and debug purposes. 
This, of course, limits the 

### Remote
Using a secondary library, CYD_Panel_ESPNow, CYD_Panel can be used as remote display and control of a remote ESP32 or ESP8266.
Apart from including the CYD_Panel_ESPNow library de same simple interaction that CYD_panel uses can be applied.

### Example Code
To give you an idea of the simplicity of the coding this basic example of a button displaying a word on the 


CYD_Panel does not use the LVGL library which pretty but quite complex to use and demanding on the hardware.
In stead CYD_Panel is built directly on the TFT_eSPI Libray by Bodmer which is also used underneath the LVGL-lib.

[User_Setup](https://github.com/RuiSantosdotme/ESP32-TFT-Touchscreen/raw/main/configs/User_Setup.zip)<br>

https://github.com/RuiSantosdotme/ESP32-TFT-Touchscreen/raw/main/configs/User_Setup.zip

  
