* Follow this guide to set up your development environment.
* We assume that you have build 3D Slicer according to the instructions on http://www.slicer.org
* To contribute to SlicerIGT modules: 1) Fork the module you wish to develop, 2) Perform any modifications you wish on the source code, 3) Make a pull request and we will review your changes.

# Notes for building Slicer

## Windows
* Note: Qt 64-bit installer package is not available. You need to build QT on your own machine.
* Debug and Release mode QT builds are to be done in separate folders, starting from source code.
* When building Slicer, you can create one source folder and two separate build folders for Debug and Release.

# Build the SlicerIGT extension
SlicerIGT has a superbuild. It downloads source code folders and compiles modules in "compile-time".

## Windows
* Clone this repository on your local computer: https://github.com/SlicerIGT/SlicerIGT.git
* Create separate folders for build methods (e.g. Debug and Release) outside the source folder (e.g. SlicerIGT).
* Before you configure the build by CMake, add an entry in CMake named **Slicer_DIR**, type PATH, value set to the **Slicer-build** folder of the corresponding Slicer build (in Release or Debug folder of your Slicer build).
* Generate the project with CMake, and build the **ALL_BUILD** project in the SlicerIGT solution.
* To make your modules appear in your Slicer after they are successfully built, open **Edit / Application settings / Modules / Additional module paths** and add the respective SlicerIGT build folder (with the module dll files) to the additional module paths. E.g. in Debug mode ...\SlicerIGT\Debug\inner-build\lib\Slicer-4.2\qt-loadable-modules\Debug\

# Other useful information
### Slow start-up in Visual Studio Debug mode
It took me about 30 seconds for Visual Studio to start PlusServer in debug mode.
I searched on the web and found (http://stackoverflow.com/questions/589338/slow-debugging-issue-in-visual-studio) that I should delete the .suo and .ncb file to resolve this. I removed these files and now the application starts in debug mode immediately.