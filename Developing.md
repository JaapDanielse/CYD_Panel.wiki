# Programming
The main idea of CYD_Panel is to keep things as simple as possible but at the same time create enough possibilities.
There are basically two functions supported by the library: Send data to the panel and receive data from the panel.

### Include and Init
Put an `#include `"CYD_Panel.h"` statement in top of the source of your program to include the library into your program.
Now you need to initialize the library port object by adding `Panel.begin();` in the `Setup()` section.

### Channels
To tell the panel what to do a set of channels to each of the controls is provided.<br>
You will find a page for each channel and a specification of the data you can send over the channel.<br>
Each Panel has its own set of (reserved) channels. In the pages describing each panel you will find a list.<br> 
The channels are also listed in the wiki sidebar.

### Sending data to the panel
The function call for sending data tot the panel is Panel.send(). This function has overloads for different types of send. Listed for each channel.
A secondary function sendf() is provided to handle (printf) formatted strings. This is convenient for Display data where often text and (multiple) variables are mixed.

### Receiving data from the panel
To get data from the panel the `Panel.Receive()` function must be called regularly. Preferably from `loop()`.
As a result of panel actions (button click, slider move) the panel generates events.
These events are sent to the `PanelCallback()` function in your Arduino code. This Callback receives the channel-Id as parameter.<br>
Within the panel there is a variable type and set of variables from which you can retrieve the data sent. 
In most cases there is no need to check the type because there is only one possible type (button click: void, slider move: int).
But if needed the type can be checked by  comparing the `Panel.vpr_type` variable to one of the defined type names (see: [Panel Variables]<br>
In handling the event using a switch function on the event (channel) is very efficient.

### Code example<br> 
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
Best 



Much of this tutorial is derived from: https://randomnerdtutorials.com/cheap-yellow-display-esp32-2432s028r/<br>
Made by **RandomNerdTutorials.com** They created an abundance of excellent electronics project tutorials including CYD.<br>
They inspired me and helped me get started on CYD and ESP-NOW. Do check them out!<br>






