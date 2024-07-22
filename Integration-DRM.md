To play DRM-protected content is required, in addition to the standard properties described on [[Integration]] page, the setting of some properties to configure the DRM to be used.

In some circumstances the configuration of DRM can be complex, usually when a video provider customises the HTTP request/response of the license by using data wrappers (e.g. JSON, BASE64, ...).

### Supported DRM KeySystem's
These are the currently supported DRM KeySystems:

| DRM Name                              | KeySystem      |
| ------------------------------------- | -------------- |
| Widevine                              | com.widevine.alpha |
| PlayReady (android only)              | com.microsoft.playready |
| Wiseplay (android only)               | com.huawei.wiseplay |
| ClearKey (from v.21.5.0 / Kodi 21)    | org.w3.clearkey |

NOTE: Currently only a single DRM can be configured at a time. Therefore manifests with multiple DRM support must be set appropriately according to the use cases and type of operating system.

---

There are two methods for configuring DRM:

<details>
<summary><b>🔵 Method 1: Simplest way, but limited (from v.21.5.0 / Kodi 21)</b><sup> [click to expand]</sup></summary>
<p>

Use property: `inputstream.adaptive.drm_legacy`

This is the simplest way to set up a DRM (for cases where the provider does not require advanced configurations such as wrappers, certificate, etc...) and it is more suitable for playlist files (e.g. STRM/M3U8).

_NOTE: This property was added as a future easy replacement for `inputstream.adaptive.license_type` / `inputstream.adaptive.license_key`. In the future, the intention is to full replace license_type/license_key (and others) properties with a new more advanced property._

The expected value is a string, which can be extended with 2 more optional pipes `|` as required:<br/>
`[DRM KeySystem] | [License server URL or KeyId's] | [License server headers]`

Template fields:
- **[DRM KeySystem]**<br/>
The KeySystem of the DRM to be used, use the string as shown in the table on top.

- **[License server URL or KeyId's]**<br/>
Some DRM's, usually with Widevine, you need to specify the URL of the license server.<br/>
With DRM ClearKey can be, optionally, possible to specify KeyId's for decryption in the following format:
`kid1:key1,kid2:key2,kid3:key3,...`

- **[License server headers]**<br/>
Allow you to add custom HTTP headers for the license HTTP request. With some providers it may be necessary to avoid a server rejection of the HTTP request.<br/>
We suggest to URL encode the headers values. The headers string must follow the scheme: `param1=value1&param2=value2`

Example for Widevine:

```py
# Flat string example
listitem.setProperty('inputstream.adaptive.drm_legacy', 'com.widevine.alpha|https://license.server.com/licenserequest|User-Agent=Mozilla%2F5.0+%28Windows+NT+10.0%3B+Win64%3B+x64%29+AppleWebKit%2F537.36+%28KHTML%2C+like+Gecko%29+Chrome%2F106.0.0.0+Safari%2F537.36')
# Constructed string example
license_headers = {
    'Content-Type': 'application/octet-stream',
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0',
}
from urllib.parse import urlencode
license_config = {
    'DRM KeySystem': 'com.widevine.alpha'
    'License server url': 'https://license.server.com/licenserequest',
    'headers': urlencode(license_headers)
}
listitem.setProperty('inputstream.adaptive.drm_legacy', '|'.join(license_config.values()))
```
Example for PlayReady:
```py
listitem.setProperty('inputstream.adaptive.drm_legacy', 'com.microsoft.playready')
```
Example for ClearKey:
```py
# KeyId's provided by manifest:
listitem.setProperty('inputstream.adaptive.drm_legacy', 'org.w3.clearkey')
# KeyId's provided by property:
listitem.setProperty('inputstream.adaptive.drm_legacy', 'org.w3.clearkey|000102030405060708090a0b0c0d0e0f:00112233445566778899aabbccddeeff')
```

</p></details>
