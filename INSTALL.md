### For Debian Based Systems
#### Installing GCC Compiler
```sh
sudo apt install g++
```
#### Installing CMake
```sh
sudo apt install cmake
```
#### OpenGl drivers
```sh
sudo apt install libgl1 libglu1-mesa
```
#### Installing Extra CMake Modules (ECM)
```sh
sudo apt install extra-cmake-modules
```
#### Installing Qt
```sh
sudo apt install qt6-tools-dev qt6-tools-dev-tools
```
#### Installing internationalization tools
```sh
sudo apt install libkf6i18n6 libkf6i18n-dev
```
### For Fedora Based Systems
#### Installing GCC Compiler
```sh
sudo dnf install gcc-c++
```
#### Installing CMake
```sh
sudo dnf install cmake
```
#### Installing OpenGl drivers
```sh
sudo dnf install mesa-libGL mesa-libGLU
```
#### Installing Extra CMake Modules (ECM)
```sh
sudo dnf install extra-cmake-modules
```
#### Installing Qt
```sh
sudo dnf install qt6-qtbase qt6-qtbase-devel
```
#### Installing internationalization tools
```sh
sudo dnf install kf6-ki18n kf6-ki18n-devel
```
## Build using KDE Craft
KDE Craft is a cross-platform build system. If you have [KDE Craft](https://community.kde.org/Craft) installed on your system, you can automatically build and install Mankala Engine by running:

```powershell
craft mankalaengine
```
