To workaround to some limitations, are supported some custom tags that are not part of the DASH specifications, that can be used to change/override some manifest behaviours, or in general the playback. To modify a DASH manifest you will have to use a proxy server in your add-on, see wiki page of "custom manifest and license".

## Tags to override media flags properties of the streams
These tags allow to set "flags" properties to the audio / subtitles streams. This will change the behaviour in how Kodi will select the tracks when playback starts based on user Kodi settings.

### Audio tags
Each property accept `true` or `false` value, and must be set in `AdaptationSet` tag:

- `default`: Set the track as default (for cases above)
- `original`: Set the track as original language
- `impaired`: Set the track for impaired

Example:

`<AdaptationSet lang="fr" contentType="audio" mimeType="audio/mp4" impaired="false" original="true" default="false">`

### Subtitles tags
Each property accept `true` or `false` value, and must be set in `AdaptationSet` tag:

- `default`: Set the track as default (for cases above)
- `forced`: Set the track as forced subtitle
- `impaired`: Set the track for impaired

Example:

`<AdaptationSet lang="fr" codecs="wvtt" contentType="text" mimeType="text/vtt" impaired="false" forced="true" default="false">`