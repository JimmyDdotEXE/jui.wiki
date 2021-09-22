# Quadrant

[Quadrant.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Quadrant.h)
[Quadrant.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Quadrant.cpp)

The Quadrant class is derived from the DrawObject class.

'''
Quadrant(int x, int y, uint r, Color color=Color());
'''

Parameter | Description
----------|------------
x | X position
y | Y position
r | radius
color | fill color. Defaults to transparent



## Member Variables

Member | Description
-------|------------
uint radius | radius
Color fillColor | Color of the Quadrant


## Public Functions

### getRadius

Returns the radius of the quadrant in pixels.

'''
int getRadius();
'''

### getFillColor

Returns the Color of the quadrant.

'''
Color getFillColor();
'''



### setRadius

Sets the radius of the quadrant in pixels.

'''
bool setRadius(uint r);
'''

Parameter | Description
----------|------------
r | new radius

### setFillColor

Sets the Color of the quadrant.

'''
bool setFillColor(Color color);
'''

Parameter | Description
----------|------------
color | new Color of the quadrant
