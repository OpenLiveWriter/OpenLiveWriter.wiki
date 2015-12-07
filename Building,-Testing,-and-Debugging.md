# Building, Testing, and Debugging

## Required Software
The Writer source code targets the latest public build of Visual Studio 2015 on Windows. In order to edit, build and test the source code install Visual Studio 2015.

## Running the Code

* Clone the sources: `git clone https://github.com/OpenLiveWriter/OpenLiveWriter.git`
* In an Administrator command prompt `cd OpenLiveWriter` and run `.\install`

At this point, you can build and run inside Visual Studio 2015. A solution file is located at `.\src\managed\writer.sln`.

Alternatively, you can build at the command prompt:
* Run `.\build` to compile. The binaries are dropped in `.\src\managed\bin\Debug\i386\Writer\`
* Run `.\run` to launch Writer.