# Circle

[Circle.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Circle.h)
[Circle.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Circle.cpp)

The Circle class is derived from the DrawObject class.

'''
Circle(int x, int y, uint r, Color color=Color());
'''

Parameter | Description
----------|------------
x | X position
y | Y position
r | Radius
color | Fill color. Defaults to transparent



## Member Variables

Member | Description
-------|------------
uint radius | radius of the circle
Color fillColor | color of the circle


## Public Functions

### getRadius

Tells the radius of the circle.

'''
int getRadius();
'''

### getFillColor

Tells the color of the cirlce.

'''
Color getFillColor();
'''



### setRadius

Set the radius of of the circle.

'''
bool setRadius(uint r);
'''

Parameter | Description
----------|------------
r | new radius of the circle

### setFillColor

Set the color of the circle.

'''
bool setFillColor(Color color);
'''

Parameter | Description
----------|------------
color | new color of the circle
