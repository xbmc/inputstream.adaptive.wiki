There are a lot of protocols features, most of them are partially supported or not implemented and cause bad/wrong playback.

This list shows some of the most common known (always referred to current development branch):
- DASH Live: `UTCTiming` tag not supported, cause bad playback like bad buffering or playback stop, due to bad timing on manifest updates.
- DASH Live: Video service that provides a live stream that is converted to VOD when live ends, is not supported, may cause weird buffering.
- DASH with multi-periods: Are not well supported, video with e.g. ADS contents may stuck playback.
- HLS with DISCONTINUTIES: Are not well supported, video with e.g. ADS contents may stuck playback.
- DASH with audio included to video stream: Not supported.
- DASH with `SubRepresentation` (audio included to video stream): Not supported.
- DASH with `SegmentTemplate` having `publishTime`/`presentationTimeOffset`, are not implemented and may cause wrong playback due to wrong timing.
- HLS with a video TS stream having multiple included audio streams is not supported.
- DASH with multiple `BaseURL` tags are not supported, only the first `BaseURL` will be considered, but if for some reason fails dont exists any fallback to the others and playback may be stop.
- HLS with Playready DRM encryption is not supported.

This list is only illustrative, these features may be implemented in the future but there is no timeline, any help to improve this component is valuable.