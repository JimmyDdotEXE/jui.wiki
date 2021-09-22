# View

[View.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/View.h)
[View.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/View.cpp)

A View is a control for viewing DrawObjects and Controls in a scrollable space.
It is derived from the Control class and inherits its members.

'''
View(int x, int y, uint w, uint h);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width
h | height




## Member Variables

Member | Description
-------|------------
uint width | width
uint height | height
int viewX | X position of the content in the View
int viewY | Y position of the content in the View
uint viewWidth | width of the content in the View
uint viewHeight | height of the content in the View
SDL_Texture *view | texture to store the contents of the View
Color clearColor | Color used to clear the View
bool verticalLock | is the View prevented from scrolling vertically?
bool horizontalLock | is the View prevented from scrolling horizontally?
ScrollBar *verticalBar | ScrollBar to scroll vertically
ScrollBar *horizontalBar | ScrollBar to scroll horizontally
Rectangle *scrollCorner | fills in the gap where the two ScrollBars meet
Control *activeControl | the active sub-Control
std::vector<DrawObject *> drawQueue | all the DrawObjects waiting to be drawn
std::vector<Control *> controls | all Controls being handled by the View



## Public Functions

### setViewWidth

Sets the width of the content in the View.

'''
bool setViewWidth(uint w);
'''

Parameter | Description
----------|------------
w | new width of the content

### setViewHeight

Sets the height of the content in the View.

'''
bool setViewHeight(uint h);
'''

Parameter | Description
----------|------------
h | new height of the content

### setVerticalLock

Sets if the content can be scrolled vertically.

'''
bool setVerticalLock(bool b);
'''

Parameter | Description
----------|------------
b | is the content prevented from being vertically scrolled?

### setHorizontalLock

Sets if the content can be scrolled horizontally.

'''
bool setHorizontalLock(bool b);
'''

Parameter | Description
----------|------------
b | is the content prevented from being horizontally scrolled?



### clear

Sets the color to clear the screen with.

'''
bool clear(Color color=Color());
'''

Parameter | Description
----------|------------
color | Color to clear the screen with. Defaults to transparent



### drawObject

Adds a DrawObject to the View's draw queue.

'''
bool drawObject(DrawObject *object);
'''

Parameter | Description
----------|------------
object | pointer to the object to add the the draw queue



### addControl

Add a control to the View.

'''
bool addControl(Control *control);
'''

Parameter | Description
----------|------------
control | control to be added

### removeControl

Remove a control from the View.

'''
bool removeControl(Control *control);
'''

Parameter | Description
----------|------------
control | control to be removed
