**Controls visibility, text, color and background color of buttons on the main panel**<br>

Depending on the layout, the main panel has 6 to 18 Buttons each with their own channel (Button_1 - Button_10).<br>
When clicked a button generates a (void) Button_'x' channel event.<br>
Buttons repeat after holding for 250 ms.<br>

Sliders overlay with buttons. In the current Layouts, 2 buttons per slider.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets button visibility|
|string| Sets visible and changes button name text. |
|_Color, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|_BackColor, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes button color. |
|_Font, [font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. (_SMALL, _NORMAL, _BIG) |


**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When button is clicked. |



### Example:

```C
...
  Panel.send(Button_1, _Font, _SMALL); 
  Panel.send(Button_1, "on\noff"); 
  Panel.send(Button_1, _Color,  _YELLOW); 
  Panel.send(Button_1, _BackColor, _RED); 
...

PanelCallback(vp_channel event) { 
  switch (event) { 
    case Button_1:
      Panel.send(Display_1, "button 1 pressed");
      break;
    ...
  }
}
```
### See also:
