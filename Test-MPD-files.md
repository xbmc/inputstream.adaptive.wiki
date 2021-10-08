A way to test a MPD file with Kodi is create a STRM file,
basically you have to create a text file with `.strm` extension,
which content should look like this:

```
#KODIPROP:inputstream=inputstream.adaptive
#KODIPROP:inputstream.adaptive.manifest_type=mpd
#KODIPROP:inputstream.adaptive.license_type=com.widevine.alpha
http://the/url/to/file.mpd
```

All properties are listed on [[Integration]] page.


Another way to thest the MPD is use some online players such as:
http://players.akamai.com/players/dashjs
