The following commands build RazerGenie into a .app file which can be launched like a normal application:

```
meson --prefix=/tmp/RazerGenie.app --bindir=Contents/MacOS builddir
ninja -C builddir install
rm -rf /tmp/RazerGenie.app/share
install_name_tool -change /tmp/RazerGenie.app/lib/libopenrazer.0.dylib @executable_path/libopenrazer.0.dylib /tmp/RazerGenie.app/Contents/MacOS/razergenie
cp builddir/subprojects/libopenrazer/libopenrazer.0.dylib /tmp/RazerGenie.app/Contents/MacOS/
macdeployqt /tmp/RazerGenie.app
```