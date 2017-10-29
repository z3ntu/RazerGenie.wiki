Moved from the README to not confuse first users:

**Note, that you most likely don't need to install these packages manually!**

## Dependencies
* Qt5 (+ the modules: DBus, Network & Xml)
* openrazer-daemon
### If you want to use cmake:
* cmake
* extra-cmake-modules
### If you want to use meson:
* meson

#### Ubuntu
```
sudo apt install cmake extra-cmake-modules qt5-default
```

#### Arch Linux
```
sudo pacman -S --needed cmake extra-cmake-modules qt5-base
```
