# Building, Testing, and Debugging

## Required Software
The Writer source code targets the latest public build of Visual Studio 2015 on Windows. In order to edit, build and test the source code install Visual Studio 2015.

## Running the Code
* Clone the sources: `git clone https://github.com/OpenLiveWriter/OpenLiveWriter.git`
* `cd OpenLiveWriter`
* Run `.\build` to compile. The binaries are dropped in `.\src\managed\bin\i386\Writer\`
* In an Administrator command prompt run `.\install`
* Run `.\run` to launch Writer.

Alternatively, you can build inside Visual Studio 2015. A solution file is located at `src\managed\writer.sln`. Launching Writer under the Visual Studio debugger is not supported at this time.