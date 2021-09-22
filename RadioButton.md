# RadioButton

[RadioButton.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/RadioButton.h)
[RadioButton.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/RadioButton.cpp)

A CheckBox is a control that is meant to be used as part of a CheckBoxGroup.
It is derived from the Control class and inherits its members.

'''
RadioButton(int x, int y, std::string lab);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
lab | Text label




## Member Variables

Member | Description
-------|------------
Circle *base | base of the RadioButton
Circle *trim | trim around the base
Circle *center | center of the RadioButton
Text *text | label of the RadioButton



## Public Functions

### getLabel

Returns the label of the RadioButton.

'''
std::string getLabel();
'''

### getPadding

Returns the numder of pixels between the Circle and the label.

'''
int getPadding();
'''



### setActive

Sets if the control is active.

'''
bool setActive(bool b);
'''

Parameter | Description
----------|------------
b | is the control active?

### setLabel

Sets the text label of the RadioButton.

'''
bool setLabel(std::string lab);
'''

Parameter | Description
----------|------------
lab | new text label of the RadioButton
