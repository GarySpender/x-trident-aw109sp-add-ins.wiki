Physical switches will usually have either one or two contacts and using these to map to buttons in the simulator can cause some unwanted side effects. 

Take the Honeycomb Bravo as an example it has a row seven double throw switches , which are usually mapped to devices in x-plane which have on/off states. 

If these are not mapped correctly there can be some odd side effects such as , on startup or once power is applied the system will become active when it isn't usually, an example being the autpilot engagement in the AW109SP this should not automatically re-engage after an inverter being switched off then on again, but if the autopilot is mapped to an on/off switch it won't behave correctly. For this reason it is usually best not to associate button datarefs with physical switches. 

To map physical switches to switches in the simulator requires the coding of on and off handlers and the use of two commands to set the dataref to  the correct state corresponding to the switch position. This can be seen in the Fuel script which now uses on and off code for the fuel valves.

To map physical switches to buttons in the simulator requires the coding of a handler which checks the state of the system (not the button) and sends a single button push to the button dataref in order to change the system of the system.