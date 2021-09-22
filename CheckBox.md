# CheckBox

[CheckBox.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/CheckBox.h)
[CheckBox.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/CheckBox.cpp)

A CheckBox is a control that is meant to be used as part of a CheckBoxGroup.
It is derived from the Control class and inherits its members.

'''
CheckBox(int x, int y, std::string lab);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
lab | Text label




## Member Variables

Member | Description
-------|------------
Rectangle *base | base of the CheckBox
Rectangle *center | center of the CheckBox
Text *text | label of the CheckBox



## Public Functions

### getLabel

Returns the label of the CheckBox.

'''
std::string getLabel();
'''

### getPadding

Returns the numder of pixels between the box and the label.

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

Sets the text label of the CheckBox.

'''
bool setLabel(std::string lab);
'''

Parameter | Description
----------|------------
lab | new text label of the CheckBox
