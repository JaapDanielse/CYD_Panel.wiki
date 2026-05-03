**Set the ApplicationName text, text size, color, background color and visibility**
When clicked the ApplicationName generates a void event on its channel which can be used to take desired actions.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

**Send**
|Type|Description|
|:---------|:-----------------------|
|bool|  set visibility. true=visible |
|string| Sets visible and changes display text. |
|CYD_COLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_COLOR)| Changes text color. |
|CYD_BACKCOLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_COLOR)| Changes background color. |
|CYD_FONT, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_FONT)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When display is clicked. |



### Example:

```C

void InitPanel() {
Panel.send(CYD_ApplicationName, CYD_COLOR, CYD_BLACK); 
Panel.send(CYD_ApplicationName, CYD_FONT, CYD_SMALL); 
Panel.send(CYD_ApplicationName, "My Application"); 
}

PanelCallback(vp_channel event) { 
  switch (event) {
    case CYD_PanelConnected: InitPanel(); break;
 
    case CYD_ApplicationName: 
      Panel.send(CYD_Display_1, "Application Name clicked"); 
      break; 
    ...
  } 
} 
```

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [Basic Examples Button](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#button-a)



