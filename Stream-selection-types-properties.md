This feature is available on Kodi 20 and above.

This page list the properties available of each stream selection type.
For more information on stream selector types, see page [[Setting: Stream selection type]].

## Stream selectors properties

### Adaptive

```python
listitem.setProperty('inputstream.adaptive.stream_selection_type', 'adaptive')
```

- [inputstream.adaptive.chooser_bandwidth_max](#inputstreamadaptivechooser_bandwidth_max)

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
