# General

[General.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/General.h)
[General.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/General.cpp)

Stores color values.



### Type Definitions

'''
typedef unsigned int uint;
typedef unsigned char uchar;
typedef enum {UNDEFINED, UNIX, WIN} e_os;
'''



## Globals

'''
extern e_os sys;
extern std::string homeDir;

extern bool fullRedraw;

extern std::string fontLocation;
extern std::string iconLocation;

extern Color baseColor[];
extern Color highlightColor[];
extern Color *darkTheme[];
extern Color *lightTheme[];
extern Color *accent;

extern bool darkMode;
'''

Global | Description
-------|------------
sys | The OS running the program
homeDir | the system's home directory
fullRedraw | flag to redraw everything
fontLocation | location of the font file used by all text
iconLocation | location of the image file used as the icon
baseColor | the base colors of the color palette
highlightColor | the highlight colors of the color palette
darkTheme | the colors of the program's dark mode
lightTheme |the colors of the program's light mode 
accent | the program's accent color
darkMode | is the program in dark mode



## Public Functions

### start

Start everything needed for the backend.

'''
bool start();
'''

### stop

Stop everything needed for the backend.

'''
void stop();
'''



### loadPalette

Load the palette file the program will use.

'''
void loadPalette();
'''



### setCursor

Set what the cursor looks like.

'''
bool setCursor(SDL_SystemCursor c);
'''

Parameter | Description
----------|------------
c | [SDL_SystemCursor](https://wiki.libsdl.org/SDL_SystemCursor) to set the cursor to



### degreesToRadians

Convert degrees to radians.

'''
double degreesToRadians(double d);
'''

Parameter | Description
----------|------------
d | degrees to convert

### radiansToDegrees

Convert radians to degrees.

'''
double radiansToDegrees(double r);
'''

Parameter | Description
----------|------------
r | radians to degrees



### isNumeric

Is the given string numeric?

'''
bool isNumeric(std::string s);
'''

Parameter | Description
----------|------------
s | string to check



### numString

Convert a given int to a string.

'''
std::string numString(int num);
'''

Parameter | Description
----------|------------
num | int to convert

### stringInt

Convert a given string into an int.

'''
int stringInt(std::string s);
'''

Parameter | Description
----------|------------
s | string to convert

### stringLower

Convert all characters of a string to lowercase.

'''
std::string stringLower(std::string s);
'''

Parameter | Description
----------|------------
s | string to convert to lowercase



### round

Round a double based it's decimal.

'''
double round(double n);
'''
