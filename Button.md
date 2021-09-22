# Button

[Button.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/Button.h)
[Button.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/Button.cpp)

A Button is a control to handle click events.
It is derived from the Control class and inherits its members.
A derived class is needed to define what a Button does on left, right, or middle click.
[ComboBox](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/ComboBox.cpp) has a good
example of this in the form of the ComboBoxButton class.

'''
Button(int x, int y, std::string lab);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
lab | Text label

'''
Button(int x, int y, Icon *ico);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
ico | Button icon





## Member Variables

Member | Description
-------|------------
Rectangle *base | base of the Button
Text *text | label of the Button
Icon *icon | icon of the Button
bool hasLeftClick | Can the Button handle left clicks?
bool hasRightClick | Can the Button handle right clicks?
bool hasMiddleClick | Can the Button handle middle clicks?



## Public Functions

### getLabel

Returns the label of the Button.

'''
std::string getLabel();
'''

### getIcon

Returns a pointer to the Icon of the Button.

'''
Icon *getIcon();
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

### setLabel

Sets the text label of the Button.

'''
bool setLabel(std::string lab);
'''

Parameter | Description
----------|------------
lab | new text label of the Button

### setIcon

Sets the Icon of the Button.

'''
bool setIcon(Icon *ico);
'''

Parameter | Description
----------|------------
ico | new Icon of the Button



### leftClick

What happens when the Button is left clicked.

'''
bool leftClick();
'''

### rightClick

What happens when the Button is right clicked.

'''
bool rightClick();
'''

### middleClick

What happens when the Button is middle clicked.

'''
bool middleClick();
'''
