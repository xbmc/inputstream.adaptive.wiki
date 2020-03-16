## Build on Windows (64 bit)

Prerequisites:

- Install [CMake](http://www.cmake.org/)
- Install [Git for Windows](https://git-for-windows.github.io/)
- Install [Visual Studio](https://visualstudio.microsoft.com/downloads/) (Optional)

1) Make a new folder (e.g. C:\PROJECTS\)
2) On the new folder, open the context menu and select `Git Bash Here` (or use CMD terminal, PowerShell)
3) In the terminal window:<br/>
Clone the Kodi master branch `git clone --branch master https://github.com/xbmc/xbmc.git`<br/>
Clone the ISA master branch `git clone --branch master https://github.com/peak3d/inputstream.adaptive.git`<br/>
(Change the branch names with the preferred branch)
4) Create the build folder `mkdir inputstream.adaptive/build/`
5) Open the build folder `cd inputstream.adaptive/build/`
6) Configure the build:<br/>
CMAKE_BUILD_TYPE can be "Debug" or "Release"<br/>
MAKE_INSTALL_PREFIX is the target folder where place the compiled files<br/>
If needed modify the parameters in the command line and then run:
<pre>
cmake -T host=x64 -DADDONS_TO_BUILD=inputstream.adaptive -DCMAKE_BUILD_TYPE=Debug -DADDON_SRC_PREFIX=../.. -DCMAKE_INSTALL_PREFIX=../../xbmc/addons -DPACKAGE_ZIP=1 ../../xbmc/cmake/addons
</pre>
7) Run the build: `cmake --build . --config Debug --target inputstream.adaptive`
