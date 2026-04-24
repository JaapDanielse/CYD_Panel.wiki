**Panel receive checks for incoming events (button click, slider move etc.) from the panel.**<br>
When an event occurs the PanelCalback() function which you need to create within your application
is called. For details on this see: [PanelCallback()](https://github.com/JaapDanielse/CYD_Panel/wiki/PanelCallback()-Function).<br>
The Panel.receive() function will typically be in the Arduino loop() function.<br>
The receive function must be called on a regular basis to enable control from the panel.<br>

### Declaration

`void Panel.receive();`

### Example

```C
void loop() {
  Panel.receive(); // Handle incoming panel data (must be in the loop)
...
}
```

### See also
* [PanelCallback()](https://github.com/JaapDanielse/CYD_Panel/wiki/PanelCallback()-Function)
* [Basic Examples](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples)
