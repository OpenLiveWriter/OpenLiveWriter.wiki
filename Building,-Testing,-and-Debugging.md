# Building, Testing, and Debugging

## Required Software
The Writer source code targets the latest public build of Visual Studio 2015 on Windows. In order to edit, build and test the source code install Visual Studio 2015.

## Running the Code
* Clone the sources: `git clone https://github.com/OpenLiveWriter/OpenLiveWriter.git`
* `cd OpenLiveWriter`
* Run `.\build` to compile. The binaries are dropped in `.\src\managed\bin\i386\Writer\`
* In an Administrator command prompt run `.\install`
* Run `.\run` to launch Writer.

Alternatively, you can build and run inside Visual Studio 2015, though you will still need to run the `.\install` manually. A solution file is located at `src\managed\writer.sln`.