**controls visibility, color, graph type, value count and graph values**<br>
Each Layout has 3 graph objects (Graph_1 .. Graph_3). The size differs per layout.<br>
The graph has two modes: Rolling (default) and Static.<br>
In Rolling mode the graph moves from right to left with each new value.<br>
In Static mode the panel only displays the graph when all values are set.<br>
The number of values can be set.  Default is 50 max value is 160 (Rolling) and 80 (Static).<br>
A graph value is a byte (uint8_t) (0-255) where 0 is the bottom and 255 the top of the graph.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|byte*| value / sets visible|
|_Rolling (def.)| select Rolling mode|
|_Static| seletc Static mode|
|_ValueCount, int**| set number of values |
|_Color, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Set graph color|
|_Clear| Clear graph values |
|bool| graph visibility|

*byte or uint8_t<br>
**can be int, int16_t or int32_t<br>

### Example:

```C
void loop()
{
  ...
  Panel.send(Graph_1, (uint8_t) random(0,256));
  ...
}

PanelCallback(vp_channel event) 
{ 
  switch (event) 
  { 
    case PanelConnected:
      ...
      Panel.send(Graph_1, _MaxValue, 60); 
      Panel.send(Graph_1, _Color, _RED); 
      ...
      break;
    ...
  }
}
```

### See also:
