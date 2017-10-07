# RazerGenie on Windows

A fun project to get RazerGenie running on Windows.

Install `mingw-w64-qt5-base` from the AUR.

## Configure
`mingw_cross.txt`:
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
mkdir win32-build
cd win32-build
meson .. --cross-file ../mingw_cross.txt
ninja
```
## Distribute
```
mkdir dist
cd dist
# copy build exe and librazer dll
cp ../src/razergenie.exe ../src/librazer/librazer-0.dll .
# copy all qt5 + rest dlls (could actually be a subset but copying all was faster)
cp /usr/i686-w64-mingw32/bin/*.dll .
# copy the qt platforms folder (otherwise https://stackoverflow.com/questions/20495620/qt-5-1-1-application-failed-to-start-because-platform-plugin-windows-is-missi)
cp -r /usr/i686-w64-mingw32/lib/qt/plugins/platforms/ .
cd ..
zip -r razergenie_windows.zip dist/
```
## Run!
Double-click `razergenie.exe` on Windows.