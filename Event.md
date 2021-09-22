# Event

[Event.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/Event.h)
[Event.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/Event.cpp)

Events are used by the Window and its Controls to handle and interpret user interactions.
An Event is structured as a linked-list.
Each Event functions as the head of a list with a tail list of the previous Events.



## Type Definitions

'''
typedef enum{
	e_MOUSEPRESS,
	e_CLICK,
	e_MOVE,
	e_DRAG,
	e_HOVER,
	e_HOLD,
	e_SCROLL,
	e_KEYPRESS,
	e_TEXTENTRY
} EVENT_EventType;
'''

'''
typedef enum{
	b_LEFT,
	b_RIGHT,
	b_MIDDLE
} EVENT_Button;
'''

'''
typedef enum{
	c_SINGLE,
	c_DOUBLE,
	c_TRIPLE
} EVENT_Click;
'''

'''
typedef enum{
	w_UP,
	w_DOWN,
	w_LEFT,
	w_RIGHT
} EVENT_ScrollDirection;
'''

'''
typedef enum{
	s_UP,
	s_DOWN
} EVENT_State;
'''

'''
typedef enum{
	m_NONE,
	m_SHIFT,
	m_CONTROL,
	m_ALT
} EVENT_Modifier;
'''



'''
Event(int x, int y, EVENT_Button b, EVENT_State s, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
b | button of Event
s | button state
t | tail of previous Events. Defaults to NULL

'''
Event(int x, int y, EVENT_Button b, EVENT_Click c, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
b | button of Event
c | number of button clicks
t | tail of previous Events. Defaults to NULL

'''
Event(int x, int y, int oldX, int oldY, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
oldX | X position of previous Event
oldY | Y position of previous Event
t | tail of previous Events. Defaults to NULL

'''
Event(int x, int y, int oldX, int oldY, EVENT_Button b, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
oldX | X position of previous Event
oldY | Y position of previous Event
b | button of the Event
t | tail of previous Events. Defaults to NULL

'''
Event(int x, int y, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
t | tail of previous Events. Defaults to NULL

'''
Event(int x, int y, EVENT_Button b, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
b | button of the Event
t | tail of previous Events. Defaults to NULL

'''
Event(int x, int y, EVENT_ScrollDirection s, EVENT_Modifier m, Event *t=NULL);
'''

Parameter | Description
----------|------------
x | X position of Event
y | Y position of Event
s | direction of the scroll wheel
m | modifier key being held
t | tail of previous Events. Defaults to NULL

'''
Event(SDL_Keycode k, EVENT_State s, EVENT_Modifier m, Event *t=NULL);
'''

Parameter | Description
----------|------------
k | key of the Event
s | state of the key
m | modifier key being held
t | tail of previous Events. Defaults to NULL

'''
Event(std::string s, Event *t=NULL);
'''

Parameter | Description
----------|------------
s | text that was entered
t | tail of previous Events. Defaults to NULL



## Member Variables

Member | Description
-------|------------
EVENT_EventType type | the type of the Event
EVENT_Button button | mouse button being used in the event
EVENT_Click click | number of clicks of a mouse button
EVENT_State mouseState | State of the mouse button
EVENT_ScrollDirection scroll | direction of a scroll Event
SDL_Keycode key | key being used in the Event
EVENT_State keyState | state of the key
EVENT_Modifier mod | modifier key being held
std::string text | string of a text entry event
int xPos | X position of the Event
int yPos | Y position of the Event
int previousX | X position of the previous Event
int previousY | Y position of the previous Event
uint timeStamp | time stamp of the Event
Control *control | The control that generated the Event
Event *tail | tail made of previous Events



## Public Functions

### getType

Returns the type of Event.

'''
EVENT_EventType getType();
'''

### getButton

Returns the mouse button of the Event.

'''
EVENT_Button getButton();
'''

### getClick

Returns the number of clicks of the mouse button.

'''
EVENT_Click getClick();
'''

### getMouseState

Returns the state of the mouse button.

'''
EVENT_State getMouseState();
'''

### getScrollDirection

Returns the direction of a scroll event.

'''
EVENT_ScrollDirection getScrollDirection();
'''

### getKey

Returns the SDL_KeyCode of the Event.

'''
SDL_KeyCode getKey();
'''

### getKeyState

Returns the state of the key of the Event.

'''
EVENT_State getKeyState();
'''

### getModifier

Returns the modifier key being held.

'''
EVENT_Modifier getModifier();

'''

### getText

Returns the string entered during a text entry event.

'''
std::string getText();
'''

### getX

Returns the X position of the Event.

'''
int getX();
'''

### getY

Returns the Y position of the Event.

'''
int getY();
'''

### getPreviousX

Returns the X position of the previous Event.

'''
int getPreviousX();
'''

### getPreviousY

Returns the Y position of the previous Event.

'''
int getPreviousY();
'''

### getTimeStamp

Returns the time stamp of the Event.

'''
uint getTimeStamp();
'''

### getControl

Returns a pointer to the Control that generated the Event.

'''
Control *getControl();
'''

### getTail

Returns the tail of the Event linked list made of previous Events.

'''
Event *getTail();
'''



### setControl

Sets the Control that claims the Event.

'''
bool setControl(Control *c);
'''

Parameter | Description
----------|------------
c | Control that claims the Event

### setTail

Sets the linked list of previous Events.

'''
bool setTail(Event *t);
'''

Parameter | Description
----------|------------
t | previous Event
