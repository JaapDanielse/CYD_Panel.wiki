**Controls panel reset and layout choice**<br>
**The Reset channel resets the panel to the start condition**<br>
This can be used if more than one panel layout is used when switching layouts<br>

_Reserved to the Application Controls

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Reset panel |

### Example:
```C
Panel.send(Reset);
```
### Example:
```C
Panel.send(Reset, _LAYOUT_2);
```

### See also:

