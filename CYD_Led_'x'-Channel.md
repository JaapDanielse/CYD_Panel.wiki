**Controls visibility and color of Led's on the main panel**<br>

Depending on the layout the panel has between 16 and 22 led's each with it's own channel (Led_1..22)<br>
A led can be set to a color (and visible) by sending a color to it.<br>
A led can be set visible by sending a bool (`true` or `false`) to it.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Set visibility true = visible|
|CYD_COLOR, [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)| Changes text color. |


**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When button is clicked. |

### Example:
```C
...
  Panel.send(CYD_Led_1, CYD_COLOR,  CYD_YELLOW); // set led 1 yellow
  Panel.send(CYD_Led_2, false);  // set led 2 invisible
...
```
### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [Basic Examples Button](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#button-a)
