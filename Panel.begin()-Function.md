**Executing the Panel.begin() function initializes the Panel Library.**<br>
The Panel.begin() allows to select a layout.<br>
If omitted _LAYOUT_1 will be selected.<br>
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
  Panel.begin(_LAYOUT_2); // Initialize the panel communications
}
```
### See also
