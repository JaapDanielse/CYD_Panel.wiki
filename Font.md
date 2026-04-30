Text size special string can be used for Display_'x', Button_'x'<br>

|size string|meaning |
|------|---------------------|
|CYD_SMALL| Small font (8 pixel)|
|CYD_NORMAL| Normal font (16 pixel) (default) |
|CYD_BIG| Big font (28 pixel)|

```C
...
  Panel.send(CYD_Button_1, CYD_FONT, CYD_BIG);
...
```

### See also
* [Color](https://github.com/JaapDanielse/CYD_Panel/wiki/Color)
