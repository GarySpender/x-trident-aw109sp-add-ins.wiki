Please do not blame xTrident if I have got any of these wrong, this is merely my interpretation of their dataref and command naming conventions. 

Using the DataRefTool by Lee C. Baker and found at [https://datareftool.com/](https://datareftool.com/) to explore the datarefs and commands related to the AW109SP and x-plane in general. 

In all of the examples below the use of double quotes is to indicate that all of the string between the quotes is the dataref or search string text, they do not form part of the dataref itself. 

The AW109SP specific datarefs begin with "aw109"

"button" is used in the name of datarefs which are set to 1 in the pressed state and 0 in the unpressed state. 

I cannot see a condition where a button will have a value other than 0 or 1 as it's state indicates a press or not. 

Buttons can be found in DataRefTool using "aw109.\*button" in the search box and ensuring the .\* (regex) button has been pressed in the datareftool dialog.

"switch" is used in the name of datarefs which are set to 1 (or more) in the switched on state and 0 in the switched off state.

Some switches may have values which exceed 1 , examples being the engine mode switches which have 3 states and the audio panel transmit selector which has about 10.

