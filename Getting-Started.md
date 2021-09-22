# Getting Started

## Main File

You'll want to include [General.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/General.h), [Window.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/Window.h), and [Controls.h](https://github.com/JimmyDdotEXE/jui/blob/main/include/Controls.h) in your project's main file.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


int main(int argc, char *argv[]){

}
'''

You need to declare the extern variables fontLocation and iconLocation before the main funtion.
These variables need to be declared and defined to be the locations of font file for all text and
image file for the icon respectively.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){

}
'''

Next, you need to call loadPalette() and start() to initialize the color scheme  and backend
respectively.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();
}
'''

A Window will be needed to handle controls.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");
}
'''

Then you need to use a while-loop to keep the program running while the window is open.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");

	while(win.isReady()){

	}
}
'''

After the creation of the Window and before the while-loop is where you define Controls and add them
to the Window.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");

	/*
		define controls here
		add them to the window
	*/

	while(win.isReady()){

	}
}
'''

The Controls of the Window need to be handled and drawn on each run of the loop.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");

	/*
		define controls here
		add them to the window
	*/

	while(win.isReady()){
		win.handleEvents();

		win.drawControls();
	}
}
'''

Any recurring actions or logic of the program should be placed between the handleEvents() and
drawControls() calls.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");

	/*
		define controls here
		add them to the window
	*/

	while(win.isReady()){
		win.handleEvents();

		/*
			the logic of the program goes here
		*/

		win.drawControls();
	}
}
'''

The frame needs to be posted to the Window after each run of the loop.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");

	/*
		define controls here
		add them to the window
	*/

	while(win.isReady()){
		win.handleEvents();

		/*
			the logic of the program goes here
		*/

		win.drawControls();

		win.postFrame();
	}
}
'''

Finally, the backend needs to be stopped after the Window has been closed.

'''
#include "General.h"
#include "Window.h"
#include "Controls.h"


std::string fontLocation = "SourceCodePro-Regular.ttf";
std::string iconLocation = "Untitled.png";


int main(int argc, char *argv[]){
	loadPalette();
	start();

	Window win(480, 360, "Test Window");

	/*
		define controls here
		add them to the window
	*/

	while(win.isReady()){
		win.handleEvents();

		/*
			the logic of the program goes here
		*/

		win.drawControls();

		win.postFrame();
	}

	stop();
}
'''



## Makefile

Example of a Makefile to build for Linux.

'''
OBJS = main.cpp /src/*.cpp jui/src/objects/*.cpp jui/src/controls/*.cpp

CC = g++

INCLUDE_PATHS = -Iinclude -Ijui/include

COMPILER_FLAGS = -g -w

LINKER_FLAGS = -lSDL2 -lSDL2_image -lSDL2_ttf

OBJ_NAME = name

all: $(OBJS)
	$(CC) $(OBJS) $(INCLUDE_PATHS) $(COMPILER_FLAGS) $(LINKER_FLAGS) -o $(OBJ_NAME)
'''

Example of a Makefile to build for Windows.

'''
OBJS = main.cpp /src/*.cpp jui/src/objects/*.cpp jui/src/controls/*.cpp

CC = g++

INCLUDE_PATHS = -Iinclude -Ijui/include -IC:/mingw_dev_lib/include -IC:/mingw_dev_lib/include/SDL2

LIBRARY_PATHS = -LC:/mingw_dev_lib/lib

COMPILER_FLAGS = -g -w

LINKER_FLAGS = -lSDL2 -lSDL2_image -lSDL2_ttf -lmingw32 -lSDL2main

OBJ_NAME = name

all: $(OBJS)
	$(CC) $(OBJS) $(INCLUDE_PATHS) $(LIBRARY_PATHS) $(COMPILER_FLAGS) $(LINKER_FLAGS) -o $(OBJ_NAME)
'''

These Makefiles assume the Makefile and JUI are both in your project's base directory.
