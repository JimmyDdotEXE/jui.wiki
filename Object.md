# DrawObject

[DrawObject.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/DrawObject.h)
[DrawObject.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/DrawObject.cpp)

The DrawObject class is the base class for all JUI elements that can be drawn to a window.

'''
DrawObject();
'''



## Member Variables

Member | Description
-------|------------
double xPos | X position
double yPos | Y position
int offsetX | X offset
int offsetY | Y offset
double rotation | degrees of rotation
SDL_RendererFlip flip | direction of the flip
SDL_Rect *restrict | draw restriction
SDL_Texture *texture | texture that stores what to object looks like
BlendMode blend | blend mode of the object
bool redraw | flag to redraw the object
bool textureLock | flag that determines if the object is redrawn each frame


## Public Functions

### getX

This function returns a double of the object's X position in ether the Window or View that is handling it.

'''
double getX();
'''

### getY

This function returns a double of the object's Y position in ether the Window or View that is handling it.

'''
double getY();
'''

### getWidth

Get the width of the object in pixels.

'''
int getWidth();
'''

### getHeight

Get the height of the object in pixels.

'''
int getHeight();
'''

### getTotalWidth

Get the total width of the object in pixels. Total width includes any collapsable portions of a control.

'''
int getTotalWidth();
'''

### getTotalHeight

Get the total height of the object in pixels. Total height includes any collapsable portions of a control.

'''
int getTotalHeight();
'''

### getOffsetX

Get the X offset of the object.

'''
double getOffsetX();
'''

### getOffsetY

Get the Y offset of the object.

'''
double getOffsetY();
'''

### getRotation

Get the degrees of rotation of the object in degrees.

'''
double getRotation();
'''

### getFlip

Get the degrees of rotation of the object in degrees.

'''
SDL_RendererFlip getFlip();
'''

### getRestriction

Get the restriction of the object as a pointer to a SDL_Rect.

'''
SDL_Rect *getRestriction();
'''

### getBlendMode

Get the BlendMode of the object.

'''
BlendMode getBlendMode();
'''

'''
typedef enum{BLEND_NONE, BLEND_ALPHA} BlendMode;
'''




### setX

Set the X position of the object in either it's managing Window or View.

'''
bool setX(double x);
'''

Parameter | Description
----------|------------
x | new X position of the object

### setY

Set the Y position of the object in either it's managing Window or View.

'''
bool setY(double y);
'''

Parameter | Description
----------|------------
y | new Y position of the object

### setWidth

Set the width of the object in pixels.

'''
bool setWidth(uint w);
'''

Parameter | Description
----------|------------
w | new width of the object

### setHeight

Set the height of the object in pixels.

'''
bool setHeight(uint h);
'''

Parameter | Description
----------|------------
h | new height of the object

### setOffsetX

Set the X offset of the object in pixels.

'''
bool setOffsetX(int o);
'''

Parameter | Description
----------|------------
o | new X offset of the object

### setOffsetY

Set the Y offset of the object in pixels.

'''
bool setOffsetY(int o);
'''

Parameter | Description
----------|------------
o | new Y offset of the object

### setRotation

Set the degrees of rotation of the object in degrees.

'''
bool setRotation(double r);
'''

Parameter | Description
----------|------------
r | new rotation of the object in degrees

### setFlip

Set the direction the object is flipped.

'''
bool setFlip(SDL_RendererFlip f);
'''

Parameter | Description
----------|------------
f | flip direction. Uses [SDL_RendererFlip](https://wiki.libsdl.org/SDL_RendererFlip) as the type.

### setRestriction

Set the draw restriction of the object.

'''
bool setRestriction(int x, int y, uint width, uint height);
'''

Parameter | Description
----------|------------
x | X position of the restriction
y |	Y position of the restriction
width | width of the restriction
height | height of the restriction

### setRestriction

Set the draw restriction of the object.

'''
bool setRestriction(SDL_Rect *r);
'''

Parameter | Description
----------|------------
r | pointer to [SDL_Rect](https://wiki.libsdl.org/SDL_Rect) of the restriction

### setBlendMode

Set the BlendMode of the object.

'''
bool setBlendMode(BlendMode m);
'''

Parameter | Description
----------|------------
m | new BlendMode of the object

'''
typedef enum{BLEND_NONE, BLEND_ALPHA} BlendMode;
'''

### redrawObject

Flag the object to be redrawn.

'''
bool redrawObject();
'''


### draw

Used internally by JUI to draw the object.

'''
bool draw(SDL_Renderer *renderer);
'''

Parameter | Description
----------|------------
renderer | pointer to the [SDL_Renderer](https://wiki.libsdl.org/SDL_Renderer) to draw to

### free

Free all the memory used by the object.

'''
void free();
'''

### boundsCheck

Check if a given X and Y position are within the bounds of the object.

'''
bool boundsCheck(int x, int y);
'''

Parameter | Description
----------|------------
x | X position to check
y | Y position to check




## Protected Functions


### getTexture

Get a pointer to the [SDL_Texture](https://wiki.libsdl.org/SDL_Texture) of the object.

'''
SDL_Texture *getTexture();
'''

### setTexture

Set the texture of the object.

'''
bool setTexture(SDL_Texture *tex);
'''

Parameter | Description
----------|------------
tex | a pointer to the new [SDL_Texture](https://wiki.libsdl.org/SDL_Texture) of the object

### updateTexture

Update the texture of the object.

'''
bool updateTexture(SDL_Renderer *renderer);
'''

Parameter | Description
----------|------------
renderer | pointer to the [SDL_Renderer](https://wiki.libsdl.org/SDL_Renderer) to be used in the update
