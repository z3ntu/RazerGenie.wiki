# RazerGenie on Windows

A fun project to get RazerGenie running on Windows.

Install `mingw-w64-qt5-base` from the AUR.

## Configure
`~/.local/share/meson/cross/i686-w64-mingw32`:
```
[binaries]
c = '/usr/bin/i686-w64-mingw32-gcc'
cpp = '/usr/bin/i686-w64-mingw32-g++'
ar = '/usr/bin/i686-w64-mingw32-ar'
strip = '/usr/bin/i686-w64-mingw32-strip'
pkgconfig = '/usr/bin/i686-w64-mingw32-pkg-config'
exe_wrapper = 'wine' # A command used to run generated executables.


[host_machine]
system = 'windows'
cpu_family = 'x86'
cpu = 'i686'
endian = 'little'
```
## Build
```
meson win32-build --cross-file i686-w64-mingw32
ninja -C win32-build
```
## Distribute
```
mkdir win32-build/dist
cd win32-build/dist
# copy build exe and libopenrazer dll
cp ../src/razergenie.exe ../src/libopenrazer/libopenrazer-0.dll .
# copy all qt5 + rest dlls (could actually be a subset but copying all was faster)
cp /usr/i686-w64-mingw32/bin/*.dll .
# copy the qt platforms folder (otherwise https://stackoverflow.com/q/20495620)
cp -r /usr/i686-w64-mingw32/lib/qt/plugins/platforms/ .
cd ..
zip -r razergenie_windows.zip dist/
```
## Run!
Double-click `razergenie.exe` on Windows.