**Controls visibility, text, color and background color of buttons on the main panel**<br>

Depending on the layout, the main panel has 6 to 18 Buttons each with their own channel (CYD_Button_1 - CYD_Button_10).<br>
When clicked a button generates a (void) CYD_Button_'x' channel event.<br>
Buttons repeat after holding for 350 ms.<br>

Sliders overlay with buttons. In the current Layouts, 2 buttons per slider.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool|  set visibility. true=visible|
|string| Sets visible and changes button name text. |
|CYD_COLOR, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|CYD_BACKCOLOR, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes button color. |
|CYD_FONT, [font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. (CYD_SMALL, CYD_NORMAL, CYD_BIG) |


**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When button is clicked. |



### Example:

```C
...
  Panel.send(CYD_Button_1, CYD_FONT, CYD_SMALL); 
  Panel.send(CYD_Button_1, "on\noff"); 
  Panel.send(CYD_Button_1, CYD_COLOR,  CYD_YELLOW); 
  Panel.send(CYD_Button_1, CYD_BACKCOLOR, CYD_RED); 
...

PanelCallback(vp_channel event) { 
  switch (event) { 
    case CYD_Button_1:
      Panel.send(CYD_Display_1, "button 1 pressed");
      break;
    ...
  }
}
```

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [Basic Examples Button](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#button-a)