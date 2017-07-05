## These are my personal notes on publishing a new release
* Write a good changelog.
* Sign the release
```
version=0.3
wget https://github.com/z3ntu/RazerGenie/archive/v$version.tar.gz
gpg --armor --detach-sign v$version.tar.gz
gpg --verify v$version.tar.gz.asc
```
* Upload `v$version.tar.gz.asc` to GitHub releases.
* Update AUR.
* Go to [packaging](https://github.com/z3ntu/packaging) repo
* Update the spec file (`Version: $version`)
* Update debian packaging:
```
dch -v $version-1
# Change UNRELEASED to stable
mkdir -p tmp/tmp
cd tmp/tmp
curl -L https://github.com/z3ntu/RazerGenie/archive/v$version.tar.gz -o ../razergenie_$version.orig.tar.gz
cp -r ../../debian .
debuild -us -uc -S -d
cd ../..
cp tmp/razergenie_$version-1.dsc razergenie.dsc
# use tmp/razergenie_$version-1.debian.tar.xz for OBS
```