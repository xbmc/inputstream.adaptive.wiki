### _Stream selection_ setting how works and possible issues

ISA has the ability to automatically choose which streams _representations_ to send to Kodi.
We are talking about streams _representations_, contained for example inside a DASH manifest.

- Auto

ISA automatically selects the best video/audio representations to send to Kodi (with possible variations related to other settings like bandwidth settings).

- Manual video

ISA automatically selects the best audio representations to send to Kodi, but send ALL video streams representations to Kodi.

- Manual

ISA send all representations to Kodi, which can lead to problems due to the maximum amount of streams manageable by Kodi.

The streams limits on Kodi <= 18.x is of 32 total streams<br>
The streams limits on Kodi >= 19.x is of 256 total streams

Total streams means total of video/audio/subtitle representations.
When this limit is exceeded, the streams will be discarded.

