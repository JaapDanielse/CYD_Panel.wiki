Color special strings can be used to set _Color and _BackColor on Display, Button, Led and Graph<br>

|Color name|Color|
|:----------|:-----:|
| _BLACK|$\color{#000}{\textsf{█}}$|
| _GRAY|$\color{#999}{\textsf{█}}$|
| _PURPLE|$\color{#909}{\textsf{█}}$|
| _DPURPLE***|$\color{#707}{\textsf{█}}$|
| _PINK|$\color{#f0f}{\textsf{█}}$|
| _LBLUE***|$\color{#8cf}{\textsf{█}}$|
| _BLUE|$\color{#55f}{\textsf{█}}$|
| _DBLUE***|$\color{#009}{\textsf{█}}$|
| _GREEN|$\color{#0c0}{\textsf{█}}$|
| _YELLOW|$\color{#fc0}{\textsf{█}}$|
| _ORANGE|$\color{#fa0}{\textsf{█}}$|
| _RED|$\color{#f00}{\textsf{█}}$|
| _BROWN|$\color{#a70}{\textsf{█}}$|
| _WHITE|$\color{#fff}{\textsf{█}}$|

```C
...
Panel.send(Button_1, _Color, _PINK);
Panel.send(Button_1, _BackColor, _GREEN);
...
```




### See also:




