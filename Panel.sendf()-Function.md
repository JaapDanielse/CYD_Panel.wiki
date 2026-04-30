**The Panel.sendf() function alows you to send formatted string data to the Panel.**<br>

### Declaration

`  void Panel.sendf( int Channel-ID, char *format, ...);`

The output is always a string which is sent to the specified channel.<br>

### Formatting
sendf uses the standard printf formatting convention but with some limitations:

_%[flags][width]specifier_

**specifiers**

|specifier|specifies|type|
|--|--|--|
|%c| character |byte|
|%d| signed decimal |int16 / byte|
|%ld| long signed decimal |int32 |
|%lld|long long signed decimal |int64 |
|%u| unsigned decimal | int16 |
|%lu| long unsigned decimal | int32
|%o| unsigned octal|any|
|%x| unsigned hex |any|
|%s| string |char*|
|%f| float|float / double|

**flags**
| flag | meaning|
|---|------------|
| - |left justify|
| + |force sign |
| 0 | pad zero’s|
| . | decimals (float)|
<br>

`sendf("%d", 10);` results in 10<br>
`sendf("%04d", 10);` results in 0010<br>
`sendf("%+04d", 10);` results in +0010<br>

### Examples:

```C
Panel.sendf(CYD_Display_1, “Test %d”, 10) // output: Test 10
Panel.sendf(CYD_Display_1, “Test %03d”, 10) // output: Test 010
Panel.sendf(CYD_Display_1, “Test %+d”, 10) // output: Test +10
Panel.sendf(CYD_Display_1, “Value %f”, 12.3456); // output: Value 12.34
Panel.sendf(CYD_Display_1, “Value %.4f”, 12.3456); // output 12.3456
```

### See also:
 * [PanelCallback()](https://github.com/JaapDanielse/CYD_Panel/wiki/PanelCallback()-Function)
 * [Panel.sendf()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.sendf()-Function)
 * [Basic Examples](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples)
