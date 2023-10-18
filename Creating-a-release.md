(more explanation later)

```
git submodule update --init --recursive
rm -rf release
unzip ~/Downloads/release.zip
esy
esy release
mv _release release/platform-darwin-arm64
cd release
jq '.name = "esy"' package.json > package.json.tmp
mv package.json.tmp package.json
npm publish
```