**Controls panel reset and layout choice**<br>
The Reset channel resets the panel to the start condition<br>
This can be used if more than one panel layout is used when switching layouts<br>

_Reserved to the Application Controls

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Reset panel |

### Example:
```C
Panel.send(CYD_Reset);
```
### Example:
```C
Panel.send(CYD_Reset, CYD_LAYOUT_2);
```

### See also:
* [Panel.send()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.send()-Function)
* [Main Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel)
* [Basic Examples Panel Demo](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#panel_demo-q)


