# Getting Started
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
Locate the ...\Arduino\libraries\TFT_eSPI folder. This is (in most cases) inside your user\Documents folder.<br>
Open the TFT_eSPI folder.

### Replace the original User_Setup.h
The User_Setup.h is located directly within the ...\Arduino\libraries\TFT_eSPI\ folder.
Open the User_Setup.h.zip and copy the User_Setup.h from the zip file to the TFT_eSPI folder.
This will prompt you if you want to replace the existing User_Setup.h. Select replace.

## 3 Compile a CYD_panel example
* In the Arduino IDE select File > Examples and scroll down to CYD_Panel in the "Examples from custom libraries" section.
* Select CYD_Panel > A_CYD_Panel_Demo. This will load the example sketch.
* Under tools select Board > ESP32 > ESP32 Dev Module.
* Connect the Cheap Yellow Display to your PC.
* Under tools select the com port.
* Upload the sketch (->)

If all is well you CYD_Panel is uploaded and started on your Cheap Yellow Display.<br>
Please play around with the demo to get a feel of what CYD_Panel can do.

# Programming
The main idea of CYD_Panel is to keep things as simple as possible but at the same time create enough possibilities.
There are basically two functions supported by the library: Send data to the panel and receive data from the panel.<br>
<br>
## Include and Init
Put an `#include `"CYD_Panel.h"` statement in top of the source of your program to include the library into your program.
Now you need to initialize the library port object by adding `Panel.begin();` in the `Setup()` section.<br>
<br>
## Channels
To tell the panel what to do a set of channels to each of the controls is provided.<br>
You will find a page for each channel and a specification of the data you can send over the channel.<br>
Each Panel has its own set of (reserved) channels. In the pages describing each panel you will find a list.<br> 
The channels are also listed in the wiki sidebar.<br>
<br>
**Sending data to the panel**<br>
The function call for sending data tot the panel is Panel.send(). This function has overloads for different types of send. Listed for each channel.
A secondary function sendf() is provided to handle (printf) formatted strings. This is convenient for Display data where often text and (multiple) variables are mixed.<br>
<br>
**Receiving data from the panel**<br>
To get data from the panel the `Panel.Receive()` function must be called regularly. Preferably from `loop()`.
As a result of panel actions (button click, slider move) the panel generates events.
These events are sent to the `PanelCallback()` function in your Arduino code. This Callback receives the channel-Id as parameter.<br>
Within the panel there is a variable type and set of variables from which you can retrieve the data sent. 
In most cases there is no need to check the type because there is only one possible type (button click: void, slider move: int).
But if needed the type can be checked by  comparing the `Panel.vpr_type` variable to one of the defined type names (see: [Panel Variables]<br>
In handling the event using a switch function on the event (channel) is very efficient.<br>

**Code example**<br> 
As an illustration the code needed to set a basic program using the panel as controller.<br>

```C
#include "CYD_Panel.h" // includes the CYD_Panel libray

bool Switch = false; // Global Boolean (true/false) variable 

void setup() {
  Panel.begin(); // Start the CYD_Panel
}

void loop() {
  Panel.receive(); // added in the loop to catch panel events (e.g. Button pressed)
}

void PanelCallback(CYD_channel event) { // panel events are sent here

  switch(event) { // the switch is used to detect what has happend
    case PanelConnected: // the pannel is connected, we can configure it
      Panel.send(Button_1, "on/off"); // write “on/off” to button_1 and make it visible
      break; // no more config needed for now

    case Button_1: // Button_1 has been pressed
      Switch = !Switch; // set the switch variable to what it was not (true>false / false>true)
      if(Switch) // if switch is true
        Panel.send(Display_1, "switch on"); // send “switch on” to Dispay_1
      else // if switch is false
        Panel.send(Display_1, "switch off"); // send “switch off” to Dispay_1
      break;  // that is all for the Button_1 pressed action

    default: break; // if anything else comes in from the panel, do nothing
  }
}
```













Much of this tutorial is derived from: https://randomnerdtutorials.com/cheap-yellow-display-esp32-2432s028r/<br>
Made by **RandomNerdTutorials.com** They created an abundance of excellent electronics project tutorials including CYD.<br>
They inspired me and helped me get started on CYD and ESP-NOW. Do check them out!<br>
