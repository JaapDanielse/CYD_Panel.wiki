InfoPanel allows the developer to create an "about message" and/or instructions for the user.<br>

<img alt="CYD_Panel InfoPanel" src="https://github.com/user-attachments/assets/c809aa29-96c6-4545-a6ac-9c86efc0865b" />

## Info Panel Controls
### InfoPanel, _InfoTitle
The InfoPanel has a title line which can be addressed through the _InfoTitle Parameter.<br>
[InfoPanel, _InfoTitle](https://github.com/JaapDanielse/CYD_Panel/wiki/InfoPanel-Channel)<br>

### InfoPanel (Info text)
The InfoPanel has up to 9 text lines.<br>
[InfoPanel](https://github.com/JaapDanielse/CYD_Panel/wiki/InfoPanel-Channel)<br> 

### Only Panel.send()!
Since the info Panel is intended to display static information which must be sent to the panel.<br>
To prevent copying data to the InfoPanel object you can only use the `Panel.send()` function to display data on the InfoPanel.<br>
This, in effect, only stores the pointer to the const char string in your code.<br>

## See also:
* [Main Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel)
* [Main Panel Controls](https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls)
* [InfoPanel](https://github.com/JaapDanielse/CYD_Panel/wiki/InfoPanel-Channel)
* [Monitor Panel](https://github.com/JaapDanielse/CYD_Panel/wiki/Monitor-Panel)
* [MonitorField_'x'](https://github.com/JaapDanielse/CYD_Panel/wiki/MonitorField_'x'-Channel)