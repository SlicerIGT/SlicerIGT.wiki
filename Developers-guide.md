Follow this guide to set up your development environment.

# Prerequisites

## Windows
* 64-bit Windows 7 (and higher) OS
* Visual Studio 2008 Professional with custom option: "X64 Compilers and Tools". Other compilers may be used, but are not supported.

# Build QT

## Windows
* 64-bit package is not available. Need to build QT on own machine.
* Follow instructions from here: http://www.slicer.org/slicerWiki/index.php/Documentation/4.2/Developers/Build_Instructions/Prerequisites/Qt
* Debug and Release mode QT builds to be done in separate folders, starting from source code.

# Build Slicer
* Follow instructions on Slicer website.

## Windows
* Suggestion: create one source folder and two separate build folders for Debug and Release.

# 4 Other useful information
### Slow start-up in Visual Studio Debug mode
It took me about 30 seconds for Visual Studio to start PlusServer in debug mode.
I searched on the web and found (http://stackoverflow.com/questions/589338/slow-debugging-issue-in-visual-studio) that I should delete the .suo and .ncb file to resolve this. I removed these files and now the application starts in debug mode immediately.