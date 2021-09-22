# Image

[Image.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Image.h)
[Image.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Image.cpp)

The Image class is derived from the DrawObject class.

'''
Image(int x, int y, std::string fileName);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
fileName | path to the image file to load

'''
Image(int x, int y, uint w, uint h, Color color=Color());
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width
h | height
color | fill color of the image. Defaults to transparent



## Member Variables

Member | Description
-------|------------
SDL_Surface *image | SDL_Surface to store image data
std::string file | image file location
uint width | width
uint height | height
uint scale | image scale


## Public Functions

### getPixel

Returns the color of the pixel at the given X and Y position of the image.

'''
Color getPixel(uint x, uint y);
'''

Parameter | Description
----------|------------
x | X position
y | Y position

### getScale

Tells the scale of the image in pixels.

'''
int getScale();
'''



### setPixel

Set the color of the pixel at the given X and Y position to the given Color.

'''
bool setPixel(uint x, uint y, Color color);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
color | new color for the chosen pixel

### setScale

Set the scale of the image in pixels.

'''
bool setScale(uint s);
'''

Parameter | Description
----------|------------
s | new image scale




### resize

Resizes the image.

'''
bool resize(uint w, uint h, int xOff, int yOff, uint fillColor);
'''

Parameter | Description
----------|------------
w | new width
h | hew height
xOff | X offset of the base image
yOff | Y offset of the base image
fillColor | color to fill void space with




### load

Load an image from a file.

'''
bool load(std::string fileName);
'''

Parameter | Description
----------|------------
fileName | location of the image file to load
