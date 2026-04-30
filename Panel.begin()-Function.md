**Executing the Panel.begin() function initializes the Panel Library.**<br>
The Panel.begin() allows to select a layout.<br>
If omitted CYD_LAYOUT_1 will be selected.<br>
The Panel.begin function must be executed in the Arduino setup() function.<br>

### Declaration
`void Panel.begin();`<br>
`void Panel.begin(CYD_layout);` (overload).<br>

### Example
Default<br>
```C
void setup() {
  Panel.begin(); // Initialize the panel communications. Default _LAYOUT_1
}
```
Alternative with layout selection<br>
```C
void setup() {
  Panel.begin(CYD_LAYOUT_2); // Initialize the panel communications
}
```
### See also
* [CYD_PanelConnected](https://github.com/JaapDanielse/CYD_Panel/wiki/CYD_PanelConnected-Channel) 
* [Reset (channel)](https://github.com/JaapDanielse/CYD_Panel/wiki/Reset-Channel)