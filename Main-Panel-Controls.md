### Panel Overview
Overview of the  main panel controls.<br>
<img width="812" height="419" alt="CYD_Panel Channel Attributes" src="https://github.com/user-attachments/assets/a9484a71-312f-4605-a179-e83dc1005b12" />
<br>
Channel names in brown. Numbered channels: first number in blue "to range" between brackets.<br>

### Application Name
On the panel the ApplicationName can be set to identify the Arduino application running.<br>
Next to the text the text size and color can be set.<br>
Reserved Channel: [ApplicationName](https://github.com/JaapDanielse/CYD_Panel/wiki/ApplicationName-Channel)
<br>

### Displays (text)
Depending on the layout the panel has between 4 and 10 text displays<br>
The displays on the right side can be used over the full width of the text space.<br>
When the displays on the left side are made visible these overlap the left side of the right displays, resulting in two smaller displays.<br>
When a display is double clicked a (void) event over the Display_'x' channel is generated. This is similar to a button clicked.<br>
Reserved Channel: [Display_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/Display_'x'-Channel)
<br>

### Buttons
Depending on the layout the panel has between 6 and 18 buttons<br>
A button can be activated and deactivated. The button text, text size, color and back color can be set.<br>
When a button is clicked a (void) event over the Button_'x' channel generated.<br>
A Button auto repeats when held for more than 350 ms.<br>
Reserved Channel: [Button_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/Button_'x'-Channel)<br>

### Led's
Depending on the layout the panel has between 16 and 22 led's<br>
A Led can be activated and deactivated. The Led color can be set.<br>
Reserved Channel: [Led_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/Led_'x'-Channel)
<br>

### Sliders
Depending on the layout the panel has between 3 and 9 sliders<br>
The sliders, in the standard layouts, each overlap two buttons<br>
A slider value start at the left with zero. The maximum value can be set.<br>
Moving the slider generates a (series of) vp_int event over the Slider channel.<br>
The sliders < > markers can be used for single value changes.<br>
Reserved Channels: [Slider_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/Slider_'x'-Channel), 
[MaxSlider_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/MaxSlider_'x'-Channel)
<br>

### Graph
All layouts have three graphs: Graph_(1..3).<br>
Each graph can be set in a rolling and a static mode. [Graph_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/Graph_'x'-Channel)
<br>

## See also:
* [Basic Examples Button](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#button-a)
* [Basic Examples Slider](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#slider-b)
* [Basic Examples Rolling Graph](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#rolling-graph-d)
* [Basic Examples Static Graph](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples#static-graph-e)





