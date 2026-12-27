# Scoop bucket for mud

[`mud`](https://github.com/flicksell/mudskipper) is a build and package tool for C and C++. On Windows, with [Scoop](https://scoop.sh):

```powershell
scoop bucket add mud https://github.com/flicksell/scoop-mud
scoop install mud
```

`scoop update mud` takes a newer version, and `scoop uninstall mud` removes it.

The manifest installs the program from the [releases](https://github.com/flicksell/mudskipper/releases) of `mud` and builds nothing. It follows them by itself: [`update.yml`](.github/workflows/update.yml) looks for a new release every six hours with Scoop's `checkver` and writes its version and SHA-256 into [`mud.json`](bucket/mud.json). [`install.yml`](.github/workflows/install.yml) then installs it as above on Windows, and builds and runs a new project with it.

Report a problem with `mud` or this manifest in the [issues of `mud`](https://github.com/flicksell/mudskipper/issues).
