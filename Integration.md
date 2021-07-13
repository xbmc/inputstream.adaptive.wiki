To play multi bitrate streams from a python add-on you need to set a few ListItem properties in order to tell Kodi
- that **inputstream.adaptive** should be selected for demuxing the stream
- how to handle the decryption (if the stream is DRM protected)

# Examples
## Kodi 18.x
```python
listitem = xbmcgui.ListItem(path=mpdURL)

listitem.setMimeType('application/xml+dash')
listitem.setContentLookup(False)

listitem.setProperty('inputstreamaddon', 'inputstream.adaptive')
listitem.setProperty('inputstream.adaptive.manifest_type', 'mpd')
listitem.setProperty('inputstream.adaptive.license_type', 'com.widevine.alpha')
listitem.setProperty('inputstream.adaptive.license_key', licURL)

xbmcplugin.setResolvedUrl(pluginhandle, True, listitem=listitem)
```

# Properties

## inputstreamaddon / inputstream (mandatory)
This property must be set to tell kodi to use **inputstream.adaptive** add-on to handle the stream

For Kodi 18.x:
```python
listitem.setProperty('inputstreamaddon', 'inputstream.adaptive')
```

For Kodi >= 19.x:
```python
listitem.setProperty('inputstream', 'inputstream.adaptive')
```



## inputstream.adaptive.manifest_type (mandatory)
Specify the manifest type of the media stream.

Possible values are:
- **mpd** (MPEG-DASH)
- **ism** (SmoothStreamingMedia)
- **hls** (HTTP Live Streaming)

```python
listitem.setProperty('inputstream.adaptive.manifest_type', 'mpd')
```

> **NOTE:** for HLS only multi-bitrate master playlists are supported. Single fragmented playlists will not work.  
For HLS only unencrypted and AES-128 encrypted media is supported, SAMPLE-AES not.

## inputstream.adaptive.license_type
[mandatory for DRM encrypted media]  

Specify which DRM system should be used, possible values are **com.widevine.alpha** and **com.microsoft.playready**

```python
listitem.setProperty('inputstream.adaptive.license_type', 'com.widevine.alpha')
```

> **NOTE:** the wvdecrypter DRM interface part of this addon supports **com.microsoft.playready** only on Android devices.  
**com.widevine.alpha** requires libwidevine decryption library on all operating systems except Android

## inputstream.adaptive.license_key
[mandatory for DRM encrypted media]  


Specify the license_key for DRM decryption. This varies between the different DRM schemes:
- com.widevine.alpha  
**license_key** must be a string template with 4 | separated fields: [license-server url]|[Header]|[Post-Data]|[Response] in which [license-server url] allows B{SSM} placeholder and [Post-Data] allows [b/B/R]{SSM} and [b/B/R]{SID} placeholders to transport the widevine challenge and if required the DRM SessionId in **b**ase64NonURLencoded, **B**ase64URLencoded or **R**aw format.  
[Response] can be a.) empty or **R** to specify that the response payload of the license request is binary format, b.) **B** if the response payload is base64 encoded or c.) **J[licensetoken]** if the license key data is located in a JSON struct returned in the response payload.  
inputstream.adaptive searches for the key **[licensetoken]** and handles the value as base64 encoded data.

- com.microsoft.playready  
**license_key** is unsupported, because license-URL is part of the PlayReady WRM header.

- HLS / AES-128 with key URL in playlist

```python
listitem.setProperty('inputstream.adaptive.license_key', licURL)
```


## inputstream.adaptive.stream_headers
Can be used to specify the headers which will be used for manifest and stream download.

```python
listitem.setProperty('inputstream.adaptive.stream_headers', 'User-Agent=the_user_agent&Cookie=the_cookies')
```


## inputstream.adaptive.server_certificate
Can be used to supply the server certificate. Should be encoded as Base64.

```python
listitem.setProperty('inputstream.adaptive.server_certificate', 'certificate_data')
```


## inputstream.adaptive.license_flags
Can be used to force some behaviours.

Possible values are:
- `'persistent_storage'`: To force the server certificate
- `'force_secure_decoder'`: To force secure decoder

```python
listitem.setProperty('inputstream.adaptive.license_flags', 'persistent_storage')
```


## inputstream.adaptive.media_renewal_url
**//Description to do//**
**//Removed in 2.6.16//**

Example plugin endpoint url: `plugin://[your plugin id]?action=renew`

```python
listitem.setProperty('inputstream.adaptive.media_renewal_url', 'your_plugin_endpoint_url')
```


## inputstream.adaptive.media_renewal_time
**//Description to do//**
**//Removed in 2.6.16//**

```python
listitem.setProperty('inputstream.adaptive.media_renewal_time', 'seconds')
```


## inputstream.adaptive.max_bandwidth
Can be used to force a max bandwidth.

This property override the user setting Max bandwidth.

But in the cases where the user setting Max bandwidth is set,
ISA will use the smallest value among: user setting Max bandwidth and `inputstream.adaptive.max_bandwidth` property.

```python
listitem.setProperty('inputstream.adaptive.max_bandwidth', '100000000000')
```


## inputstream.adaptive.play_timeshift_buffer
**//Description to do//**

Possible values are: `'true'` or `'false'`

```python
listitem.setProperty('inputstream.adaptive.play_timeshift_buffer', 'true')
```


## inputstream.adaptive.manifest_update_parameter
**//Description to do//**

Possible values are:
- `'full'`: //Description to do//
- As encoded url parameters

```python
listitem.setProperty('inputstream.adaptive.manifest_update_parameter', 'full')
```

## inputstream.adaptive.pre_init_data
Some VOD services may need to make _licensed manifest requests_.
Compared to the usual Manifest requests, this one requires some DRM data to be attached,
as the DRM Challenge and the DRM Session ID.

To obtain this data, a PSSH and KID data must be provided with this property, where both values must be encoded as Base 64.

```python
listitem.setProperty('inputstream.adaptive.pre_init_data', 'PSSH encoded base 64|KID encoded base 64')
```

This allow ISA to "pre-initialize" the DRM and when will make the manifest request, will provide this data in the HTTP headers:
- `challengeB64` - The Challenge (Key Request) value encoded as base 64, and URL encoded.
- `sessionId` - The Session ID value in clear.

You can intercept the request (and then these headers) by implementing a proxy server for ISA callbacks, as in the example [How to provide custom manifest and license](https://github.com/xbmc/inputstream.adaptive/wiki/How-to-provide-custom-manifest-and-license)
