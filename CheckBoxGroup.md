# CheckBoxGroup

[CheckBoxGroup.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/CheckBoxGroup.h)
[CheckBoxGroup.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/CheckBoxGroup.cpp)

A CheckBoxGroup is used to select multiple option from a group of CheckBoxes.
It is derived from the Control class and inherits its members.

'''
CheckBoxGroup(int x, int y, std::string lab, std::vector<std::string> b={});
'''

Parameter | Description
----------|------------
x | X position
y | Y position
lab | Text label
b | vector of labels for the group's CheckBoxes




## Member Variables

Member | Description
-------|------------
Rectangle *base | base of the CheckBoxGroup
Text *label | label of the CheckBoxGroup
std::vector<CheckBox *> boxes | all the CheckBoxes in the group



## Public Functions

### getLabel

Returns the label of the CheckBoxGroup.

'''
std::string getLabel();
'''

### getSelection

Returns the labels of all the selected CheckBoxes.

'''
std::vector<std::string> getSelection();
'''



### setLabel

Sets the text label of the CheckBoxGroup.

'''
bool setLabel(std::string lab);
'''

Parameter | Description
----------|------------
lab | new text label of the CheckBoxGroup

### setSelection

Sets which CheckBoxes are selected.

'''
bool setSelection(std::vector<std::string> s);
'''

Parameter | Description
----------|------------
s | the labels of which CheckBoxes to select



### addBox

Adds a CheckBox to the group.

'''
bool addBox(std::string b);
'''

Parameter | Description
----------|------------
b | label for the new CheckBox
