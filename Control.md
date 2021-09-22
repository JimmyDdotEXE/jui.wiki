# Control

[Control.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/Control.h)
[Control.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/Control.cpp)

The Control class is the base class for all JUI control elements.
It is derived from the DrawObject class so it inherits that class' members.

'''
Control();
'''



## Member Variables

Member | Description
-------|------------
bool active | is the control active?
bool focus | is the control in focus?
bool visible | is the control visible?
Window *window | a pointer the the Window currently handling the control
bool lockLeft | is the control locked to the left of the view?
bool lockRight | is the control locked to the right of the view?
bool lockTop | is the control locked to the top of the view?
bool lockBottom | is the control locked to the bottom of the view?
bool locksForceResize | do the edge locks for the control to change size?



## Public Functions

### getActive

Tells if the control is currently active.

'''
bool getActive();
'''

### getVisible

Tells if the control is visible.

'''
bool getVisible();
'''

### getLeftLock

Tells if the control is locked to the left of the view.

'''
bool getLeftLock();
'''

### getRightLock

Tells if the control is locked to the right of the view.

'''
bool getRightLock();
'''

### getTopLock

Tells if the control is locked to the top of the view.

'''
bool getTopLock();
'''

### getBottomLock

Tells if the control is locked to the bottom of the view.

'''
bool getBottomLock();
'''

### getLockResize

Tells if any edge locks will force the control to stretch when the view is resized.

'''
bool getLockResize();
'''

### getWindow

Get the Window currently handling the control.

'''
Window *getWindow();
'''




### setVisible

Set if the control is visible.

'''
bool setVisible(bool b);
'''

Parameter | Description
----------|------------
b | is the control visible?

### setLeftLock

Set if the control is locked to the left to the view.

'''
bool setLeftLock(bool b);
'''

Parameter | Description
----------|------------
b | is the control locked to the left of the view?

### setRightLock

Set if the control is locked to the right to the view.

'''
bool setRightLock(bool b);
'''

Parameter | Description
----------|------------
b | is the control locked to the right of the view?

### setTopLock

Set if the control is locked to the top to the view.

'''
bool setTopLock(bool b);
'''

Parameter | Description
----------|------------
b | is the control locked to the top of the view?

### setBottomLock

Set if the control is locked to the bottom to the view.

'''
bool setBottomLock(bool b);
'''

Parameter | Description
----------|------------
b | is the control locked to the bottom of the view?

### setLockResize

Set if edge locks force the control to change size when the view is resized.

'''
bool setLockResize(bool b);
'''

Parameter | Description
----------|------------
b | Will the edge locks force the control to resize when the view resizes?

### setWindow

Set the window that's managing the control.

'''
bool setWindow(Window *win);
'''

Parameter | Description
----------|------------
win | pointer to the Window that will handle the control




### handleEvent

Check is the control has a use for the given event. If it does, take the appropriate action.

'''
bool handleEvent(Event *event);
'''

Parameter | Description
----------|------------
event | pointer to the Event to try to use



### updateTheme

Update the theme of the control.

'''
bool updateTheme();
'''




## Protected Functions


### update

Update anything the control needs updated.

'''
void update();
'''
