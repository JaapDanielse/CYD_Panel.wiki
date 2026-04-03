# Creating a panel for your experiment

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
* Download the ****CYD_Panel**** release zip from the latest release:
* In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
* Select CYD_Panel.zip from your download location.

## 2 Configuring TFT_eSPI
### Download User Setup
The TFT_eSPI library must be configured to match the processor, display and pinning used.<br>
This is set in the TFT_eSPI User_Setup.h file.<br>
For the Cheap Yellow Display you can download this pre-configured User_Setup.h file [CYD_Panel User_Setup.h.zip](https://github.com/user-attachments/files/26456507/CYD_Panel.User_Setup.h.zip)

### Find the library directory
Locate the ...\Arduino\libraries\TFT_eSPI folder. This is (in most cases) inside your user\Documents folder.
Open the TFT_eSPI folder.

### Replace the original User_Setup.h
The User_Setup.h is located directly within the ...\Arduino\libraries\TFT_eSPI\ folder.
Open the User_Setup.h.zip and copy the User_Setup.h file to the TFT_eSPI folder.
This will prompt you to overwrite the existing User_Setup.h



Much of this tutorial is derived from: https://randomnerdtutorials.com/cheap-yellow-display-esp32-2432s028r/<br>
Made by **RandomNerdTutorials.com** They created an abundance of excellent electronics project tutorials including CYD.<br>
They inspired me and helped me get started on CYD and ESP-NOW. Do check them out!<br>
