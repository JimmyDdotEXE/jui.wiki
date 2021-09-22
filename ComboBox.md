# ComboBox

[ComboBox.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/ComboBox.h)
[ComboBox.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/ComboBox.cpp)

A ComboBox is used to select from multiple options with a search option.
It is derived from the Control class and inherits its members.

'''
ComboBox(int x, int y, uint w=96, uint h=24);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width. Defaults to 96
h | height. Defaultsto 24





## Member Variables

Member | Description
-------|------------
TextBox *textBox | TextBox to display selection and search options
Button *button | Button to expand and collapse the list of options
ListView *listView | list of all the options
Control *activeControl | which of the three sub-controls is active



## Public Functions

### getSelection

Returns the selected options.

'''
std::vector<std::string> getSelection();
'''



### setActive

Sets if the control is active.

'''
bool setActive(bool b);
'''

Parameter | Description
----------|------------
b | is the control active?

### setFocus

Set if the control is in focus.

'''
bool setFocus(bool b);
'''

Parameter | Description
----------|------------
b | is the control in focus?

### setList

Sets the list of options in the ListView.

'''
bool setList(std::vector<std::string> s);
'''

Parameter | Description
----------|------------
s | the new list of options

### setSelection

Sets which options are selected.

'''
bool setSelection(std::vector<std::string> s);
'''

Parameter | Description
----------|------------
s | which options to select
