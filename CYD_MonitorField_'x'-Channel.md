**The MonitorFields (6) proivide a place to display additional information**<br>
The monitor panel holds 6 MonitorFields: (CYD_MonitorField_1 - CYD_MonitorField_6).
When clicked the visible displays generate a void event on their channel which can be used to take desired actions.<br>

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Monitor-Panel)_<br>

**Send**
|Type|Description|
|:---------|:-----------------------|
|string| Sets visible and changes display text. |
|CYD_COLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|CYD_BACKCOLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes background color. |
|CYD_FONT, [Font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When Monitor Field is clicked. |

### Example:
```C

void InitPanel() {
Panel.send(CYD_MonitorField_1, CYD_COLOR, CYD_BLACK); 
Panel.send(CYD_MonitorField_1, CYD_BACKCOLOR, CYD_YELLOW); 
Panel.send(CYD_MonitorField_1, CYD_FONT, CYD_SMALL); 
Panel.sendf(CYD_MonitorField_1, "Sensor value: %d//%d", SensorValue, ValueCount ); 
}

PanelCallback(vp_channel event) { 
  switch (event) {
    case CYD_PanelConnected: InitPanel(); break;
 
    case CYD_MonitorField_1: 
      Panel.send(CYD_MonitorField_2, "MonitorField 1 clicked"); 
      break; 
    ...
  } 
} 
```

As shown for MonitorField_1 the sendf() function is particularly useful for displaying (multiple) values and text.<br> 

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
* [Basic Examples Monitor-Info](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#monitor-info-c)
