**controls visibility, color, graph type, value count and graph values**<br>
Each Layout has 3 graph objects (CYD_Graph_1 - CYD_Graph_3). The size differs per layout.<br>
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
|byte*| Value / Sets visible|
|CYD_ROLLING (def.)| select Rolling mode|
|CYD_STATIC| Select Static mode (valuecount is reduced to 80 if higher)|
|CYD_VALUECOUNT, int**| Set number of values (Rolling max / 160 Static 80)|
|CYD_COLOR, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Set graph color|
|CYD_CLEAR| Clear graph values |
|bool| Set visibility. true=visible|

*byte or uint8_t<br>
**int, int16_t or int32_t<br>

### Example:

```C
void loop()
{
  ...
  Panel.send(CYD_Graph_1, (uint8_t) random(0,256));
  ...
}

PanelCallback(CYD_channel event) 
{ 
  switch (event) 
  { 
    case PanelConnected:
      ...
      Panel.send(CYD_Graph_1, CYD_MAXVALUE, 60); 
      Panel.send(CYD_Graph_1, CYD_COLOR, CYD_RED); 
      ...
      break;
    ...
  }
}
```

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [Basic Examples Rolling Graph](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#rolling-graph-d)
* [Basic Examples Static Graph](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#static-graph-e)
