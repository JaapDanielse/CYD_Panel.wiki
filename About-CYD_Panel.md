## Credits
CYD_Panel was created by Jaap Daniëlse<br>

Functional, Application design, Development and Documentation: Jaap Daniëlse<br>
C++ and Object structure advice: Tim Daniëlse<br> 
Documentation review: Floor Daniëlse<br>

© 2026, J.C. Daniëlse, Published under GPL-3.0 License<br>

## In the beginning
...there was VirtualPanel running on Windows and providing a small control and display panel for a usb connected device.<br>
Then came the Cheap Yellow display, and it seemed a perfect basis to develop something similar but as hard panel rather than a virtual one.<br>
So I did some experiments with the CYD and found that the LVGL library gives pretty results but also makes big claims on the memory and performance.<br>
Then I tried to build a very simple panel using just the TFT_eSPI library by Bodmer (which is also used underneath LVGL).<br>
This worked fine for me, was relatively small and fast enough. So I transformed my small panel into an C++ library with Objects for each of the UI components in the panel.<br> This was OK but when I ran a somewhat more demanding user application on it, the panel became sluggish.<br>
Having two cores on the ESP-WROOM-3, I moved the panel to core 0 and left the user application on core 1 with a send / receive mechanism in between.<br>
This worked just fine.<br>

Then there was ESPNow. It was there long before but I never did anything with it.<br>
It occurred to me that it would be great to have the possibility of using the panel as a remote control over another MCU.<br>
So I figured out how to setup ESPNow to do a broadcast and auto-pair connection from a library to be used on the remote client.<br>
This succeeded quite well. So now it is real easy to setup remote control of an experiment without a lot of breadboard wires.<br>

Before releasing the CYD_Panel and CYD_Panel_ESPNow libraries, I went over some of my design choices with my son Tim, who is a professional C++ developer.<br>
He pointed out to me that the way I had defined names for different things are not really OK.<br>
The choice was to use the namespace and class construction or the standard C-style. This suited me better.<br>
So I made some adjustments starting all names with CYD_. Most names are in uppercase, which seems to be the standard, but I could not bring myself to
uppercase all the channel names. So I left them as they were with CYD_ in front.<br> 









