The Panel.send() function alows you to send data to the Panel.<br>
The Panel.send() has a number of overlayed declarations allowing different parameter sets.<br>

### Declaration
`Panel.send(CYD_channel);`<br>
`Panel.send(CYD_channel, uint8_t);`<br>
`Panel.send(CYD_channel, uint16_t);`<br>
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
  Panel.send(Display_1, true);
  Panel.send(Display_1, _Color, _RED);
  Panel.send(Display_1, _BackColor, _YELLOW);
  Panel.send(Display_1, _Font, _BIG);
  Panel.send(Display_1, "Text");
  Panel.send(Slider_1, _MaxValue, (int16_t) 120); // slider maximum value
  Panel.send(Slider_1, (int16_t) 60); // slider initial value
  Panel.send(Slider_1, "set value"); // slider text
  Panel.send(Display_1, false); // hide display 1

```

### See also:
