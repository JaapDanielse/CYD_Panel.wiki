**The Panel.send() function alows you to send data to the Panel.**<br>
The Panel.send() has a number of overlayed declarations allowing different parameter sets.<br>

### Declaration
`Panel.send(CYD_channel);`<br>
`Panel.send(CYD_channel, int16_t);`<br>
`Panel.send(CYD_channel, const char*);`<br>
`Panel.send(CYD_channel, CYD_param);`<br>
`Panel.send(CYD_channel, CYD_param, int16_t);`<br>
`Panel.send(CYD_channel, CYD_param, const char*);`<br>
`Panel.send(CYD_channel, CYD_param, CYD_color);`<br>
`Panel.send(CYD_channel, CYD_param, CYD_font);`<br>
`Panel.send(CYD_channel, CYD_param, CYD_layout);`<br>

The documentation for the different channels specifies which overload is required for which function.<br>

### Examples:

```C
  Panel.send(CYD_Display_1, true);
  Panel.send(CYD_Display_1, CYD_COLOR, CYD_RED);
  Panel.send(CYD_Display_1, CYD_BACKCOLOR, CYD_YELLOW);
  Panel.send(CYD_Display_1, CYD_FONT, CYD_BIG);
  Panel.send(CYD_Display_1, "Text");
  Panel.send(CYD_Slider_1, CYD_MAXVALUE, 120); // slider maximum value
  Panel.send(CYD_Slider_1, 60); // slider initial value
  Panel.send(CYD_Slider_1, "set value"); // slider text
  Panel.send(CYD_Display_1, false); // hide display 1

```

### See also:
 * [PanelCallback()](https://github.com/JaapDanielse/CYD_Panel/wiki/PanelCallback()-Function)
 * [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
 * [Basic Examples](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples)
