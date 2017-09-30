## These are my personal notes on publishing a new release
* Write a good changelog.
* Tag the release
```
version=0.4
git tag -s v$version -m "$version"
```
* Create a source archive
```
git archive v$version --prefix=RazerGenie-$version/ | xz > RazerGenie-$version.tar.xz
```
* Sign the release
```
gpg --armor --detach-sign RazerGenie-$version.tar.xz
gpg --verify RazerGenie-$version.tar.xz.asc
```
* Upload `RazerGenie-$version.tar.xz` and `RazerGenie-$version.tar.xz.asc` to GitHub releases.
* Update AUR.
* Go to [packaging](https://github.com/z3ntu/packaging) repo
```
cd ~/Dev/packaging/
```
* Update the spec file (`Version: $version`)
```
cd razergenie/
sed -i 's/Version: .*$/Version: '$version'/' razergenie.spec
# use razergenie.spec for OBS
```
* Update debian packaging:
```
dch -v $version-1
# Change UNRELEASED to stable
# Enter changelog
mkdir -p tmp/tmp
cd tmp/tmp
curl -L https://github.com/z3ntu/RazerGenie/releases/download/v$version/RazerGenie-$version.tar.xz -o ../razergenie_$version.orig.tar.xz
cp -r ../../debian .
debuild -us -uc -S -d
cd ../..
cp tmp/razergenie_$version-1.dsc razergenie.dsc
# use tmp/razergenie_$version-1.debian.tar.xz for OBS
```
* Copy artifacts to OBS repo
```
cp razergenie.spec razergenie.dsc tmp/razergenie_$version.orig.tar.xz tmp/razergenie_$version-1.debian.tar.xz /mnt/hdd/hardware:razer/razergenie/
```
* Finalize OBS
```
rm _service*
# Delete old Debian files from previous release
osc add https://github.com/z3ntu/RazerGenie/releases/download/v$version/RazerGenie-$version.tar.xz
rm _service:*
osc addremove
```
* Update Solus from VM