This is useful in the cases where it is not possible to get the manifests or licenses from a direct web url.

For example, it might be useful when you need to build a MPD DASH file content or license content, autonomously, as a result of other calls to VOD services.

All this is possible by implementing in your add-on:
- A service add-on instance ([Kodi service add-ons Wiki](https://kodi.wiki/view/Service_add-ons))
- An HTTP server (running on localhost inside the add-on service instance)

This is a working scheme (just to understand the order of things):

1) User play a video, Kodi "coordinate" the video request with ISA
2) ISA ask the manifest to your HTTP server endpoint
3) Your HTTP server does the magic to create the DASH file content and return it to the ISA HTTP request
4) (If set) The ISA now ask for a license to your HTTP server endpoint
5) Your HTTP server does the magic to create the license content and return it to the ISA HTTP request
6) Now Kodi will play the video

---WIP---

