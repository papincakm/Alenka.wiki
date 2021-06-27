# Linux deployer

Use [linuxqtdeploy](https://github.com/probonopd/linuxdeployqt) to deploy a single image file. Works on upstream versions of Ubuntu based on the version of Ubuntu it is compiled in.

## How to
1. Build Alenka in the standard way.
2. cd to the build dir.
3. cp Alenka.desktop from misc/deploy to current(build) dir.
4. execute linuxdeployqt-continuous-x86_64.AppImage alenka.desktop -appimage