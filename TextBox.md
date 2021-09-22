# TextBox

[TextBox.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/TextBox.h)
[TextBox.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/TextBox.cpp)

A TextBox is a control used to collect text from the user.
It is derived from the Control class and inherits its members.

'''
TextBox(int x, int y, uint w=120, uint h=24, std::string txt="");
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width. Defaults to 120.
h | height. Defaults to 24.
txt | label of the TextBox. Defaults to an empty string.




## Member Variables

Member | Description
-------|------------
Rectangle *base | base of the TextBox
Rectangle *highlightView | text highlight
Text *leftText | Text to the left of the cursor
Text *rightText | Text to the right of the cursor
Text *highlightText | Text that is currently highlighted
Text *label | label shown when the TextBox is empty
Line *cursor | cursor of the TextBox
Icon *leftGradient | gradient on the left side of the TextBox
Icon *rightGradient | gradient on the right side of the TextBox
std::string fullString | the string currently in the TextBox
uint cursorPos | current position of the cursor
bool mouseDown | is the mouse button down?
int mouseX | X position of the mouse
uint startTime | time in milliseconds that the TextBox was made active



## Public Functions

### getText

Returns the text in the TextBox.

'''
std::string getText();
'''



### setActive

Sets the control to be active.

'''
bool setActive(bool b);
'''

Parameter | Description
----------|------------
b | is the control active?

### setFocus

Sets if the control is in focus.

'''
bool setFocus(bool b);
'''

Parameter | Description
----------|------------
b | is the control in focus?

### setText

Sets the text of the TextBox.

'''
bool setText(std::string s);
'''

Parameter | Description
----------|------------
s | new text for the TextBox
