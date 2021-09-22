# ListView

[ListView.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/controls/ListView.h)
[ListView.cpp](https://github.com/JimmyDdotEXE/jui/blob/main/src/controls/ListView.cpp)

A ListView is control to display and select from a list of strings.
It is derived from the Control class and inherits its members.

'''
ListView(int x, int y, uint w, uint h, uint size=12);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width
h | height
size | font size. Defaults to 12

'''
ListView(int x, int y, uint w, uint h, std::vector<std::string> ls, uint size=12);
'''

Parameter | Description
----------|------------
x | X position
y | Y position
w | width
h | height
ls | list of options for the ListView
size | font size. Defaults to 12





## typedefs

'''
typedef enum{GENERAL, FIRST, WORD} e_Search;

typedef struct{
	Text text;
	Rectangle highlight;
} t_Entry;
'''


## Member Variables

Member | Description
-------|------------
uint fontSize | font size of list elements
Rectangle *base | base of the ListView
View *view | View to draw list elements to
std::vector<t_Entry *> selected | all the selected elements
std::vector<t_Entry *> searchList | all the elements that meet the current search parameters
std::vector<t_Entry> fullList | all the elements of the ListView



## Public Functions

### getSearchList

Returns all elements that meet the current search parameters.

'''
std::vector<t_Entry *> getSearchList();
'''

### getSelection

Returns all elements that are currently selected.

'''
std::vector<std::string> getSelection();
'''



### setFontSize

Sets the font size of the list elements.

'''
bool setFontSize(uint s);
'''

Parameter | Description
----------|------------
s | new font size

### setList

Sets the list of elements.

'''
bool setList(std::vector<std::string> s);
'''

Parameter | Description
----------|------------
s | new list of elements

### setSelection

Sets the selected element.

'''
bool setSelection(std::string s);
'''

Parameter | Description
----------|------------
s | the element to select

### setSelection

Sets the selected elements.

'''
bool setSelection(std::vector<std::string> s);
'''

Parameter | Description
----------|------------
s | the elements to select




### filter

Filter the elements of the ListView.

'''
bool filter(std::string s, e_Search type=GENERAL);
'''

Parameter | Description
----------|------------
s | string to filter by
type | type of search to filter by
