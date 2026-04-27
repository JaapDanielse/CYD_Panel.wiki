The main panel is visible directly when the panel starts.<br> 

<img width="835" height="612" alt="CYD_Panel MainPanel Overview" src="https://github.com/user-attachments/assets/1cc5b645-c2d3-4471-8aa2-9dbe86589c4d" /><br>
_Main panel in Layout_2. Channel names in brown_<br>

The main panel contains a number of controls and displays depending on the Layout used.<br>
The main panel and (and the other panels too) also allow to change panel between the main-, monitor- and info-panel. (top left small buttons)<br>

Using `Panel.send` or `Panel.sendf` you can configure the panel to show a selection of displays, buttons, sliders, led's and the ApplicationName.<br>
As soon as a panel object is addressed it becomes visible. You can set it invisible by sending a `false` to its channel.<br> 
Because the cheap yellow display is relatively small (2.8 inch) and has only has 320 x 240 pixel, I created a set of Layouts to choose from.<br>

The main Panel knows 4 predefined layouts:<br>

## _LAYOUT_1 (default)<br>

<img height="300" alt="CYD-Panel Layout_1 Buttons" src="https://github.com/user-attachments/assets/8b1f057b-775c-4373-aa73-aca52959712c" />
<img height="300" alt="CYD-Panel Layout_1 Sliders" src="https://github.com/user-attachments/assets/9da3e41d-e7ce-46d4-bd29-1f4e9b484115" />
<br>
Display panel 320 x 116 - 8 text displays<br>
<b>Display_(1..4)</b> (text): 280 x 29 (x4)<br>
<b>Display_(5..8)</b> (text): 140 x 29 (x4)<br>
  - small font 3 lines<br>
  - normal font 1 line<br>
  - large font 1 line<br>
<b>Button_(1..12)</b><br>
<b>Slider_(1..6)</b> (slider overlays 2 buttons)<br>
<b>Led_(1..20)</b><br>
<b>Graph_(1...3)</b><br>
<br>
<h2>_LAYOUT_2</h2>
<img height="300" alt="CYD-Panel_Layout_2 Buttons" src="https://github.com/user-attachments/assets/fab634f3-de44-42bf-94a0-f3db2c4b678f" />
<img height="300" alt="CYD-Panel_Layout_2 Sliders" src="https://github.com/user-attachments/assets/cb8667c0-5326-484a-a737-2e4d68dac38c" />
<br>
Display panel 320 x 170 - 10 text displays<br>
<b>Display_(1..5)</b> (text): 280 x 29 (x5)<br>
<b>Display_(6..10)</b> (text): 140 x 29 (x5)<br>
  - small font 3 lines<br>
  - normal font 2 lines<br>
  - large font 1 line<br>
<b>Button_(1..6)</b><br>
<b>Slider_(1..3)</b> (each slider overlays 2 buttons)<br>
<b>Led_(1..16)</b><br>
<b>Graph_(1..3)</b><br>
<br>
<h2>_LAYOUT_3</h2>
<img height="300" alt="CYD-Panel Layout_3 Buttons" src="https://github.com/user-attachments/assets/d0a67ea9-9277-4a2c-bba9-e0aefc1a9432" />
<img height="300" alt="CYD-Panel Layout_3 Sliders" src="https://github.com/user-attachments/assets/8560805c-2a06-46c3-aa20-b54f4f0f4ce5" />
<br>
Display panel 320 x 62 - 4 text displays:<br>
<b>Display_(1..2)</b> 280 x 31 (x2)<br>
<b>Display_(3..4)</b> 140 x 31 (x2)<br>
  - small font 3 lines<br>
  - normal font 1 line<br>
  - large font 1 line<br>
<b>Button_(1..18)</b><br>
<b>Slider_(1..9)</b> (each slider overlays 2 buttons)<br>
<b>Led_(1..22)</b><br>
<b>Graph_(1..3)</b><br>
<br>
<h2>_LAYOUT_4</h2>
<img height="300" alt="CYD-Panel Layout_4 Buttons" src="https://github.com/user-attachments/assets/2cdd1055-f415-4d56-97ae-c38c64be84a7" />
<img height="300" alt="CYD-Panel Layout_4 Sliders" src="https://github.com/user-attachments/assets/37c591a0-dab5-451f-a2d4-2cd119522042" />
<br>
Display panel 320 x 170 - 10 text displays<br>
<b>Display_(1..10)</b><br>
<b>Display_(1..5)</b> (text): 226 x 34 (x5)<br>
<b>Display_(5..10)</b> (text): 113 x 34 (x5)<br>
  - small font 3 lines<br>
  - normal font 2 lines<br>
  - large font 1 line<br>
<b>Button_(1..9)</b><br>
<b>Slider_(1..3)</b> (each slider overlays 2 buttons)<br>
<b>Led_(1..19)</b><br>
<b>Graph_(1..3)</b><br>
<br>

<h2>See also:</h2>
<li> <a href="https://github.com/JaapDanielse/CYD_Panel/wiki/Main-Panel-Controls">Main Panel Controls</a>