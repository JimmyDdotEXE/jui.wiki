# RadioBoxGroup

[RadioBoxGroup.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/RadioBoxGroup.h)
[RadioBoxGroup.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/RadioBoxGroup.cpp)

A RadioBoxGroup is used to select a single option from a group of RadioButtons.
It is derived from the Control class and inherits its members.

'''
RadioButtonGroup(int x, int y, std::string lab, std::vector<std::string> b={});
'''

Parameter | Description
----------|------------
x | X position
y | Y position
lab | Text label
b | vector of labels for the group's RadioButtons




## Member Variables

Member | Description
-------|------------
Rectangle *base | base of the RadioButtonGroup
Text *label | label of the RadioButtonGroup
std::vector<RadioButton *> buttons | all the RadioButtons in the group



## Public Functions

### getLabel

Returns the label of the RadioButtonGroup.

'''
std::string getLabel();
'''

### getSelection

Returns the label of the currently selected RadioButton.

'''
std::string getSelection();
'''



### setLabel

Sets the text label of the RadioButtonGroup.

'''
bool setLabel(std::string lab);
'''

Parameter | Description
----------|------------
lab | new text label of the RadioButtonGroup

### setSelection

Sets which RadioButton is selected.

'''
bool setSelection(std::string s);
'''

Parameter | Description
----------|------------
s | the label of the RadioButton to select



### addButton

Adds a RadioButton to the group.

'''
bool addButton(std::string b);
'''

Parameter | Description
----------|------------
b | label for the new RadioButton
