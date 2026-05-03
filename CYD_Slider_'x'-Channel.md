**Controls visibility, text, color, background color, range and initial value of sliders on the main panel**
Depending on the layout the panel has between 3 and 9 sliders: (CYD_Slider_1 - CYD_Slider_9).<br>
The sliders, in the standard layouts, each overlap two buttons.<br>
A slider value starts at the left with zero and moves to the set max at the right.<br>
The maximum value can be set to desired value (default 100).<br>
Since the value is always positive (from 0 to max) a negative value must be calculated from this.<br>
Moving the slider generates a (series of) vp_int events over the Slider channel.
The sliders < > markers can be used for single value changes.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:
**Send**

|Type|Description|
|:---------|:-----------------------|
|bool|  Set visibility. true=visible |
|string| Sets visible and changes slider label text. |
|CYD_MAXVALUE, int*| Sets slider maximum value. |
|int*| sets slider initial value. |
|CYD_COLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Sets slider text color |
|CYD_BACKCOLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Sets slider's slider pad color. |
|CYD_FONT, [Font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes slider's text size. (_SMALL, _NORMAL, _BIG) |

*can be int, in16_t or int32_t

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|cydr_int| When slider is moved. |


### Example:

```C
Panel.send(CYD_Slider_1, "Value"); // set slider text
Panel.send(CYD_Slider_1, CYD_BACKCOLOR, _YELLOW); // set slider's slider pad color
Panel.send(CYD_Slider_1, CYD_MAXVALUE, 120); // set slider max value
Panel.send(CYD_Slider_1, 60); // set slider initial value

PanelCallback(vp_channel event) {  
  switch (event) { 
    case CYD_Slider_1:
      Panel.sendf(CYD_Display_1, "Slider 1 value: %d", Panel.cydr_int);
      break;
    ...
  }
}
```

### See also:

* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [Basic Examples Slider](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#slider-b)