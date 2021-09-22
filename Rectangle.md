# Rectangle

[Rectangle.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Rectangle.h)
[Rectangle.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Rectangle.cpp)

The Rectangle class is derived from the DrawObject class.

'''
Rectangle(int x, int y, uint w, uint h, Color color=Color());
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width
h | height
color | fill color. Defaults to transparent



## Member Variables

Member | Description
-------|------------
uint width | width of the Rectangle
uint height | height of the Rectangle
uint outlineThickness | thickness of the outline
Color fillColor | Color of the Rectangle
Color outlineColor | Color of the outline


## Public Functions

### getOutlineThickness

Returns the thickness of the rectangle's outline in pixels.

'''
int getOutlineThickness();
'''

### getFillColor

Returns the Color of the rectangle.

'''
Color getFillColor();
'''

### getOutlineColor

Returns the Color of the rectangle's outline.

'''
Color getOutlineColor();
'''



### setOutlineThickness

Sets the thickness of the rectangle's outline in pixels.

'''
bool setOutlineThickness(uint thickness);
'''

Parameter | Description
----------|------------
thickness | new thickness of the outline

### setFillColor

Sets the Color of the rectangle.

'''
bool setFillColor(Color color);
'''

Parameter | Description
----------|------------
color | new Color of the rectangle

### setOutlineColor

Sets the Color of the rectangle's outline.

'''
bool setOutlineColor(Color color);
'''

Parameter | Description
----------|------------
color | new Color of the rectangle's outline




### outline

Set the outline thickness and color in one funtion.

'''
bool outline(uint thickness, Color color=Color());
'''

Parameter | Description
----------|------------
thickness | new thickness of the outline
color | new Color of the rectangle's outline. Defaults to transparent
