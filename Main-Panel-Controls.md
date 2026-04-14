### Panel Overview
Overview of the main panel controls.<br>
<img width="672" height="408" alt="CYD_Panel MainPanel Controls" src="https://github.com/user-attachments/assets/79f4667e-7122-4e83-b529-2c70a1cb7705" /><br>
Channel names in brown. Numbered channels: first number in blue "to range" between brackets.<br>

### Application Name
On the panel the ApplicationName can be set to identify the Arduino application running.<br>
Next to the text the text size and color can be set.<br>
Reserved Channel: [ApplicationName](https://github.com/JaapDanielse/CYD_Panel/wiki/ApplicationName-Channel)
<br>

### (text) Displays
Depending on the layout the panel has between 4 and 10 tekst displays<br>
The displays on the right side can be used over the full width of the text space.<br>
When the displays on the left side are visible these overlay the left side of the right displays.<br>
When a display is double clicked a (void) event over the Display_'x' channel is generated. This is similar to a button clicked.<br>
Reserved Channel: [Display_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/Display_'x'-Channel)
<br>

### Buttons
There are 17 buttons. A button can be activated and deactivated. The button text, text size and color can be set.<br>
When a button is clicked a (void) event over the Button_'x' channel generated.<br>
Reserved Channel: [Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel)
<br>

### Led's
There are 13 Led's. A Led can be activated and deactivated. The Led color can be set.<br>
Reserved Channel: [Led_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Led_'x'-Channel)
<br>

### Sliders
There are five sliders four vertical, one horizontal. The sliders overlap with groups of three buttons.<br>
A slider value start at the bottom or left with zero. The maximum value can be set. Moving the slider generates a (series of) vp_int event over the Slider channel.<br>
The sliders < > markers can be used for single value changes.<br>
Reserved Channels: [Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel), 
[MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-Channel)
<br>

### Inputs
The main panel has two input fields. These can be used to request user input in a number value or text form which can be typed in by the user. In [Basic Examples](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples) is the F-Input example demonstrating this. 
The inputs can handle any number type and when submitted generate an event of the same type on the PanelInput_'x' channel. 
The Label of an input can be set. A minimum and maximum value can be assigned to an input, when used with a text input
this is interpreted as the minimum and maximum string lenght.<br>
Reserved Channels: [PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel),
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel),
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel),
[MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel)
<br>
### See also:
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>
