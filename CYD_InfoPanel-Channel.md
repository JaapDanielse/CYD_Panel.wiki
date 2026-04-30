**Controls the contents of the InfoPanel**<br>
The InfoPanel has a Title line and 9 text lines<br>
The title can be written through the `CYD_TITLE` parameter.<br>
Writing the title will also clear all the text lines.<br>
The text lines are filled consecutive with each call.<br>
When the last line is reached the first will be overwritten.<br>

**Only Panel.send()!**<br>
Since the info Panel is intended to display static information which must be sent to the panel.<br>
To prevent copying data to the InfoPanel object you can only use the Panel.send() function to display data on the InfoPanel.<br>
This, in effect, only stores the pointer to the const char string in your code.<br>

_Reserved to the [Info-Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Info-Panel)_

**Send InfoTitle**
|Type|Description|
|:---------|:-----------------------|
|CYD_TITLE, string| Writes the InfoPanel Title and clears all text. |

**Send info text line**
|Type|Description|
|:---------|:-----------------------|
|string| Writes consecutive InfoPanel Text lines. |

### Example:

```C
PanelCallback(vp_channel event) { 
  switch (event) {
    case CYD_PanelConnected:
     ...
     Panel.send(CYD_InfoPanel, CYD_TITLE, "InfoPanel Example");
     Panel.send(CYD_InfoPanel, "CYD_Panel example Monitor-Info");
     Panel.send(CYD_InfoPanel, "");
     Panel.send(CYD_InfoPanel, "Demonstrating the InfoPanel use.");
     ...
     break;
 
    ...
  } 
} 
```

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Basic Examples Monitor-Info](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#monitor-info-c)
