[![Build Status](https://jenkins.kodi.tv/view/Matrix%20Binary%20Addons/job/xbmc/job/inputstream.adaptive/job/Matrix/badge/icon)](https://jenkins.kodi.tv/view/Matrix%20Binary%20Addons/job/xbmc/job/inputstream.adaptive/job/Matrix/)
[![License: GPL-2.0](https://img.shields.io/badge/License-GPL2-blue.svg)](https://opensource.org/licenses/GPL-2.0)
[![Contributors](https://img.shields.io/github/contributors/peak3d/inputstream.adaptive.svg)](https://github.com/peak3d/inputstream.adaptive/graphs/contributors)

# Welcome to the inputstream.adaptive wiki!

**inputstream.adaptive** is a binary Kodi add-on wich acts as a demuxer for segmented, multi-bitrate internet streams.

### Supported DRM
* Google Widevine (on non-Android systems is required the installation of WV library, not included with this add-on)
* Microsoft PlayReady (Android only)
* Huawei WisePlay (Android only)

### Supported streaming protocols (VOD and LIVE contents)
The most common protocols are supported, but due to the wide variety of manifest features, some specific manifests may not work correctly.

* MPEG-DASH `.mpd`
* HLS `.m3u8` (currently limited to multi-bitrate playlists only)
* Microsoft Smooth Streaming `.ism`

### Supported encryptions
* MPEG-DASH: AES-128 CTR (cenc mode), AES-128 CBC (cbcs mode) ***note 1**
* HLS: AES-128
* Microsoft Smooth Streaming: AES-128

***note 1:** _CBCS mode is implemented on Kodi 20 and above, this support is currently not stable therefore on some systems you may experience Kodi crashes (ref. [#883](https://github.com/xbmc/inputstream.adaptive/pull/883))._

### How to install
inputstream.adaptive is an official Kodi binary add-on and therefore either already installed or available from Kodi repository under _VideoPlayer InputStream_ category.

On some linux systems and/or Kodi OS's, may not be available on Kodi repository and may need to be installed through other channels, please refer to the respective documentation to know how to install the appropriate version for your system.
