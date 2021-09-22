# SemiCircle

[SemiCircle.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/SemiCircle.h)
[SemiCircle.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/SemiCircle.cpp)

The SemiCircle class is derived from the DrawObject class.

'''
SemiCircle(int x, int y, uint r, Color color=Color());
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
Color fillColor | Color of the SemiCircle


## Public Functions

### getRadius

Returns the radius of the SemiCircle in pixels.

'''
int getRadius();
'''

### getFillColor

Returns the Color of the SemiCircle.

'''
Color getFillColor();
'''



### setRadius

Sets the radius of the SemiCircle in pixels.

'''
bool setRadius(uint r);
'''

Parameter | Description
----------|------------
r | new radius

### setFillColor

Sets the Color of the SemiCircle.

'''
bool setFillColor(Color color);
'''

Parameter | Description
----------|------------
color | new Color of the SemiCircle
