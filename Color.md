# Color

[Color.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/Color.h)
[Color.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/Color.cpp)

Stores color values.

'''
Color(uchar r, uchar g, uchar b, uchar a=0xFF);
'''

Parameter | Description
----------|------------
r | red value
g | green value
b | blue value
a | alpha value. Defaults to 0xFF or 255

'''
Color(uint color=0x00000000);
'''

Parameter | Description
----------|------------
color | color value as 32 bit unsigned int. Defaults to 0x00000000 or 0




## Member Variables

Member | Description
-------|------------
uchar red | red value
uchar green | green value
uchar blue | blue value
uchar alpha | alpha value



## Public Functions

### getRed

Returns the red value of the color.

'''
uchar getRed();
'''

### getGreen

Returns the green value of the color.

'''
uchar getGreen();
'''

### getBlue

Returns the blue value of the color.

'''
uchar getBlue();
'''

### getAlpha

Returns the alpha value of the color.

'''
uchar getAlpha();
'''

### getUint

Returns the 32 bit color value.

'''
int getUInt();
'''



### setRed

Sets red value of the Color.

'''
void setRed(uchar r);
'''

Parameter | Description
----------|------------
r | new red value

### setGreen

Sets green value of the Color.

'''
void setGreen(uchar g);
'''

Parameter | Description
----------|------------
g | new green value

### setBlue

Sets blue value of the Color.

'''
void setBlue(uchar b);
'''

Parameter | Description
----------|------------
b | new blue value

### setAlpha

Sets alpha value of the Color.

'''
void setAlpha(uchar a);
'''

Parameter | Description
----------|------------
a | new alpha value

### setUint

Sets the 32 bit color value.

'''
void setUint(uint color);
'''

Parameter | Description
----------|------------
color | new color value



### invert

Inverts the red, green, and blue color values.

'''
void invert();
'''
