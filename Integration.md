To play multi bitrate streams from a python addon you'll provide a few listItem properties in order to tell kodi:
- that inputstream.adaptive should be selected for demuxing the stream
- if the stream is DRM protected, how to handle the decryption

#### Example
```python
listitem = xbmcgui.ListItem(path=mpdURL)

listitem.setProperty('inputstreamaddon', 'inputstream.adaptive')
listitem.setProperty('inputstream.adaptive.license_type', 'com.widevine.alpha')
listitem.setProperty('inputstream.adaptive.manifest_type', 'mpd')
listitem.setProperty('inputstream.adaptive.license_key', licURL)

listitem.setMimeType('application/dash+xml')
listitem.setContentLookup(False)

xbmcplugin.setResolvedUrl(pluginhandle, True, listitem=listitem)
```

#### Description
___
`listitem.setProperty('inputstreamaddon', 'inputstream.adaptive')` [mandatory]  
This property must be set to tell kodi to use inputstream.adaptive addon to handle the stream
___
`listitem.setProperty('inputstream.adaptive.license_type', 'com.widevine.alpha')` [mandatory for DRM encrypted media]  
Specify which DRM system should be used, possible values are **com.widevine.alpha** and **com.microsoft.playready**

_Note:_ the wvdecrypter DRM interface part of this addon supports **com.microsoft.playready** only on Android devices.  
**com.widevine.alpha** requires libwidevine decryption library on all operating systems except Android
___
`listitem.setProperty('inputstream.adaptive.manifest_type', 'mpd')` [mandatory]  
Specify the manifest type of the media stream. Possible values are **mpd** (MPEG-DASH), **ism** (SmoothStreamingMedia) and **hls** (HTTP Live Streaming).

_Note:_ for HLS only multi-bitrate master playlists are supported. Single fragmented playlists will not work.  
For HLS only unencrypted and AES-128 encrypted media is supported, SAMPLE-AES not.
___
`listitem.setProperty('inputstream.adaptive.license_key', licURL)` [mandatory for DRM encrypted media]  
Specify the license_key for DRM decryption. This varies between the different DRM schemes:
- com.widevine.alpha  
**license_key** must be a string template with 4 | separated fields: [license-server url]|[Header]|[Post-Data]|[Response] in which [license-server url] allows B{SSM} placeholder and [Post-Data] allows [b/B/R]{SSM} and [b/B/R]{SID} placeholders to transport the widevine challenge and if required the DRM SessionId in **b**ase64NonURLencoded, **B**ase64URLencoded or **R**aw format.  
[Response] can be a.) empty or **R** to specify that the response payload of the license request is binary format, b.) **B** if the response payload is base64 encoded or c.) **J[licensetoken]** if the license key data is located in a JSON struct returned in the response payload.  
inputstream.adaptive searches for the key **[licensetoken]** and handles the value as base64 encoded data.

- com.microsoft.playready  
**license_key** is unsupported, because license-URL is part of the PlayReady WRM header.

- HLS / AES-128 with key URL in playlist
