**Controls visibility, text, text size, color and background color on the main panel**<br>
Depending on the layout the main panel has 4 to 10 (text) displays, (Display_1 - Display_10).<br>
The displays on the right side can be used over the full width of the display pane.<br>
The displays on the left side have a width of half that size and, when visible, overlap the displays on the right side.<br>
<br>
When clicked the visible displays generate a void event on their channel which can be used to take desired actions.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

**Send**
|Type|Description|
|:---------|:-----------------------|
|bool| Controls Display visibility. |
|string| Sets visible and changes display text. |
|[_Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|[_BackColor](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes background color. |
|[_Font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When display is clicked. |



### Example:

```C

void InitPanel() {
Panel.send(Display_1, _Color, _BLACK); 
Panel.send(Display_1, _BackColor, _YELLOW); 
Panel.send(Display_1, _Font, _SMALL); 
Panel.sendf(Display_1, "Sensor value: %d//%d", SensorValue, ValueCount ); 
Panel.send(Display_2, "Click me!"); 
}

PanelCallback(vp_channel event) { 
  switch (event) {
    case PanelConnected: InitPanel(); break;
 
    case Display_2: 
      Panel.send(Display_2, "Display 2 clicked"); 
      break; 
    ...
  } 
} 
```

As shown for Display_1 the sendf() function is particularly useful for displaying (multiple) values and text.<br> 

### See also:

