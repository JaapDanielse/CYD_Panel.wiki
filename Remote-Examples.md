## Remote 
Almost the same set of examples as [Basic Examples](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples) but now remotely controlled.<br> 
The example files have prefix containing -ESPN- (e.g. A-ESPN-Button) to indicate their remote purpose.<br>
The difference is (in most cases) only the inclusion of the CYD_Panel_ESPNow library.<br>

### ESPNow-Connection
Not an example but the necessary software to run on the Cheap Yellow Display itself to support the ESPNow connection.<br>
To run the other examples you must upload this file to the Cheap Yellow Display.<br>

### Button (A)
Very simple example just to demonstrate how the basics work. The main components:
* Including the CYD_Panel library `#include "CYD_Panel.h`
* Initializing the panel connection `Panel.begin();`
* Receiving data from the panel: `Panel.receive();` and `PanelCallback();`
* Setting up your panel configurartion: `PanelConnected` (event)
* Sending data to the panel `Panel.send();` Using the channels: CYD_ApplicationName, CYD_Button_1, CYD_Display_1, and CYD_Led_1.

In this application the panel has only one button which controls the "process" a random number being displayed on one of the panels displays.<br>

[Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls), 
[Panel.begin()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.begin()-Function), 
[Panel.receive()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.receive()-Function), 
[PanelCallback()](https://github.com/JaapDanielse/CYD_Panel/wiki/PanelCallback()-Function), 
[Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function), 
[CYD_ApplicationName](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_ApplicationName-Channel), 
[CYD_Display_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Display_'x'-Channel), 
[CYD_Button_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Button_'x'-Channel), 
[CYD_Led_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Led_'x'-Channel), 


### Slider (B)
The slider example extends the button example by adding a slider which controls a multiplication factor.<br>
New components:<br>
* Setting a slider text: `Panel.send(CYD_Slider_2, "factor");` 
* Setting a slider MaxValue: `Panel.send(CYD_Slider_2, CYD_MAXVALUE, 100);`  
* Setting a slider initial value: `Panel.send(CYD_Slider_2, Factor);` 
* Getting a value from a slider: `case CYD_Slider_1: Factor = Panel.cydr_int` 

[CYD_Slider_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Slider_'x'-Channel), 
[Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function), 

### Monitor-Info (C)
The Monitor-Info example is again an extension of the previous example.<br>
This time addition is the use of the monitor fields and the InfoPanel.<br>
New components:<br>
 * Write to the Monitor fields 'Panel.send(MonitorField_1, "test");`
 * Write to the InfoPanel Title 'Panel.send(InfoPanel, CYD_TITLE, "test");`
 * Write to the InfoPanel Text 'Panel.send(InfoPanel, "test");`

[CYD_MonitorField_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_MonitorField_'x'-Channel),
[CYD_InfoPanel](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_InfoPanel-Channel),

### Rolling Graph (D)
The Panel supports two modes of of graphic representation: the static graph (next example) and the static graph.<br>
The rolling graph (default) displays values as they are sent to the graph object.<br>

New components:<br>
* Set the color of the graph line `Panel.send(CYD_Graph_1, CYD_COLOR, CYD_YELLOW);'
* Write a value to the graph `Panel.send(Graph_1, (byte) 127);` (must be a byte)

[CYD_Graph_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Graph_'x'-Channel)<br>

### Static Graph (E)
The Panel the static graph is similar to the rolling graph but it displays values only after all have been sent to the graph object.<br>

New components:<br>
* Set the mode to "static" `Panel.send(CYD_Graph_1, CYD_STATIC);'<br>
* Set the number of data values for the graph `Panel.send(CYD_Graph_1, CYD_VALUECOUNT, 80);' (80 is max value)<br>

[CYD_Graph_'x', CYD_STATIC](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Graph_'x'-Channel), 
[CYD_Graph_'x', CYD_VALUECOUNT](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Graph_'x'-Channel)

<hr>

## Showcases

### Calculator (F)
More of a showcase than an example this sketch makes the panel into a fully functional calculator.<br>
Because the ESP32 provides `(u)int64_t` and `double` (double precision float) it is possible to create a quite powerful calculator without the need to 
use complex calculation methods.<br>
The function of the - (minus) as both operation and as sign was a bit of a challenge.<br>
But it was fun to make!<br>

### Blink remote-Led (G)
Blink the built-in led of the remote controller.<br>
Be aware that the pin used for the remote led is not always the same.<br>

<hr>

## Demo and Test

### Panel_Demo (Q)
Q-Panel_Demo for questions you may still have.<br>
This Panel Demo was created to have test sketch that uses all available functionality.<br>
The Panel Demo sketch uses all layouts by switching from one to the next controlled by a button.<br>
In the code are several "tricks" you can use to control your panel as you desire.<br>
If you still have questions please reach out to me via the CYD_Panel project in the Arduino Project Hub!<br>
[CYD_Reset](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_Reset-Channel)


