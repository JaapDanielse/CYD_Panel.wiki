**The MonitorFields (6) proivide a place to display additional information**<br>
The monitor panel holds 6 MonitorFields: MonitorField_(1..6).
When clicked the visible displays generate a void event on their channel which can be used to take desired actions.<br>

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Monitor-Panel)_<br>

**Send**
|Type|Description|
|:---------|:-----------------------|
|string| Sets visible and changes display text. |
|_Color, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|_BackColor, [color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes background color. |
|_Font, [font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When Monitor Field is clicked. |

### Example:
```C

void InitPanel() {
Panel.send(MonitorField_1, _Color, _BLACK); 
Panel.send(MonitorField_1, _BackColor, _YELLOW); 
Panel.send(MonitorField_1, _Font, _SMALL); 
Panel.sendf(MonitorField_1, "Sensor value: %d//%d", SensorValue, ValueCount ); 
}

PanelCallback(vp_channel event) { 
  switch (event) {
    case PanelConnected: InitPanel(); break;
 
    case MonitorField_1: 
      Panel.send(MonitorField_2, "MonitorField 1 clicked"); 
      break; 
    ...
  } 
} 
```

As shown for MonitorField_1 the sendf() function is particularly useful for displaying (multiple) values and text.<br> 

### See also:

