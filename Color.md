Color names can be used to set _Color and _BackColor on Display, Button, Led and Graph<br>

|Color name|Color|
|:----------|:-----:|
| CYD_BLACK|$\color{#000}{\textsf{█}}$|
| CYD_GRAY|$\color{#999}{\textsf{█}}$|
| CYD_PURPLE|$\color{#909}{\textsf{█}}$|
| CYD_PINK|$\color{#f0f}{\textsf{█}}$|
| CYD_LBLUE|$\color{#8cf}{\textsf{█}}$|
| CYD_BLUE|$\color{#55f}{\textsf{█}}$|
| CYD_DBLUE|$\color{#009}{\textsf{█}}$|
| CYD_GREEN|$\color{#0c0}{\textsf{█}}$|
| CYD_YELLOW|$\color{#fc0}{\textsf{█}}$|
| CYD_ORANGE|$\color{#fa0}{\textsf{█}}$|
| CYD_RED|$\color{#f00}{\textsf{█}}$|
| CYD_BROWN|$\color{#a70}{\textsf{█}}$|
| CYD_WHITE|$\color{#fff}{\textsf{█}}$|


### Example:
```C
...
Panel.send(CYD_Button_1, CYD_COLOR, CYD_PINK);
Panel.send(CYD_Button_1, CYD_BACKCOLOR, CYD_GREEN);
...
```

### See also:
* [Font](https://github.com/JaapDanielse/CYD_Panel/wiki/Font)



