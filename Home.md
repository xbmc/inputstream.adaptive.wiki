# Welcome to the inputstream.adaptive wiki!

**inputstream.adaptive** is a binary Kodi add-on wich acts as a demuxer for segmented, multi-bitrate internet streams.

_**How to start?**_
1) [[Integration]] page to learn how to play a video stream
2) [[Integration DRM]] page to learn how to configure a DRM protected video stream

### Supported DRM's and manifest formats

The most common manifest formats (DASH, HLS, SmoothStreaming) are supported for both VOD and Live contents, but due to the wide variety of manifest features some manifests may not work or cause playback problems, see [[Add‐on WIP status]] page for some more details.

The following diagram shows a currently supported compatibility matrix:

| DRM / Encryption type        | Operative System supported  | Manifest format supported  |
| ---------------------------- | --------------------------- | -------------------------- |
| Google Widevine "cenc"       | All (android from 4.4) __****__ | DASH, HLS                  |
| Google Widevine "cbcs" __*__ | All (android from 7.1) __****__ | DASH, HLS                  |
| W3C Clear Key "cenc" __**__  | All                         | DASH, HLS                  |
| W3C Clear Key "cbcs" __***__  | All                         | DASH, HLS                  |
| Microsoft PlayReady "cenc"   | Android only                | DASH, HLS __***__, SmoothStreaming |
| Huawei WisePlay "cenc"       | Android only                | DASH                       |

__*__ _from v20.2.0 / Kodi 20_<br/>
__**__ _from v.21.5.0 / Kodi 21_<br/>
__***__ _from Kodi 22_<br/>
__****__ _webOS support from Kodi 22 (only L3, no secure decoder)_

Notes:
- HLS manifests with audio stream only (e.g. radio stations), is supported from Kodi 21.
- HLS "clear key" encryption supported: AES-128
- Limited number of streams: for each manifest type, streams are limited to a maximum of 256 as the total sum of video/audio/subtitles streams, exceeding this number the streams will be excluded from playback. This is a limit currently implied by Kodi VideoPlayer. Usually this could be a problem for services that provide many languages, many codecs and resolutions, etc.
- Audio streams that require Widevine CDM (non-android) with Secure path decoder cannot be played, because there is no Secure path decoder implementation for audio media. From Kodi v22 you can see in the log the streams that are disabled due to this feature lack.
- Linux distributions that use DRM PRIME can produce a black screen, this happens on videos that use DRM with secure decoder. This problem can be identified on kodi log by errors as `error <general>: CBaseRenderer::GetShaderFormat - unsupported format 178` or `Error: EGL_BAD_ALLOC`. Since Kodi have a partial support to DRM PRIME, there are no solutions. See also https://github.com/xbmc/xbmc/issues/27066.

### 

### Kodi forum support
In the InputStream section of the Kodi forum, you can ask for help and find solutions to problems that have already been solved:

https://forum.kodi.tv/forumdisplay.php?fid=312
