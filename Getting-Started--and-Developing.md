# Creating a panel for your experiment
Much of this tutorial is derived from: https://randomnerdtutorials.com/cheap-yellow-display-esp32-2432s028r/<br>
Made by **RandomNerdTutorials.com** They created an abundance of excellent electronics project tutorials including CYD.<br>
They inspired me and helped me get started on CYD and ESP-NOW. Do check them out!

## 1. Installing Arduino Libraries
### Installing the TFT_eSPI library
* Open your Arduino IDE and go to Sketch > Include Library > Manage Libraries.
* In the Library Manager search for TFT_eSPI.
* Select the ****TFT_eSPI**** library _by Bodmer_ and press install.

### Installing the XPT2046_Touchscreen library
* Open your Arduino IDE and go to Sketch > Include Library > Manage Libraries.
* In the Library Manager search for XPT2046_Touchscreen.
* Select the ****XPT2046_Touchscreen**** library _by Paul Stoffregen_ and press install.

### Installing the CYD_Panel library
* Download the ****CYD_Panel**** release zip from the latest release:
* In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
* Select CYD_Panel.zip from your download location.

### Installing the CYD_Panel_ESPNow library
* Download the ****CYD_Panel_ESPNow**** release zip from the latest release:
* In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
* Select CYD_Panel_ESPNow_V'x'.zip from your download location.

## 2 Configuring TFT_eSPI
### Download User_Setup.h

[User_Setup](https://github.com/RuiSantosdotme/ESP32-TFT-Touchscreen/raw/main/configs/User_Setup.zip)<br>

https://github.com/RuiSantosdotme/ESP32-TFT-Touchscreen/raw/main/configs/User_Setup.zip
