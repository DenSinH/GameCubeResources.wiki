Since I could not find any test ROMs for the GameCube, I decided to set up homebrew. One website that helped a lot with this is [this one, written for the NDS](https://whatroidoes.wordpress.com/2014/01/09/nds-development-tutorial-how-to-use-devkitpro-with-codeblocks-and-debug-with-insight/). Since I always have a hard time setting this stuff up, I'll reword it for how I set up GameCube homebrew development, but it's really very similar. 

I did this on windows, but on linux it is probably very similar.

First thing to do is install devkitPro from [here](https://devkitpro.org/wiki/Getting_Started). When you are installing devkitPro, make sure to select "GameCube development" as an option. This will install devkitPPC and liboGC, for making GameCube executables. When this is done, install the codeblocks IDE from [here](http://www.codeblocks.org/downloads). First thing to do is setting up the compiler

### Setting up the compiler

This part is very similar to the NDS steps but with other files mostly:

  - Go to menu "settings > compiler".
  - Choose "GNU GCC COMPILER" from the drop down menu entitled "Selected compiler".
  - Click on "Copy" and enter a name you like to give the compiler, I just went with "DevKitPro PPC Compiler". Then click "OK".
  - A window reminding you to set toolchains might appear, they might also have been set by default. Click "OK"
  - Click the "Toolchain executables" tab.
  - Set "Compiler’s installation directory" to wherever msys2 is in your devkitPro installation folder, for me it was "D:\devkitpro\msys2".
  - Click the "Additional Paths" tab.
  - Click "add" and enter the path of the `bin` folder in the devkitPPC folder. For me it was in "D:\devkitpro\devkitPPC\bin". Click "OK"
  - Go back to the "Program Files" tab and fill in the following settings:

|                          |                      |
|--------------------------|----------------------|
| C compiler:              | powerpc-eabi-gcc.exe |
| C++ compiler:            | powerpc-eabi-c++.exe |
| Linker for dynamic libs: | powerpc-eabi-c++.exe |
| Linker for static libs:  | powerpc-eabi-ar.exe  |
| ...                      | ...                  |
| Make program:            | make.exe             |

After this is done, we can make a new project.

### Creating a template project

  - Go to menu "file -> new -> project", or click "new project" if you have no project open at the moment.
  - Select "Empty project", click "Go"
  - If a welcome message appears click "Next".
  - Enter a project name and folder, then click "Next"
  - Choose "DevKitPro PPC Compiler" as your compiler. (Or whatever you named it.)
  - You can check off "Create "Debug" configuration" as we won’t need it. "Finish"
  - When you installed devkitPPC, it came with some examples, copy the files from "D:\devkitpro\examples\gamecube\template" (or whatever the folder is relative to where you installed devkitPro in) to your newly created project’s directory.
  - In codeblocks rightclick on your new project in the management sidebar (right under "workspace").
  - Select "add files recursively" and navigate to your project's root directory. "OK".
  - Select all the files and press "OK"
  - You should now see two folders "Sources" and "Others" below your project in management sidebar.
  - Click the "+" left to Sources and again "+" left to the now visible "source" folder and doubleclick template.c.

When you press the compile hotkey (ctrl + F9), there will be some errors.

  - Go to menu "project -> properties".
  - Check "This is a custom Makefile".
  - Set "Execution directory" to "${PROJECT_DIR}" and click "OK"
  - Go to menu "project -> build options".
  - Make sure "DevKitPro PPC Compiler" (or the name you gave it) is the selected compiler.
  - Click on the ""Make" commands" tab.
  - Set the following values:

|                           |                             |
|---------------------------|-----------------------------|
| Build project/target:     | $make -f $makefile          |
| Compile single file:      | $make -f $makefile          |
| Clean project/target:     | $make -f $makefile clean    |
| Ask if rebuild is needed: | $make -q -f $makefile clean |

Now you can retry compiling the file. For me, it still did not work, as it said a directory was missing. In the Makefile, I saw it uses the ${DEVKITPPC} system variable to find the gamecube rules, and it was set to /opt/devkitPro/devkitPPC. To fix this path, go to your environment variables (Control Panel > System and Security > System and click "Advanced system settings", in the "Advanced" tab, click "Environment Variables"), then double click the values for DEVKITPRO and DEVKITPPC and set them to "D:\devkitpro" and "D:\devkitpro\devkitPPC" respectively (of course, relative to your devkitPro installation folder path), then hit OK. You can also change these variables from the command line if you know how.

After this, you might need to restart CodeBlocks, I am not sure, but now when you hit compile (ctrl + F9), CodeBlocks should compile the hello world program in to .dol and .elf formats, for you to run on a GameCube or on an emulator.