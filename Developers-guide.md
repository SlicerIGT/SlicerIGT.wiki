* Follow this guide to set up your development environment.
* Follow instructions on Slicer website to build Slicer. This page contains only suggestions specific to the SlicerIGT group.
* To contribute to SlicerIGT modules, fork the module you wish to develop. Perform any modifications you wish and simply make a pull request and we will review your changes!

# Notes for building Slicer

## Windows
* Supported OS: 64-bit Windows 7 (and higher)
* Supported compiler: Visual Studio 2008 Professional with custom option: "X64 Compilers and Tools". Other compilers may be used, but are not supported.
* Qt 64-bit package is not available. Need to build QT on own machine.
* Debug and Release mode QT builds to be done in separate folders, starting from source code.
* When building Slicer, create one source folder and two separate build folders for Debug and Release.

# Build SlicerIGT extension

## Windows
* SlicerIGT has a superbuild. It downloads source code folders and compiles modules in "compile-time".
* Clone this repository (https://github.com/SlicerIGT/SlicerIGT.git)
* Create separate folders for build methods (e.g. SlicerIGT-Debug and SlicerIGT-Release) outside the source folder (SlicerIGT).
* Before configure in CMake, add an entry named "Slicer_DIR", type PATH, value set to the Slicer-build folder of the corresponding Slicer build (in Release or Debug folder of your Slicer build).
* After you generate the project with CMake, build ALL_BUILD in the SlicerIGT solution. This will clone the source code for all modules and compile them.
* To make your built modules show up in Slicer, open "Edit / Application settings / Modules" and add the respective SlicerIGT build folder to the additional module paths. E.g. in Debug mode .../SlicerIGT-Debug/lib

# Other useful information
### How to make SlicerIGT modules appear in my Slicer after they are successfully built?
Add the output binary folder of SlicerIGT to the additional module search paths in Slicer. Edit/Application settings/Modules/Additional module paths. Add the folder here that contains the module dll files, e.g. SlicerIGT\Debug\inner-build\lib\Slicer-4.2\qt-loadable-modules\Debug\
### Slow start-up in Visual Studio Debug mode
It took me about 30 seconds for Visual Studio to start PlusServer in debug mode.
I searched on the web and found (http://stackoverflow.com/questions/589338/slow-debugging-issue-in-visual-studio) that I should delete the .suo and .ncb file to resolve this. I removed these files and now the application starts in debug mode immediately.