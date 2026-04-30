**On connection the panel generates a (void) CYD_PannelConnected event**<br>
This allows the Application to initialize the panel.<br>

_Reserved to the [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)_

### Channel data:

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| On connect event. |


### Example:
Normal use in callback routine:<br>
```C
PanelCallback(CYD_channel event) { 
  switch (event) {
    case CYD_PanelConnected:
      Panel.sendf(CYD_Button_1, "on\noff");
      break;
    ...
  }
}
```

### See also:

[PanelCallback()](https://github.com/JaapDanielse/CYD_Panel/wiki/PanelCallback()-Function)<br>
[Basic Examples Button](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#button-a)<br>