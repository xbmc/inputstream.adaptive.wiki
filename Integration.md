To play multi bitrate streams from an add-on you need to set a few ListItem properties in order to tell Kodi
- that **inputstream.adaptive** should be selected for demuxing the stream
- how to handle the decryption (if the stream is encrypted with or without DRM)

_TO LEARN HOW TO CONFIGURE AND PLAY ENCRYPTED VIDEOS, GO TO [[Integration DRM]] PAGE._

# Examples for Kodi v19 and above
Here we provide examples for python add-ons but can also be adapted for binary add-ons.

Play unencrypted video stream
```python
listitem = xbmcgui.ListItem(path='https://www.videoservice.com/manifest.mpd', offscreen=True)

# These two lines are needed to prevent the HTTP HEAD request from Kodi core, used to determine the mimetype
listitem.setMimeType('application/dash+xml')
listitem.setContentLookup(False)

listitem.setProperty('inputstream', 'inputstream.adaptive')
listitem.setProperty('inputstream.adaptive.manifest_type', 'mpd') # Deprecated on Kodi 21, removed on Kodi 22

xbmcplugin.setResolvedUrl(pluginhandle, True, listitem=listitem)
```
Play unencrypted video stream - STRM playlist file example
```
#KODIPROP:inputstream=inputstream.adaptive
#KODIPROP:inputstream.adaptive.manifest_type=mpd
#KODIPROP:mimetype=application/dash+xml
https://www.videoservice.com/manifest.mpd
```

> [!WARNING]
> Never use pipe "|" char to inject HTTP headers along an URL address such as the manifest,<br>
> e.g. `https://www.videoservice.com/manifest.mpd|header=value`<br>
> although it may work in some cases, it is NOT supported and will lead to unexpected errors. To add HTTP headers, use the appropriate properties such as `common_headers`, `manifest_headers`, `stream_headers`, and for license requests refer to DRM properties. From Kodi v22 you can use `common_headers` To apply the same headers to all use cases without distinction in a simple way.

# Properties
**Deprecation meaning:** When a property is marked as "_deprecated_" it means that a FEATURE could be REMOVED starting from the next Kodi version specified, and therefore changes are required in your add-on as soon as possible. To avoid playback problems, we recommend you to making the necessary changes to your add-on for the version of Kodi in which the property is marked as deprecated.

* [inputstreamaddon / inputstream](#inputstreamaddon--inputstream) [mandatory]
* [inputstream.adaptive.manifest_type](#inputstreamadaptivemanifest_type) [mandatory until Kodi 20, _deprecated on Kodi 21, removed on Kodi 22_]
* [inputstream.adaptive.common_headers](#inputstreamadaptivecommon_headers-) ![](https://img.shields.io/badge/Kodi-22%20or%20above-green)
* [inputstream.adaptive.manifest_params](#inputstreamadaptivemanifest_params-) ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
* [inputstream.adaptive.manifest_headers](#inputstreamadaptivemanifest_headers-) ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
* [inputstream.adaptive.manifest_upd_params](#inputstreamadaptivemanifest_upd_params-) ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)
* [inputstream.adaptive.stream_params](#inputstreamadaptivestream_params-) ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
* [inputstream.adaptive.stream_headers](#inputstreamadaptivestream_headers) _[see Kodi 20 deprecation, changes on Kodi 21]_
* [inputstream.adaptive.manifest_config](#inputstreamadaptivemanifest_config-) ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)
* [inputstream.adaptive.play_timeshift_buffer](#inputstreamadaptiveplay_timeshift_buffer)
* [inputstream.adaptive.live_delay](#inputstreamadaptivelive_delay-) ![](https://img.shields.io/badge/Kodi-20%20or%20above-green) _[deprecated on Kodi 22]_
* [inputstream.adaptive.stream_selection_type](#inputstreamadaptivestream_selection_type-) ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
* [inputstream.adaptive.config](#inputstreamadaptiveconfig-) ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)
* _OLDER PROPERTIES:_
* [inputstream.adaptive.original_audio_language](#inputstreamadaptiveoriginal_audio_language) _[deprecated on Kodi 22]_
* [inputstream.adaptive.manifest_update_parameter](#inputstreamadaptivemanifest_update_parameter) _[deprecated on Kodi 21, removed on Kodi 22]_
* [inputstream.adaptive.max_bandwidth](#inputstreamadaptivemax_bandwidth) _[deprecated on Kodi 20, removed on Kodi 21]_
* ~inputstream.adaptive.internal_cookies~ [_moved to "inputstream.adaptive.config" property_] ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)

## inputstreamaddon / inputstream
_[mandatory]_

This property must be set to tell kodi to use **inputstream.adaptive** add-on to handle the stream

For Kodi 19.x and above:
```python
listitem.setProperty('inputstream', 'inputstream.adaptive')
```

For Kodi 18.x:
```python
listitem.setProperty('inputstreamaddon', 'inputstream.adaptive')
```

## inputstream.adaptive.manifest_type
_[mandatory, until to Kodi v20]_

Specify the manifest type of the media stream.

Possible values are:
- `mpd` for MPEG-DASH
- `hls` for HLS - HTTP Live Streaming
- `ism` for Microsoft Smooth Streaming Media

```python
listitem.setProperty('inputstream.adaptive.manifest_type', 'mpd')
```

WARNING: THIS PROPERTY HAS BEEN DEPRECATED ON **Kodi v21**, because the manifest type is now auto-detected. If you have experienced problems by removing this property by using proxy to manipulate manifests, more likely you miss to add the appropriate header in proxy manifest HTTP response, read "[How to provide custom manifest and license](https://github.com/xbmc/inputstream.adaptive/wiki/How-to-provide-custom-manifest-and-license)" page for more details. 

WARNING: THIS PROPERTY HAS BEEN REMOVED ON **Kodi v22**


## inputstream.adaptive.common_headers ![](https://img.shields.io/badge/Kodi-22%20or%20above-green)
Specifies the HTTP headers to be used for any type of HTTP request.
Although it is possible to use plaintext strings, to maintain string integrity _all values should be URL encoded_.

```python
listitem.setProperty('inputstream.adaptive.common_headers', 'headername=encoded_value&User-Agent=the_user_agent&cookie=the_cookies')
```

> [!note]
> COOKIES: you can use "cookie" header to force set custom cookies, in this case the value must be always URL encoded.

## inputstream.adaptive.manifest_params ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
Specifies the HTTP parameters to be used to download the manifests.

For protocols like HLS, the parameters will be applied to all manifest urls childrens.

```python
listitem.setProperty('inputstream.adaptive.stream_params', 'paramname=value&paramname2=value2')
```


## inputstream.adaptive.manifest_headers ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
Specifies the HTTP headers to be used for HTTP requests to download manifests.

```python
listitem.setProperty('inputstream.adaptive.manifest_headers', 'headername=encoded_value&User-Agent=the_user_agent&cookie=the_cookies')
```

> [!note]
> COOKIES: you can use "cookie" header to force set custom cookies, in this case the value must be always URL encoded.

## inputstream.adaptive.manifest_update_parameter
_WARNING: PROPERTY DEPRECATED ON **Kodi v21** AND REMOVED ON **Kodi v22**, please use `manifest_upd_params` instead._

This property force enable manifest updates for LIVE contents after each segment played, but usually it should be enabled automatically.
In some cases could be used to solve HTTP error 404 when download the segments due to missing updates.

WARNING: Do not enable it with VOD type manifest.

### To enable the manifest update
Set `full` as value.
_WARNING: THE "full" BEHAVIOUR PARAM HAS BEEN REMOVED ON **Kodi v21** because now enabled by default, so when the `MPD.Type` is dynamic (live content)._

### To enable the manifest update and customize URL parameters
For MPEG-DASH manifest, you can enable and also customize the URL parameters for the manifest HTTP request.

Just set as value the URL paramenters to be add, URL encoded. In order to work you must add also the placeholder `$START_NUMBER$` to set the next segment start number in the URL parameter.

Example: `?foo=bar&baz=qux&start_seq=$START_NUMBER$`

```python
listitem.setProperty('inputstream.adaptive.manifest_update_parameter', '?foo=bar&baz=qux')
```

NOTE: On Kodi v21 `$START_NUMBER$` placeholder support has been removed.

## inputstream.adaptive.manifest_upd_params ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)
This property allows parameters to be added to the URL used to request manifest updates in LIVE content. Currently supported for DASH manifest only.

```python
listitem.setProperty('inputstream.adaptive.manifest_upd_params', '?foo=bar&baz=qux')
```

## inputstream.adaptive.stream_params ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
Specifies the HTTP parameters to be used to download streams (audio/video/subtitles).

```python
listitem.setProperty('inputstream.adaptive.stream_params', 'paramname=value&paramname2=value2')
```


## inputstream.adaptive.stream_headers
This property has changed over time, read carefully about its use between different versions of Kodi.
Although it is possible to use plaintext strings, to maintain string integrity _all values should be URL encoded_.

**On Kodi v19 or below:**<br/>
Specifies the HTTP headers to be used to manifests and streams (audio/video/subtitles) HTTP requests.

**On Kodi v20:**<br/>
Specifies the HTTP headers to be used to manifests and streams (audio/video/subtitles) HTTP requests.<br/>
_NOTE: Use this property to set headers to the manifests is a deprecated behaviour_, use `inputstream.adaptive.manifest_headers` instead.

**From Kodi v21 or above:**<br/>
Specifies the HTTP headers to be used to streams (audio/video/subtitles) HTTP requests _only_.

```python
listitem.setProperty('inputstream.adaptive.stream_headers', 'headername=encoded_value&User-Agent=the_user_agent&cookie=the_cookies')
```

> [!note]
> COOKIES: you can use "cookie" header to force set custom cookies, in this case the value must be always URL encoded.

## inputstream.adaptive.manifest_config ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)
Allows you to configure or change manifest behaviors. The value must be a JSON dictionary.

These are the supported config parameters:
- `timeshift_bufferlimit` <sup>from v.21.4.5</sup><br/>
The maximum timeshift buffer depth in seconds, the default value is 4 hours (14400 secs). This is limited to avoid excessive memory consumption with very large TSB values.
<br/>_Value: an integer number_

- `live_delay` <sup>from v.22</sup><br/>
Intended for LIVE contents, set a delay from the live edge, this may be used to mitigate problems caused by a player that requests segments that do not exist yet (getting http 404 errors or causing audio buzzing). A reasonable value may be 2 to 4 times the segment duration, but not smaller than 16 seconds.<br/>
<br/>Be aware that some manifest types already include the configuration of this property (e.g. DASH with `suggestedPresentationDelay`), so set this property will override the manifest value (if any).<br/>
<br/>_Value: an integer number greater or equal than `16` (default), lower values are so ignored._

- `ignore_media_defaultkid` <sup>from v.22.3.13</sup><br/>
This setting when set to true, will cause the DRM engine to ignore the DRM info provided from the initialization media segments of streams, and so only the DRM info provided by the manifest will be taken in account to initialize the DRM sessions.<br/>
<br/>_Value: true, false (default)_

**HLS manifest parameters:**

- `hls_ignore_endlist` <sup>from v.21.4.6</sup><br/>
Ignore EXT-X-ENDLIST tags. Faulty live streaming services may use this tag inappropriately, thus stopping playback although it is not finished.
<br/>_Value: true, false_

- `hls_fix_mediasequence` <sup>from v.21.4.6</sup><br/>
Faulty live streaming services may provide malformed EXT-X-MEDIA-SEQUENCE values on manifest updates. Enabling this parameter will attempt to correct the value by finding the corresponding segment in the updated playlist referring to the PTS value of the segment provided by the EXT-X-PROGRAM-DATE-TIME tag. In order to work the manifest must provide the EXT-X-PROGRAM-DATE-TIME tag. This can help improve playback, but some side effects can still occur such as segments played multiple times, playback freezes, periods switched before the end of their playback, due to the impossibility of determining the right sequence.
<br/>_Value: true, false_

- `hls_fix_discsequence` <sup>from v.21.4.6</sup><br/>
Faulty live streaming services may provide malformed EXT-X-DISCONTINUITY-SEQUENCE values on manifest updates. Enabling this parameter will attempt to correct the value by checking whether a segment PTS falls within an existing period, if found will use that sequence number to correct the EXT-X-DISCONTINUITY-SEQUENCE value. In order to work the manifest must provide the EXT-X-PROGRAM-DATE-TIME tag. This can help improve playback, but some side effects can still occur such as segments played multiple times, playback freezes, periods switched before the end of their playback, due to the impossibility of determining the right sequence.
<br/>_Value: true, false_

- `hls_add_orphans_renditions` <sup>from v.22.3.22</sup><br/>
In the case of EXT-X-MEDIA with an orphaned GROUP-ID that means not linked to any EXT-X-STREAM-INF variant, they are ignored by default. To include them in video playback, set to true this configuration.
<br/>_Value: true, false_

**DASH manifest parameters:**

- `dash_utctiming` <sup>from v.22.2.2</sup><br/>
Allows you to add an UTC timing when a manifest does not provide it, to synchronize the clock used for segments in live streams, important when using SegmentTemplate without a defined timeline. The value to set consists of a pair of strings, whose key refers to the UTCTiming scheme name, and the value is based on the UTCTiming scheme used. For a list of UTCTiming schemes see DASH documentation.
<br/>_Value: Dictionary. Example: `{"urn:mpeg:dash:utc:http-xsdate:2014": "https://time.example.com/"}`_

Following example use string, but with python its recommended to use `json.dumps`.
```python
listitem.setProperty('inputstream.adaptive.manifest_config', '{"timeshift_bufferlimit":14400,"hls_ignore_endlist":true}')
```


## inputstream.adaptive.play_timeshift_buffer
Allow to start playing a LIVE stream from the beginning of the buffer instead of its end, useful for example for sports channels.

Possible values are: `true` / `false` (default)

```python
listitem.setProperty('inputstream.adaptive.play_timeshift_buffer', 'true')
```

## inputstream.adaptive.live_delay ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
_WARNING: PROPERTY DEPRECATED ON **Kodi v22**, please use `inputstream.adaptive.manifest_config` instead._

Intended for LIVE contents, set a delay from the live edge, this may be used to mitigate problems caused by a player that requests segments that do not exist yet (getting http 404 errors or causing audio buzzing). A reasonable value may be 2 to 4 times the segment duration, but not smaller than 16 seconds.

Be aware that some manifest types already include the configuration of this property (e.g. DASH with `suggestedPresentationDelay`), so set this property will override the manifest value (if any).

Possible values are: a number greater or equal than `16` (default), lower values are so ignored.

```python
listitem.setProperty('inputstream.adaptive.live_delay', '16')
```

## inputstream.adaptive.max_bandwidth
Allows to set the maximum stream bandwidth. The value is defined in bit/s.

This property can override the user setting _Maximum bandwidth_, but only if the value is less than the user setting.

```python
listitem.setProperty('inputstream.adaptive.max_bandwidth', '100000000000')
```

_WARNING: THIS PROPERTY HAS BEEN DEPRECATED ON **Kodi v20** and is replaced by another one, see page [[Stream selection types properties]] for more details._<br/>
_WARNING: THIS PROPERTY HAS BEEN REMOVED FROM **Kodi v21**._

## inputstream.adaptive.original_audio_language
_WARNING: PROPERTY DEPRECATED ON **Kodi v22**, please use `inputstream.adaptive.config` instead._

Allow to set the Kodi flag "original audio language", to the audio streams that match the specified language code.

Should be set the language code with ISO 639-1 standard (Kodi support this standard only).

NOTE: If the manifest set the original language to the streams, this not override the manifest properties.

```python
listitem.setProperty('inputstream.adaptive.original_audio_language', 'it')
```


## inputstream.adaptive.stream_selection_type ![](https://img.shields.io/badge/Kodi-20%20or%20above-green)
Allow an add-on to overridden the InputStream Adaptive "stream selection type" setting.
Can be used to have customised behaviour on the selection of the audio/video quality of the streams.

**Caution:** This will make the "stream selection type" setting in the InputStream Adaptive setting window ineffective, so consider allowing the user choice to change this setting in your add-on.

- See page [[Setting: Stream selection type]] to know the meaning of each available type.
- See page [[Stream selection types properties]] to know in detail the configurable properties of each type.

## inputstream.adaptive.config ![](https://img.shields.io/badge/Kodi-21%20or%20above-green)
Allows you to set miscellaneous add-on configurations. The value must be a JSON dictionary.

These are the supported config parameters:
- `internal_cookies` <sup>from v.21.4.11</sup><br/>
Some video services require you to accept cookies and send cookies along with requests such as manifest update, segments, etc..
Most common use case is when cookies are used as authentication to get files, so at the first HTTP request of the manifest, the server send a "Set-Cookies" header from HTTP response, which the client will have to use for each subsequent request.<br/>
<br/>Set to True to allow ISAdaptive add-on to handle cookies internally in a persistent way between HTTP sessions. If disabled (default) cookies will be handled by Kodi in a NON-persistent way, so they will be deleted after a certain period of time of video playback.<br/><br/>
_Value: `true` / `false` (default)_

- `ssl_verify_peer` <sup>from v.21.4.11</sup><br/>
Determines whether curl verifies the authenticity of the peer's CA certificates. If set to "false" CA certificates are not loaded and verification will be skipped. This can be useful with services having faulty or expired SSL CA certificate.<br/><br/>
_Value: `true` (default) / `false`_

- `disable_accept_encoding` <sup>from v.22.3.17</sup><br/>
Determines whether curl disables the support to HTTP encodings and the Accept-Encoding header. If set to "true" the encodings are disabled and the header will not be sent. This can be useful with services that use unsupported encoding.<br/><br/>
_Value: `true` / `false` (default)_

- `resolution_limit` <sup>from v.22.2.0</sup><br/>
Limits the video resolutions available in the manifest, the value set is inclusive. This can be useful when some FULLHD or 4K resolutions are not playable due to HDCP limit. Refer to [[HDCP resolution limit]] page for more details.<br/><br/>
_Value: The resolution format "width x height" in pixels, example: `"1280x720"`_

- `check_hdcp` <sup>from v.22.2.0</sup><br/>
Determines whether HDCP resolution check should be enabled. Supported value is `"license"` this will enable HDCP check on license response. Refer to [[HDCP resolution limit]] page for more details.<br/><br/>
_Value: as string `"default"` (default) / `"license"`_

- `media_audio_langcode_default` <sup>from v.22.3.14</sup><br/>
Allows you to override the "default" media flag provided by the manifest, so the "default" flag will be set for the audio track using the specified language code. The language code that should used is IETF RFC 5646 (BCP-47), example `fr`.<br/><br/>
_Value: as string_

- `media_audio_langcode_original` <sup>from v.22.3.14</sup><br/>
Allows you to override the "original" media flag provided by the manifest, so the "original" flag will be set for the audio track using the specified language code. The language code that should used is IETF RFC 5646 (BCP-47), example `fr`.<br/><br/>
_Value: as string_

- `media_audio_stereo_pref` <sup>from v.22.3.14</sup><br/>
Will be applied as condition to `media_audio_langcode_default` and `media_audio_langcode_original` parameter. Allows you to prefer stereo track as default instead of multi-channels. (Note some manifest that dont provide correct metadata e.g. HLS this may not works).<br/><br/>
_Value: `true` (default) / `false`_

- `media_audio_type_pref` <sup>from v.22.3.14</sup><br/>
Will be applied as condition to `media_audio_langcode_default` and `media_audio_langcode_original` parameter. Allows you to prefer set as "default" the "original" or "impaired" tracks.<br/><br/>
_Value: as string `"original"` / `"impaired"` / `"default"` (default)_

- `media_subtitle_langcode_default` <sup>from v.22.3.14</sup><br/>
Allows you to override the "default" media flag provided by the manifest, so the "default" flag will be set for the subtitle track using the specified language code. The language code that should used is IETF RFC 5646 (BCP-47), example `fr`.<br/><br/>
_Value: as string_


Following example use string, but with python its recommended to use `json.dumps`.
```python
listitem.setProperty('inputstream.adaptive.config', '{"internal_cookies": true, "resolution_limit": "1280x720"}')
```
