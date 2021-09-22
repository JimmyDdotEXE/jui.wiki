# Text

[Text.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/objects/Text.h)
[Text.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/objects/Text.cpp)

The Text class is derived from the DrawObject class.

'''
Text(uint size, std::string s, Color c=Color(), bool wspace=false);
'''

Parameter | Description
----------|------------
size | font size
s | string of the text
c | color of the text. Defaults to transparent
wSpace | does the font size take top white space into account. Defaults to false.

'''
Text(int x, int y, uint size, std::string s, Color c=Color(), bool wSpace=false);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
size | font size
s | string of the text
c | color of the text. Defaults to transparent
wSpace | does the font size take top white space into account. Defaults to false.



## Member Variables

Member | Description
-------|------------
SDL_Surface *text | SDL_Surface pointer to store the image text
TTF_Font *font | pointer to the font used by the text
std::string str | string of the text
uint fontSize | font size. Takes whitespace setting into account
uint actualSize | actual font size. Doesn't take whitespace setting into account
Color color | color of the text
bool whitespace | Does the font size take top whitespace into account?
uint topPadding | How much padding is above the text when rendered
uint bottomPadding | How much padding is below the text when rendered
uint leftPadding | How much padding is to the left of the text when rendered
uint rightPadding | How much padding is to the right of the text when rendered



## Public Functions

### getFontSize

Returns the size of the font used by the text.

'''
int getFontSize();
'''

### getWhitespace

Tells if the font size takes the font's top whitespace into account.

'''
bool getWhitespace();
'''

### getString

Returns the string of the text.

'''
std::string getString();
'''

### getColor

Returns the color of the text.

'''
Color getColor();
'''

### getTopPadding

Returns how much padding is above the text.

'''
int getTopPadding();
'''

### getBottomPadding

Returns how much padding is below the text.

'''
int getBottomPadding();
'''

### getLeftPadding

Returns how much padding is to the left of the text.

'''
int getLeftPadding();
'''

### getRightPadding

Returns how much padding is to the right of the text.

'''
int getRightPadding();
'''

### getAscent

Returns how many pixels the text reaches above the baseline.

'''
int getAscent();
'''

### getDescent

Returns how many pixels the text reaches below the baseline.

'''
int getDescent();
'''



### setFontSize

Sets the size of the font in pixels.

'''
bool setFontSize(uint size);
'''

Parameter | Description
----------|------------
size | new size of the font

### setWhitespace

Sets if the font size takes the top whitespace into account.

'''
bool setWhitespace(bool w);
'''

Parameter | Description
----------|------------
w | does to top whitespace effect font size?

### setString

Sets the string of the text.

'''
bool setString(std::string s);
'''

Parameter | Description
----------|------------
s | new string of the Text

### setColor

Sets the color of the text.

'''
bool setColor(Color c);
'''

Parameter | Description
----------|------------
c | new color of the font used by the text

### setTopPadding

Sets how much padding is above the text.

'''
bool setTopPadding(uint pad);
'''

Parameter | Description
----------|------------
pad | amount of top padding in pixels

### setBottomPadding

Sets how much padding is below the text.

'''
bool setBottomPadding(uint pad);
'''

Parameter | Description
----------|------------
pad | amount of bottom padding in pixels

### setLeftPadding

Sets how much padding is to the left of the text.

'''
bool setLeftPadding(uint pad);
'''

Parameter | Description
----------|------------
pad | amount of left padding in pixels

### setRightPadding

Sets how much padding is to the right the text.

'''
bool setRightPadding(uint pad);
'''

Parameter | Description
----------|------------
pad | amount of right padding in pixels

### setPadding

Sets how much padding is around the text.

'''
bool setPadding(uint pad);
'''

Parameter | Description
----------|------------
pad | amount of padding in pixels




### load

Load the font and text.

'''
bool load(uint size, Color c, std::string s);
'''

Parameter | Description
----------|------------
size | font size
c | font color
s | string of the text
