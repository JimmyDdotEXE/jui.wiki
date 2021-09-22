# Toggle

[Toggle.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/Toggle.h)
[Toggle.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/Toggle.cpp)

A Toggle is a control to manage a bool.
It is derived from the Control class and inherits its members.

'''
Toggle(int x, int y, bool *a=NULL);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
a | pointer to a bool to be managed. Defaults to NULL.




## Member Variables

Member | Description
-------|------------
SemiCircle *baseLeft | the left most section of the base
SemiCircle *baseRight | the right most section of the base
Rectangle *baseMid | the middle section of the base
Circle *slider | the slider of the Toggle
bool *state | pointer to the bool variable being managed



## Public Functions

### getState

Returns a pointer to the variable being handled.

'''
bool *getState();
'''



### setFocus

Sets if the control is in focus.

'''
bool setFocus(bool b);
'''

Parameter | Description
----------|------------
b | is the control in focus?

### setState

Sets what bool pointer is being managed by the Toggle.

'''
bool setState(bool *a);
'''

Parameter | Description
----------|------------
a | new bool pointer to be managed by the Toggle
