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
__****__ _from Kodi 22 support webOS v5 or above (for L1 is required webOS v8 or above)_

**Common issues / limitations:**
- HLS manifests with audio stream only (e.g. radio stations), is supported starting from Kodi 21.
- HLS "clear key" encryption supported: AES-128 only.
- Kodi (InputStream interface) limits the number of streams (tracks) to a maximum of 256 (up to 1024 from Kodi v22 or above) as the total sum of video/audio/subtitles streams. Exceeding this number each streams will be excluded from playback (without the user's knowledge). Usually this could be a problem for streaming services that provide many languages, many codecs and resolutions, etc. If you need to go beyond this limit, the only workaround is to implement a proxy to customize the manifests to remove streams that are considered "unnecessary" for the user, or you can try opening an Issue on xbmc repository mentioning the InputStream interface limitation and your use cases.
- Audio streams that require Widevine CDM (non-android) with Secure path decoder cannot be played, because there is no Secure path decoder implementation for audio media. From Kodi v22 you can see in the log the streams that are disabled due to this feature lack. This is an implementation that should be implemented on both, Kodi core and ISA.
- Linux distributions that use DRM PRIME renderer can produce a black screen. This happens on videos that use DRM with secure decoder. This problem can be identified on kodi log by errors as `error <general>: CBaseRenderer::GetShaderFormat - unsupported format 178` or `Error: EGL_BAD_ALLOC`, since Kodi have a partial support to DRM PRIME, there are no solutions. See also https://github.com/xbmc/xbmc/issues/27066.

### 

### Kodi forum support
In the InputStream section of the Kodi forum, you can ask for help and find solutions to problems that have already been solved:

https://forum.kodi.tv/forumdisplay.php?fid=312
