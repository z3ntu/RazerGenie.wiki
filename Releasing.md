## These are my personal notes on publishing a new release
* Bump the version
```
set ver 0.5
set oldver 0.4
sed -i 's|'$oldver'|'$ver'|' meson.build CMakeLists.txt
```
* Write a good changelog.
* Put the changelog into `data/xyz.z3ntu.razergenie.appdata.xml`
* Commit these changes
```
git add CMakeLists.txt meson.build
git commit -m "Release version $ver"
```
* Tag the release
```
git tag -s v$ver -m "$ver"
```
* Create a source archive
```
git archive v$ver --prefix=RazerGenie-$ver/ | xz > RazerGenie-$ver.tar.xz
```
* Sign the release
```
gpg --armor --detach-sign RazerGenie-$ver.tar.xz
gpg --verify RazerGenie-$ver.tar.xz.asc
```
* Upload `RazerGenie-$ver.tar.xz` and `RazerGenie-$ver.tar.xz.asc` to GitHub releases.
* Update AUR.
* Go to [packaging](https://github.com/z3ntu/packaging) repo
```
cd ~/dev/packaging/
```
* Update the spec file (`Version: $ver`)
```
cd razergenie/
sed -i 's/Version: .*$/Version: '$ver'/' razergenie.spec
# use razergenie.spec for OBS
```
* Update debian packaging:
```
dch -v $ver-0
# Change UNRELEASED to stable
# Enter changelog
mkdir -p tmp/tmp
cd tmp/tmp
curl -L https://github.com/z3ntu/RazerGenie/releases/download/v$ver/RazerGenie-$ver.tar.xz -o ../razergenie_$ver.orig.tar.xz
cp -r ../../debian .
debuild -us -uc -S -d
cd ../..
cp tmp/razergenie_$ver-0.dsc razergenie.dsc
# use tmp/razergenie_$ver-0.debian.tar.xz for OBS
```
* Copy artifacts to OBS repo
```
cp razergenie.spec razergenie.dsc tmp/razergenie_$ver.orig.tar.xz tmp/razergenie_$ver-0.debian.tar.xz ~/dev/open-build-service/hardware:razer/razergenie/
```
* Finalize OBS
```
rm _service*
# Delete old Debian files from previous release
rm razergenie_$oldver*
osc add https://github.com/z3ntu/RazerGenie/releases/download/v$ver/RazerGenie-$ver.tar.xz
rm _service:*
osc addremove
```
* Update Flathub
```
# edit xyz.z3ntu.razergenie.json url & sha256
flatpak-builder --force-clean --install --user build-dir xyz.z3ntu.razergenie.json
flatpak run xyz.z3ntu.razergenie//master
```