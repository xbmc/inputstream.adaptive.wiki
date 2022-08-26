This feature is available on Kodi 20 and above.

This page list the properties available of each stream selection type.
For more information on stream selector types, see page [[Setting: Stream selection type]].

## Stream selection type setting
The `inputstream.adaptive.stream_selection_type` setting, can be used to take control of this setting for each individual add-on, instead of setting it globally from the setting window of InputStream Adaptive add-on.

**Caution:** This will make the "stream selection type" setting in the InputStream Adaptive setting window ineffective, so consider to allowing the user choice to use or not this override setting in your add-on settings.

The [properties](#properties-definitions) of each stream selection type (e.g. `chooser_bandwidth_max`), can also be set without force a specific stream selection type, so by using `inputstream.adaptive.stream_selection_type`. In this case the properties defined by your add-on, will override user settings only when supported by the stream selection type chosen by the user. See below to know the supported properties for each type.

## Stream selection type values

### Adaptive

```python
listitem.setProperty('inputstream.adaptive.stream_selection_type', 'adaptive')
```

- [inputstream.adaptive.chooser_bandwidth_max](#inputstreamadaptivechooser_bandwidth_max)
- [inputstream.adaptive.chooser_resolution_max](#inputstreamadaptivechooser_resolution_max)
- [inputstream.adaptive.chooser_resolution_secure_max](#inputstreamadaptivechooser_resolution_secure_max)

### Fixed resolution

```python
listitem.setProperty('inputstream.adaptive.stream_selection_type', 'fixed-res')
```

- [inputstream.adaptive.chooser_resolution_max](#inputstreamadaptivechooser_resolution_max)
- [inputstream.adaptive.chooser_resolution_secure_max](#inputstreamadaptivechooser_resolution_secure_max)

### Ask quality

```python
listitem.setProperty('inputstream.adaptive.stream_selection_type', 'ask-quality')
```

- No property supported.

### Manual OSD

```python
listitem.setProperty('inputstream.adaptive.stream_selection_type', 'manual-osd')
```

- No property supported.

## Properties definitions

### inputstream.adaptive.chooser_bandwidth_max
Allows to set the maximum stream bandwidth. The value is defined in bit/s.

This property can override the user setting _Maximum bandwidth_, but only if the value is less than the user setting.

```python
listitem.setProperty('inputstream.adaptive.chooser_bandwidth_max', '10000000')
```

### inputstream.adaptive.chooser_resolution_max
Allows to set the maximum stream resolution for non-protected videos.

This property can override the user setting _Maximum resolution_, but only if the value is less than the user setting.

Values: 480p, 640p, 720p, 1080p, 2K, 1440p, 4K

```python
listitem.setProperty('inputstream.adaptive.chooser_resolution_max', '720p')
```

### inputstream.adaptive.chooser_resolution_secure_max
Allows to set the maximum stream resolution for DRM-protected videos.

This property can override the user setting _Maximum resolution for DRM videos_, but only if the value is less than the user setting.

Values: 480p, 640p, 720p, 1080p, 2K, 1440p, 4K

```python
listitem.setProperty('inputstream.adaptive.chooser_resolution_secure_max', '720p')
```
