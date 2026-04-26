**Controls visibility, text, color, background color, range and initial value of sliders on the main panel**
Depending on the layout the panel has between 3 and 9 sliders.<br>
The sliders, in the standard layouts, each overlap two buttons.<br>
A slider value start at the left with zero. The maximum value can be set (default 100).
Moving the slider generates a (series of) vp_int events over the Slider channel.
The sliders < > markers can be used for single value changes.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:
**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets slider visibility. |
|string| Sets visible and changes slider label text. |
|_MaxValue, int*| Sets slider maximum value. |
|int*| sets slider initial value. |
|_Color, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Sets slider text color |
|_BackColor, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Sets slider's slider pad color. |
|_Font, [font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes slider's text size. (_SMALL, _NORMAL, _BIG) |

*can be int, in16_t or int32_t

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|int| When slider is moved. |


### Example:

```C
Panel.send(Slider_1, "Value"); // set slider text
Panel.send(Slider_1, _BackColor, _YELLOW); // set slider's slider pad color
Panel.send(Slider_1, MaxValue, (int16_t) 120); // set slider max value
Panel.send(Slider_1, (int16_t) 60); // set slider initial value

PanelCallback(vp_channel event) {  
  switch (event) { 
    case Slider_1:
      Panel.sendf(Display_1, "Slider 1 value: %d", Panel.vpr_int);
      break;
    ...
  }
}
```

### See also:
