## Debugging with Visual Studio

1) Build InputStream Adaptive as Debug mode (see [[How to build]])
2) In the InputStream Adaptive sources folder, open the folder
`\build\inputstream.adaptive-prefix\src\inputstream.adaptive-build`
then open with Visual Studio the project file `inputstream.adaptive.sln`
3) Run Kodi and install the builded InputStream Adaptive zip, or as alternative, before run Kodi, replace existing ISAdaptive files under Kodi app user folder `\Kodi\addons\inputstream.adaptive` with the builded files that you can find under Kodi sources `\addons\inputstream.adaptive`
4) With Kodi running, on Visual Studio, open the menu `Debug` -> `Attach to process`, in the new window select `kodi.exe` and click `Attach` button
5) Now when you will play a video you can debug the code

NOTICE: The Widevine library does not allow debugging DRM streaming videos, this will cause a crash or malfunctions.
Therefore if you need to debug a DRM stream it will not be possible, the only solution is to search for a similar non-DRM video stream and debug with it.
On [[How to test a stream]] page you can find some links that provide some non-DRM streams to be used for testing purpose.

NOTE: The tree files list in Visual Studio are referred to the platform used, therefore for example you cannot see in the tree files list the files for android build (e.g. wvdecrypter_android.cpp). If you need to show all files open ISAdaptive from Visual Studio as folder (then without load the `.sln`), the only side effect you will not have IntelliSense enabled for C++17 or higher.
