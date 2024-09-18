## How to configure DRM's by using the new DRM properties

A manifest can support more DRM's, but a device may support only some DRM's, moreover, this add-on also has some limitations based on the operative system used, see also matrix scheme of supported DRM's on the [wiki main page](https://github.com/xbmc/inputstream.adaptive/wiki).

Currently it is mandatory to specify which DRM to use, using the relative Key system string, this is because ISA currently is unable to automate the choice of DRM for the device in use. The new automatic DRM selection system is on development roadmap and will be implemented in future.

There are two ways to configure the DRM:
- `inputstream.adaptive.drm_legacy` To configure a single DRM
- `inputstream.adaptive.drm` To configure a single or multiple DRM's

## How to configure `inputstream.adaptive.drm`

_**WIP (from v.22.x.x / Kodi 22)**_

**WIP NOTICE:** This new property is under development and does not yet support multiple DRM configurations, just a single one.

The `inputstream.adaptive.drm` property allows you to configure ~each supported DRM in a manifest. (WIP)~ a single DRM in a manifest, and allow to configure special cases for other encryptions (e.g. HLS AES-128).

The expected value is a json string, the base scheme is:
```json
{
  "Key system string" : {
    "Parameter name" : <config value>,
    "Parameter name 2" : <config value>,
    ...
  },
  ...
}
```
```py
# Brief example for python, full examples on relative chapter
drm_configs = {
    "com.widevine.alpha": {
        "license": {
            "server_url": "https://theserverurl.com"
        }
    }
}
list_item.setProperty('inputstream.adaptive.drm', json.dumps(drm_configs))
```

**Key system strings:**
Each DRM configuration must be set up by using a Key System string (see supported list above), except for the special cases such as HLS encryption (e.g. AES-128) which Key System string “none” can be used in order to configure these specific use cases.

**Parameter names:**
Unless otherwise specified, each parameter is optional and can be applied to any type of DRM.

- priority - The DRM priority over other DRM's
- persistent_storage - Enable the CDM persistent state
- secure_decoder - Enable/disable secure decoder
- init_data - To set custom initialization data
- pre_init_data - Widevine only, for custom licensed manifests
- optional_key_req_params - To set specific initialization CDM parameters
- license - To configure the license request
