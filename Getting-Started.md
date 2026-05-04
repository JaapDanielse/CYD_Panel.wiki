# Getting Started
Before following these instructions make sure your IDE has been setup to work with ESP32.<br>
If you have not, check out this tutorial from Random Nerds : https://randomnerdtutorials.com/getting-started-with-esp32/

## 1. Installing Arduino Libraries
### Installing the TFT_eSPI library
* Open your Arduino IDE and go to Sketch > Include Library > Manage Libraries.
* In the Library Manager search for TFT_eSPI.
* Select the ****TFT_eSPI**** library _by Bodmer_ and press install.
<img width="271" height="290" alt="image" src="https://github.com/user-attachments/assets/1b31962d-9b0c-43b3-a5e3-69abf5124f9a" />

### Installing the XPT2046_Touchscreen library
* Open your Arduino IDE and go to Sketch > Include Library > Manage Libraries.
* In the Library Manager search for XPT2046_Touchscreen.
* Select the ****XPT2046_Touchscreen**** library _by Paul Stoffregen_ and press install.
<img width="270" height="307" alt="image" src="https://github.com/user-attachments/assets/d395c650-7ae6-4eee-bf38-8f1be6fa3539" />

### Installing the CYD_Panel library
* Download the ****CYD_Panel**** release zip from the latest release:<br>
 https://github.com/JaapDanielse/CYD_Panel/releases
* In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
* Select CYD_Panel.zip from your download location.

### Installing the CYD_Panel_ESPNow library (optional)
* Download the ****CYD_Panel_ESPNow**** release zip from the latest release:<br>
 https://github.com/JaapDanielse/CYD_Panel_ESPNow/releases
* In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
* Select CYD_Panel.zip from your download location.



## 2 Configuring TFT_eSPI
### Download User Setup
The TFT_eSPI library must be configured to match the processor, display and pinning used.<br>
This is set in the TFT_eSPI User_Setup.h file.<br>
For the Cheap Yellow Display you can download this pre-configured User_Setup.h file [CYD_Panel User_Setup.h.zip](https://github.com/user-attachments/files/26456507/CYD_Panel.User_Setup.h.zip)

### Find the library directory
Locate the ...\Arduino\libraries\TFT_eSPI folder. This is (in most cases) inside your user\Documents folder.<br>
Open the TFT_eSPI folder.

### Replace the original User_Setup.h
The User_Setup.h is located directly within the ...\Arduino\libraries\TFT_eSPI\ folder.
Open the User_Setup.h.zip and copy the User_Setup.h from the zip file to the TFT_eSPI folder.
This will prompt you if you want to replace the existing User_Setup.h. Select replace.

## 3 Compile a CYD_Panel example
* In the Arduino IDE select File > Examples and scroll down to CYD_Panel in the "Examples from custom libraries" section.
* Select CYD_Panel > Q-Panel_Demo. This will load the example sketch.
* Under tools select Board > ESP32 > ESP32 Dev Module.
* Connect the Cheap-Yellow-Display to your PC.
* Under tools select the com port.
* Upload the sketch (->)

If all is well your CYD_Panel is uploaded and started on your Cheap Yellow Display.<br>
Please play around with the demo to get a feel of what CYD_Panel can do.

Next step is developing your own panel application: 


## 4 Compile a CYD_Panel_ESPNow example (optional)
### 4a Load the AA_ESPNow-Connection to the panel.
* If you have not installed the CYD_Panel_ESPNow library, do so now.
* In the Arduino IDE select File > Examples and scroll down to CYD_Panel_ESPNow in the "Examples from custom libraries" section.
* Select CYD_Panel_ESPNow > AA_ESPNow-Connection. This will load the Connection sketch for the CYD_Panel in the IDE.
* Under tools select Board > ESP32 > ESP32 Dev Module.
* Connect the Cheap-Yellow-Display to your PC.
* Under tools select the com port.
* Upload the sketch (->)
* The Panel will show it is waiting for a connection.

### 4b Load the Q-ESPN-Panel_Demo to the remote client
* In the Arduino IDE select File > Examples and scroll down to CYD_Panel_ESPNow in the "Examples from custom libraries" section.
* Select CYD_Panel_ESPNow > Q-ESPN-Pannel_Demo. This will load the Connection sketch for the Panel-client in the IDE.
* Under tools select the board you are using as panel-client:  Board > ESP32 > ??.
* Connect the Panel-Client board to your PC.
* Under tools select the com port.
* Upload the sketch (->)

If all is well your Panel-Client is uploaded and paired with the Cheap Yellow Display.<br>

Next step is developing your own remote panel application: 

### See also: 
* [Developing](https://github.com/JaapDanielse/CYD_Panel/wiki/Developing)<br>
