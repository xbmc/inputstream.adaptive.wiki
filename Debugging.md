## Debugging Inputstream Adaptive on Linux

### Prerequisites

- Install [Visual Studio Code](https://code.visualstudio.com/download)
- Install the [C++ extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools):
  - launch VS Code Quick Open (Ctrl+P)
  - paste `ext install ms-vscode.cpptools`
  - press Enter
- Ensure GCC is installed

### Compiling InputStream Adaptive for Kodi 18 Leia

```
git clone -b Leia https://github.com/xbmc/xbmc.git
cd && git clone -b Leia https://github.com/peak3d/inputstream.adaptive
cd ~/inputstream.adaptive && mkdir build && cd build

cmake -DADDONS_TO_BUILD=inputstream.adaptive -DADDON_SRC_PREFIX=../.. -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=../../.kodi/addons -DPACKAGE_ZIP=1 ../../xbmc/cmake/addons
make -j$(getconf _NPROCESSORS_ONLN)
```

