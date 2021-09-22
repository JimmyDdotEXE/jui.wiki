# Line

[Line.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Line.h)
[Line.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Line.cpp)

The Line class is derived from the DrawObject class.

'''
Line(int x, int y, uint len, Color colo, e_Orien orien);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
len | length
colo | color
orien | orientation

'''
typedef enum{HORIZONTAL, VERTICAL} e_Orien;
'''



## Member Variables

Member | Description
-------|------------
e_Orien orientation | orientation of the line
uint length | line length
Color color | color of the line


## Public Functions

### getLength

Returns the length of the line in pixels.

'''
int getLength();
'''

### getColor

Returns the Color of the line.

'''
Color getColor();
'''



### setLength

Sets the length of the line in pixels.

'''
bool setLength(uint len);
'''

Parameter | Description
----------|------------
len | new length of the line

### setColor

Set the Color of the line.

'''
bool setColor(Color colo);
'''

Parameter | Description
----------|------------
colo | new Color of the line




### rotate

Rotate the line 90 degrees.

'''
void rotate();
'''
