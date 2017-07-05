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
* Update AUR and OBS.