# Programming
The main idea of CYD_Panel is to keep things as simple as possible but at the same time create enough possibilities.
There are basically two functions supported by the library: Send data to the panel and receive data from the panel.

### Include and Init
Put an `#include "CYD_Panel.h"` statement in top of the source of your program to include the library into your program.
Now you need to initialize the library port object by adding `Panel.begin();` in the `Setup()` section.

### Channels
To tell the panel what to do a set of channels to each of the controls is provided.<br>
You will find a page for each channel and a specification of the data you can send over the channel.<br>
Each Panel has its own set of (reserved) channels. In the pages describing each panel you will find a list.<br> 
[CYD_PanelConnected](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Panel-Connected-Channel), 
[CYD_Reset](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Reset-Channel),
[CYD_ApplicationName](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_ApplicationName-Channel),
[CYD_Display_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Display_'x'-Channel),
[CYD_Button_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Button_'x'-Channel),
[CYD_Led_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Led_'x'-Channel),
[CYD_Slider_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Slider_'x'-Channel),
[CYD_Graph_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Graph_'x'-Channel),
[CYD_MonitorField_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_MonitorField_'x'-Channel),
[CYD_InfoPanel](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_InfoPanel-Channel)<br>
The channels are also listed in the wiki sidebar.<br>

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
As an example the code needed to set a basic program using the panel as controller.<br>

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
I admit it is not much and it's not very pretty, but it only took me a few minutes to write this.

## Best practices
I found that starting with the basics of whatever experiment you want to do is often easier using just the Serial Monitor. Once you have this running adding control using the panel is straight forward.
As an example this basic example using the built-in RGB led.

```C
const int RedPin   =  4;
const int GreenPin = 16;
const int BluePin  = 17;

void setup() 
{
  Serial.begin(115200);

  pinMode( RedPin,   OUTPUT);
  pinMode( GreenPin, OUTPUT); 
  pinMode( BluePin,  OUTPUT);
}

void loop()
{

  for(int i=0; i<255; i++)
  {
    analogWrite( RedPin, i); // from red
    analogWrite( GreenPin, 255-i); // to green
    delay(20);
  }

  for(int i=0; i<255; i++)
  {
    analogWrite( GreenPin, i); // from green
    analogWrite( BluePin, 255-i); // to blue
    delay(20);
  }

  for(int i=0; i<255; i++)
  {
    analogWrite( BluePin, i); // from blue
    analogWrite( RedPin, 255-i); // to red
    delay(20);
  }
}

```
With this working it's not hard to go to this:

```C
#include "CYD_Panel.h"

const uint8_t RedPin   =  4; // define the RGB led pins
const uint8_t GreenPin = 16; 
const uint8_t BluePin  = 17;

uint8_t Red = 0; // 
uint8_t Blue = 0;
uint8_t Green = 0;

bool Power = false; // Power status

//-----------------------------------------------------------------------------
void setup() 
{
  Panel.begin(); // start the panel 
  pinMode(RedPin, OUTPUT); // set the RGB Led pins as output
  pinMode(GreenPin, OUTPUT);
  pinMode(BluePin, OUTPUT);
}

//-----------------------------------------------------------------------------
void loop() 
{
  Panel.receive(); // handle panel events form the panel (must be in the loop)
}

//-----------------------------------------------------------------------------
void PanelCallback(CYD_channel event) 
{ 
  switch (event) // switch on the events
  {
    case PanelConnected:
      Panel.send(ApplicationName,"RGB Led Control"); // Set the application name
      Panel.send(Button_12,"on/off"); // set the text on button 12
      Panel.send(Led_12, _Color, _BLACK); // set led 12 (button 12)
      Panel.send(Slider_1, _MaxValue, 255); // set slider 1 max value
      Panel.send(Slider_1, _BackColor, _RED); // set slider 1 back color (looks pretty)
      Panel.send(Slider_1,"Red"); // set slider 1 text (and make it visible)
      Panel.send(Slider_2, _MaxValue, 255); // ...
      Panel.send(Slider_2, _BackColor, _GREEN); 
      Panel.send(Slider_2,"Green");
      Panel.send(Slider_3, _MaxValue, 255);
      Panel.send(Slider_3, _BackColor, _BLUE);
      Panel.send(Slider_3,"Blue");
     break;

    case Button_12:
      Power = !Power; // toggle power
     break;
    case Slider_1:
      Red = Panel.cydr_int; // get the slider value for red
      break;
    case Slider_2:
      Green = Panel.cydr_int; // get the slider value for green
      break;
    case Slider_3:
      Blue = Panel.cydr_int; // get the slider value for blue
      break;

    default: break;
  }

  // this gets executed for all events

  Panel.sendf(Display_2, "Red: %03d       Green: %03d       Blue: %03d ", Red, Green, Blue );
  
  if(Power)
  { // Power is on
    Panel.send(Led_12, _Color, _YELLOW); // set led 12 to yellow
    analogWrite(RedPin, 255-Red); // output to the led pins (255 is off)
    analogWrite(BluePin, 255-Blue);
    analogWrite(GreenPin, 255-Green);
  }
  else
  { // power is off
    Panel.send(Led_12, _Color, _BLACK); // 
    analogWrite(RedPin, 255); // turn the rgb led off (255 is off)
    analogWrite(BluePin, 255);
    analogWrite(GreenPin, 255);
  }
}
```

## Example Sketches
Included in the CYD_Panel library is a set of example sketches showing you how to use the different controls.<br>
There is also a demo sketch, a bit more complex, but showing you all of the Panel's the features including resetting the pannel and switching Layout.<br>

## Type definitions
Because types like `int` differ from board to board I tend to use the formal types like `int16_t`.<br>
In many cases a cast is used to pass a value to the panel.<br>
In this case `Panel.send(_Graph_1, _MaxValue, (int16_t) 100);`  the value 100 would become an `int` which is on ESP32 and ESP8266 an `int32_t`.<br>
Hence the cast to `int16_t`.<br>

## Quick Ref and Panel Layout Forms
There is a [Quick Reference Guide](https://github.com/JaapDanielse/CYD_Panel/wiki/Quick-Reference-Guide) (4 pages with the essential data) to help you find what you need to interact with the panel.<br>

I often have a need to sketch out the layout of the controls I need to use.<br>
For this I created a set of forms covering each of the layouts. You will find them on the Quick Reference Guide.<br> 

## See also:
* [Quick Reference Guide](https://github.com/JaapDanielse/CYD_Panel/wiki/Quick-Reference-Guide)<br>
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)<br>
* [Basic Examples](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples)<br>
* [RandomNerdTutorials](https://randomnerdtutorials.com)<br>
Getting started with the CYD_Panel project I have learned a lot from the excellent tutorials on **RandomNerdTutorials.com**<br>
They created an abundance of well written electronics related project tutorials on a broad scope of topics including CYD.<br>
They inspired me and helped me get started on CYD and ESP-NOW. Do check them out!<br>



