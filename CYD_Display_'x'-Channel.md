**Controls visibility, text, text size, color and background color on the main panel**<br>
Depending on the layout the main panel has 4 to 10 (text) displays, (CYD_Display_1 - CYD_Display_10).<br>
The displays on the right side can be used over the full width of the display pane.<br>
The displays on the left side have a width of half that size and, when visible, overlap the displays on the right side.<br>
<br>
When clicked the visible displays generate a void event on their channel which can be used to take desired actions.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

**Send**
|Type|Description|
|:---------|:-----------------------|
|bool|  Set visibility. true=visible |
|string| Changes display text and sets visible. |
|CYD_COLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|CYD_BACKCOLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes background color. |
|CYD_FONT, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When display is clicked. |



### Example:

```C

void InitPanel() {
Panel.send(CYD_Display_1, CYD_COLOR, CYD_BLACK); 
Panel.send(CYD_Display_1, CYD_BACKCOLOR, CYD_YELLOW); 
Panel.send(CYD_Display_1, CYD_FONT, CYD_SMALL); 
Panel.sendf(CYD_Display_1, "Sensor value: %d//%d", SensorValue, ValueCount ); 
Panel.send(CYD_Display_2, "Click me!"); 
}

PanelCallback(vp_channel event) { 
  switch (event) {
    case CYD_PanelConnected: InitPanel(); break;
 
    case CYD_Display_2: 
      Panel.send(CYD_Display_2, "Display 2 clicked"); 
      break; 
    ...
  } 
} 
```

As shown for CYD_Display_1 the sendf() function is particularly useful for displaying (multiple) values and text.<br> 

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [Basic Examples Button](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#button-a)