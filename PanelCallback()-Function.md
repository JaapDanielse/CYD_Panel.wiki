**The PanelCallback() function is called when events are coming from the panel. It must be implemented inside YOUR code.**<br>
The name and structure `void PanelCallback(vp_channel event)` are defined in CYD_Panel.h.<br>
The function will be called if an event is detected by the the `Panel.receive()` function.<br>
PanelCallback has one attribute, the event (channelid)<br>
If an event is accompanied by a value this is available in the [Panel Variables](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel-Variables).<br>

### Declaration

`void PannelCallback(CYD_channel event);`

### Example

```C
void PanelCallback(vp_channel event) { // Panel callback routine
  switch (event) {
    case PanelConnected: // Event received when connected to the panel
      Panel.send(ApplicationName,"Minimal"); // Set the application name
      Panel.send(Led_1, _Color, _BLACK); // Led 1 off
      Panel.send(Button_3,"on/off"); // Button 3 visible, text "on\noff"
      Panel.send(Slider_1,"value"); // Slider 1 visible, text "value" (max slider default = 100)
      break;

    case Button_3: 
      Power = !Power; // toggle power
      if(Power) Panel.send(Led_1, _Color, _RED); else Panel.send(Led_1, _Color, _BLACK); // set led to reflect Power value
      break; 

    case Slider_1: 
      ValueChange(Panel.vpr_int); // call routine to handle complex changes.
      break; 
    
    default: break; // default must be present to avoid warnings.
  }
}
```

### See also
* [Panel.receive()](https://github.com/JaapDanielse/CYD_Panel/wiki/Panel.receive()-Function)
* [Basic Examples](https://github.com/JaapDanielse/CYD_Panel/wiki/Basic-Examples)

