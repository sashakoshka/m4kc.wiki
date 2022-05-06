# On Linux/Unix

## Prerequisites

### Mandatory dependencies

- `clang` or `gcc`
- `SDL2` installed, as well as its development headers.

Note: if you use `gcc`, you will need to edit `build.sh`. This will be fixed in the future.

### Optional dependencies

- `gzexe`

Note: if you don't have `gzexe` installed, you cannot build a minified executable.

## Building

The build script is highly flexible. Here is how to use it:

- `build.sh [all]`: build the program
- `build.sh <module>`: build a single module
- `build.sh clean`: remove all object files and binaries
- `build.sh redo`: rebuild the entire program
- `build.sh run`: build and run the program
- `build.sh install` rebuild the entire program, and install. should be run as root
- `build.sh uninstall` uninstall the program. should be run as root

A module is defined as a `.c` file. When building the program, the build script scans the entire `src` directory for `.c` files, compiles each one to a `.o` file (if it needs to be re-compiled), and links them all together.

Adding `small` as an argument to the end of the command will build the minified release version.

Note: there is currently a bug in the build script where if a header is modified, the modules that include that header won't be rebuilt. This causes random crashes and bugs. This issue will be fixed eventually, but in the meantime, the codebase is small enough that running `./build.sh` every time a definition in a header file is altered is not that big of a deal.

`build.sh` should be fully POSIX compliant, and not contain any bash-isms.

# Running

To run the program, run `./bin/m4kc` or `./bin/m4kc-debug` depending on which version you have built. You can also run `./build.sh run` to build and run the debug version automatically.

If you install the program by running `./build.sh install`, you should be able to launch the program by running the command `m4kc` or finding it in your application launcher or main menu. Note that to run it after it has been installed, `/usr/games` must be in your PATH. This will eventually be moved to `/usr/local/games`.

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