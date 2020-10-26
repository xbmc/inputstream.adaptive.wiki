## Min. Bandwidth

--Todo

## Max. Bandwidth

--Todo

## Max. Resolution general decoder

Allow to set a limit for the video stream resolution **for video content that does NOT require secure decoding (DRM) only**.

### Max

ISA will select the best video stream resolution matching to your video player display,
therefore if your display resolution is 720p, you will not be able to watch 1080p videos.

This setting can be affected by `Ignore Display Resolution` setting.

### 720p / 1080p / etc.

ISA will limit the max video stream resolution to the set resolution,
therefore if you set at 720p and your display resolution is at 1080p, you will not be able to watch 1080p videos.

## Max. Resolution secure decoder

Allow to set a limit for the video stream resolution **for video content that require secure decoding (DRM) only**.

### Max

ISA will select the best video stream resolution matching to your video player display,
therefore if your display resolution is 720p, you will not be able to watch 1080p videos.

This setting can be affected by `Ignore Display Resolution` setting.

### 720p / 1080p / etc.

ISA will limit the max video stream resolution to the set resolution,
therefore if you set at 720p and your display resolution is at 1080p, you will not be able to watch 1080p videos.

## Stream selection
ISA has the ability to automatically choose which streams _representations_ to send to Kodi.
We are talking about streams _representations_, contained for example inside a DASH manifest.


### Automatically select streams
ISA automatically selects the best video/audio representations to send to Kodi (with possible variations related to other settings like bandwidth settings).

### Manually select video stream
ISA will automatically select ONLY the best audio streams with best bandwidth/resolution to send to Kodi.
The video stream must be selected manually, every time, in the Kodi video settings of the played video.
Then, all available resolutions and bandwidths will be displayed in the video stream list.

### Manually select all streams
ISA will not automatically select any streams. The video stream must be selected manually, every time, in the Kodi video settings of the played video. All audio/video streams of each bandwidth/resolution will be sent to Kodi.<br>

> **NOTE:** Using this mode may cause side effects in your add-on.
> Due to Kodi stream limitations (32 in Kodi v18, 256 in Kodi v19) some (video/audio/subtitle) streams may be discarded
> It may cause difficulties to distinguish the audio tracks in the window of audio selection
> It may cause problems with Kodi audio pre-selection.

## Media

--Todo

## Override HDCP status

When enabled override the HDCP version to be used for the video streams.
Refer to the _video add-on_ to use to know if/when enable it.

(development side note: when HDCP version is provided to each stream representations in the manifests this should be disabled)

## Ignore Display Resolution

By default ISA auto-select the best video stream resolution matching to your video player display resolution.
When you enable this setting, will be always selected the maximum stream resolution.
Can be useful when you need to play a video with higher resolution than Kodi display resolution.

## Decrypter path

The path where the DRM libraries are contained (e.g. Widevine)