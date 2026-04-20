**Set the ApplicationName text, text size, color, background color and visibility**
When clicked the ApplicationName generates a void event on its channel which can be used to take desired actions.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

**Send**
|Type|Description|
|:---------|:-----------------------|
|bool| Controls Display visibility. |
|string| Sets visible and changes display text. |
|[_Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |
|[_BackColor](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes background color. |
|[_Font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When display is clicked. |



### Example:

```C

void InitPanel() {
Panel.send(ApplicationName, _Color, _BLACK); 
Panel.send(ApplicationName, _Font, _SMALL); 
Panel.send(ApplicationName, "My Application"); 
}

PanelCallback(vp_channel event) { 
  switch (event) {
    case PanelConnected: InitPanel(); break;
 
    case ApplicationName: 
      Panel.send(Display_1, "Application Name clicked"); 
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



