#Label

[Label.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/Label.h)
[Label.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/Label.cpp)

A Label is a persistent text element.
It is derived from the Control class and inherits its members.

'''
Label(int x, int y, uint s, std::string txt);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
s | font size
txt | text of the Label





## Member Variables

Member | Description
-------|------------
Text *text | Text the Label will display



## Public Functions

### getText

Returns the text of the Label.

'''
std::string getText();
'''



###setText 

Sets the text of the Label.

'''
bool setText(std::string s);
'''

Parameter | Description
----------|------------
s | new text of the Label
