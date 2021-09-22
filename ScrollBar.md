# ScrollBar

[ScrollBar.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/ScrollBar.h)
[ScrollBar.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/ScrollBar.cpp)

A ScrollBar is scrollable control that is used in the View class.
It is derived from the Control class and inherits its members.

'''
ScrollBar(int x, int y, uint s, uint tS, uint iS, e_Orien orien=VERTICAL);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
s | size of the ScrollBar
tS | total size of the content being scrolled
iS | increment to scroll by with mouse wheel in pixels
orien | orientation of the ScrollBar. Defaults to VERTICAL




## Member Variables

Member | Description
-------|------------
e_Orien orientation | orientation of the ScrollBar
uint totalSize | total size of the content being scrolled
uint incrementSize | amount to be scrolled by the mouse wheel
uint viewSize | how much of the content is being viewed at a time
uint sliderSize | size of the slider in pixels
int padding | amount of space between the edge of the base and the edge of the slider
Rectangle *base | base of the ScrollBar
Rectangle *sliderMid | middle of the slider
SemiCircle *sliderTop | top/left of the slider
SemiCircle *sliderBottom | bottom/right of the slider
int grab | mouse position of most recent press/drag event



## Public Functions

### getTotalSize

Returns the total size of the content being scrolled.

'''
int getTotalSize();
'''

### getSliderSize

Returns the size of the slider.

'''
int getSliderSize();
'''

### getPos

Returns the position of the visible content in the total content.

'''
int getPos();
'''



### setActive

Sets the control to be active.

'''
bool setActive(bool b);
'''

Parameter | Description
----------|------------
b | is the control active?

### setTotalSize

Sets the total size of the content being scrolled.

'''
bool setTotalSize(uint s);
'''

Parameter | Description
----------|------------
s | the new size of the content in its entirety

### setSliderSize

Sets the size of the slider.

'''
bool setSliderSize(uint s);
'''

Parameter | Description
----------|------------
s | the new size of the slider

### setPos

Sets what position of the content is in view.

'''
bool setPos(uint pos);
'''

Parameter | Description
----------|------------
pos | new position to scroll to in the content



### scrollUp

Attempts to scroll the content up/left by the increment amount.

'''
bool scrollUp();
'''

### scrollDown

Attempts to scroll the content down/right by the increment amount.

'''
bool scrollDown();
'''
