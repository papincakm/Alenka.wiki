# Linux deployer

Use [linuxqtdeploy](https://github.com/probonopd/linuxdeployqt) to deploy a single image file. Works on upstream versions of Ubuntu based on the version of Ubuntu it is compiled in.

## How to
1. Build Alenka in the standard way.
2. cd to the build directory.
3. Execute ```../misc/deploy/linuxdeployqt/setupAppdir.sh```.
4. Execute ```../misc/deploy/linuxdeployqt/gstreamerFix.sh```, gstreamer library isn't copied in the current version of linuxdeployqt so we have to do it manually. Paths used in ```gstreamerFix.sh``` are default for Ubuntu 18(20), you might need to change them for different Linux distribution.
5. Add more libraries if needed. E.x. I had a problem with Qt ```XmlListModel``` and I had to copy it manually with ```../misc/deploy/linuxdeployqt/qmlXmlFix.sh```
6. execute ```/path/to/linuxdeployqt-continuous-x86_64.AppImage appdir/usr/share/applications/alenka.desktop -appimage -qmldir=/path/to/Qt/5.9.5/gcc_64/qml/ -bundle-non-qt-libs```

## Troubleshooting
1. Use linuxdeployqt -verbose=3 to print all info
2. Deployer doesn’t know where to find Qt, try some of the following:
   * Sometimes linuxudeployqt might not know where the Qt libraries are. Try to add the missing part into PATH (ex. export PATH=/opt/Qt/5.9.5/gcc_64/qml:$PATH).
   * use linuxdeploy with (ex. -qmldir=/opt/Qt/Tools/QtCreator/lib/Qt/qml/) toggle
   * deployer uses ld, try a adding the libraries to its path (ex. export LD_LIBRARY_PATH=/opt/Qt/5.9.5/gcc_64/bin/:$LD_LIBRARY_PATH )

3. Missing libraries
   * I had a problem with ```qml/QtQuick/XmlListModel``` missing. I had to download it individually (sudo apt-get install qtdeclarative5-xmllistmodel-plugin) and copy the ```/opt/Qt/5.9.5/gcc_64/qml/XmlListModel``` to ```build/qml/QtQuick/``` and then run the linuxdeployqt with ```-bundle-non-qt-libs```