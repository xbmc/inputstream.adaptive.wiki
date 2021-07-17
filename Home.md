[![Build Status](https://jenkins.kodi.tv/view/Matrix%20Binary%20Addons/job/xbmc/job/inputstream.adaptive/job/Matrix/badge/icon)](https://jenkins.kodi.tv/view/Matrix%20Binary%20Addons/job/xbmc/job/inputstream.adaptive/job/Matrix/)
[![License: GPL-2.0](https://img.shields.io/badge/License-GPL2-blue.svg)](https://opensource.org/licenses/GPL-2.0)
[![Contributors](https://img.shields.io/github/contributors/peak3d/inputstream.adaptive.svg)](https://github.com/peak3d/inputstream.adaptive/graphs/contributors)

# Welcome to the inputstream.adaptive wiki!

**inputstream.adaptive** is a binary kodi addon wich acts as a demuxer for segmented, multi-bitrate internet streams.

### Supported formats (VOD + LIVE):
* MPEG Dash manifest (.mpd)
* Smoothstream manifest (.ism)
* HLS multi-bitrate playlists (.m3u8)

### Supported DRM:
* Microsoft PlayReady (Android only)
* Google Widevine (Android over MediaDRM API, other platforms over libssd_wv wrapper
* AES-128 native decryption for encrypted HLS streams.

### How to install
inputstream.adaptive is an official kodi binary addon and therefore either already installed or available from kodi binary repo repository (linux). Pls. refer to kodi sources about how to install kodi binary addons if its not in your installation.

### Developer corner
* Technical overview (tbd)
* [[Integration]]
* [[Playing multi bitrate stream from a .strm file]]