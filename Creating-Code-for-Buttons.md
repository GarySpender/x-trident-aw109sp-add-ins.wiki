Creating code for buttons is fairly simple. 

You will need three things for each function you wish to control via a button.

You need a dataref for the button in x-plane.
 
A function which will set the state of the button via the dataref. 

A command defintion which allows mapping of a physical momentary button such as a those found on most joysticks to the function.

Taking each of these in turn the code to map a dataref to a variable looks like this;

dr_fuel_valve1          = find_dataref("aw109/cockpit/switch/fuel/sov1") 

This line of code maps the number one engine fuel shutoff valve position to a variable called dr_fuel_valve.

