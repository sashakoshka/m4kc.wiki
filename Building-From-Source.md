# On Linux

## Prerequisites

### Mandatory dependencies

- `clang` or `gcc`
- `SDL2` installed, as well as its development headers.

Note: if you use `gcc`, you will need to edit `build.sh`. This will be fixed in the future.

### Optional dependencies

- `gzexe`

Note: if you don't have `gzexe` installed, you cannot build a minified executable.

## Building

To build, run `.build.sh`. To build the minified version, add `small` as an argument. Running `build.sh run` will automatically build and run the program. Running `build.sh install` as root will build and install the program.

# On Windows

Note: building on Windows is slower because the entire program must be compiled every time. This project builds on Windows for distribution purposes only. There are no plans to make the Windows build process faster.

## Prerequisites

- Install [Mingw64](https://www.mingw-w64.org/) or similar
- Make sure `gcc` is installed, and accessible from the command line. You may need to add its location to your PATH
- Create the directory `win/bin`
- Create the directory `win/o`

## Building

Build the program by running `win-build.bat`.

## Running

In `win/bin`, there will be a file called `SDL2.dll`, and a file called `m4kc.exe`. In order for m4kc to run, it must be in the same directory as `SDL2.dll`. In the future, this file will be statically linked on windows.