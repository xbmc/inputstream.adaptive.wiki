## Test matrix
Before release we want to be sure everything is working as expected.

### Test matrix
- Platforms
  - Android
  - LibreELEC
    - Raspberry Pi
  - OSMC (Vero 4K)
  - Raspbian
  - Windows
- Playback
  - inputstream.adaptive
  - inputstream.adaptive + Widevine (DRM)
- Add-ons
  - *Tested by devs/users with every add-on*

## Manual testing
- Playback, pause (long), continue
- Seeking forward, seeking backward
- Seeking forward beyond next segment, seek backward beyond segment
- Play, stop, resume, check if it resumes correctly
- Subtitles?
- Check hardware decoding/software decoding is as expected (media info)
- Check playback quality is as expected (media info)