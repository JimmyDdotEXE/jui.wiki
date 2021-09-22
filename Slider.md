# Slider

[Slider.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/Slider.h)
[Slider.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/Slider.cpp)

A Slider is scrollable control that is used to control the value of a double variable.
It is derived from the Control class and inherits its members.

'''
Slider(int x, int y, uint size, double mi, double ma, double *n, e_Orien orien=HORIZONTAL);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
size | size of the Slider in pixels
mi | minimum value of the double
ma | maximum value of the double
n | pointer to the double variable that the Slider manages
orien | orientation of the Slider. Defaults to HORIZONTAL.




## Member Variables

Member | Description
-------|------------
double incrementSize | amount to scroll by with the moyse wheel
double min | minimum value of the double
double max | maximum value of the double
double *target | pointer to the double being managed
SemiCircle *edgeLeft | curved left/bottom edge
SemiCircle *edgeRight | curved right/top edge
Rectangle *baseLeft | area left/below the slider
Rectangle *baseRight | area right/above the slider
Circle *sliderBase | base of the slider
Circle *sliderMid | middle of the slider
e_Orien orientation |  orientation of the Slider
int grab | mouse position of most recent press/drag event




## Public Functions

### getMin

Returns the minimum allowed value of the managed double.

'''
double getMin();
'''

### getMax

Returns the maximum allowed value of the managed double.

'''
double getMax();
'''

### getTarget

Returns a pointer to double variable being managed.

'''
double *getTarget();
'''

### getValue

Returns the value of the double being managed.

'''
double getValue();
'''



### setActive

Sets the control to be active.

'''
bool setActive(bool b);
'''

Parameter | Description
----------|------------
b | is the control active?

### setMin

Sets the minimum allowed value of the double.

'''
bool setMin(double m);
'''

Parameter | Description
----------|------------
m | new minimum allow double value

### setMax

Sets the maximum allowed value of the double.

'''
bool setMax(double m);
'''

Parameter | Description
----------|------------
m | new maximum allowed double value

### setTarget

Sets target double to manage.

'''
bool setTarget(double *t);
'''

Parameter | Description
----------|------------
t | new target pointer

### setValue

Sets the value of the managed double.

'''
bool setValue(double v);
'''

Parameter | Description
----------|------------
v | new value of the managed double
