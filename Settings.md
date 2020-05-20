### Min. Bandwidth

--Todo

### Max. Bandwidth

--Todo

### Max. Resolution general decoder

--Todo

### Max. Resolution secure decoder

--Todo

### Stream selection

Allows you to set how and how many streams (video/audio) are sent to Kodi.

- Auto<br>
ISA will automatically select the best video/audio streams with best bandwidth/resolution to send to Kodi.

- Manual video<br>
ISA will automatically select ONLY the best audio streams with best bandwidth/resolution to send to Kodi.
The video stream must be selected manually, every time, in the Kodi video settings of the played video.
Then, all available resolutions and bandwidths will be displayed in the video stream list.

- Manual<br>
ISA will not automatically select any streams. The video stream must be selected manually, every time, in the Kodi video settings of the played video.
All audio/video streams of each bandwidth/resolution will be sent to Kodi.<br>
**!!! WARNING - Using this mode may cause side effects !!!**<br>
**- Due to Kodi limitations, using this option may result in a lack of streams and therefore lack of languages available in the videos.**<br>
**- It may cause difficulties to distinguish the audio tracks in the window of audio selection.**<br>
**- It may cause problems with Kodi audio pre-selection.**

### Media

--Todo

### Override HDCP status

When enabled override the HDCP version to be used for the video streams.
Refer to the _video add-on_ to use to know if/when enable it.

(devopment side note: when HDCP version is provided to each stream representations in the manifests this should be disabled)

### Ignore Display Resolution

By default ISA auto-select the video stream with the same resolution of the Kodi display resolution.
When enabled ignore this behaviour and will be selected the maximum stream resolution.
Can be useful when you need to play a video with higher resolution than Kodi display resolution.

### Decrypter path

The path where the DRM libraries are contained (e.g. Widevine)
