[Icon.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Icon.h)\
[Icon.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Icon.cpp)

An Icon Image class that makes color swapping easier.
It is derived from the Image class and inherits its members.

```
Icon(std::string fileName);
```

Parameter | Description
----------|------------
fileName | path to the image file to load

```
Icon(uint w, uint h, Color color=Color());
```

Parameter | Description
----------|------------
w | width
h | height
color | fill color. Defaults to transparent



# Public Functions

## setColor

Sets all non-transparent pixels to the given color.

```
bool setColor(Color color);
```

Parameter | Description
----------|------------
color | new base color of the icon


## replaceColor

Replaces all of one color with another.

```
bool replaceColor(Color from, Color to);
```

Parameter | Description
----------|------------
from | color to swap out
to | color to swap in
