Report here your test results for upcoming release candidates.

## Version 2.6.15 (b437272) for Kodi v19 (Matrix)
**Download:** [Most platforms](https://jenkins.kodi.tv/blue/organizations/jenkins/xbmc%2Finputstream.adaptive/detail/PR-683/1/artifacts)

If building yourself please be sure to build from https://github.com/xbmc/inputstream.adaptive/commit/da6d74e12a7829914cb5dfce51432d6eab449fcc

|Platform                  |Add-on                                       |Users               |Remarks                        
|--------------------------|---------------------------------------------|--------------------|----------------------
|Platform                  |add-on name                                  |@glennguy           |Works/issues/etc.

## Known issues

## Version 2.4.3 (0a07161) for Kodi v18 (Leia)
**Download:** [Most platforms](https://jenkins.kodi.tv/blue/organizations/jenkins/peak3d%2Finputstream.adaptive/detail/Leia_backport/3/artifacts/) | [LibreELEC / RPi](http://users.telenet.be/peno/kodi/addons/inputstream.adaptive/)
|Platform                  |Add-on                                       |Users               |Remarks                        
|--------------------------|---------------------------------------------|--------------------|----------------------
|Android 8.0 64bit         |netflix                                      |@CastagnaIT         |Works
|Android 8.0 armv7         |amazon                                       |@Sandmann79         |Works
|Android 9.0 64bit         |netflix, dazn                                |@Uukrull            |Works
|LibreELEC 9.2.0 / RPi 3B  |netflix, retrospect, vrt.nu, vtm.go, youtube |@dagwieers          |Works
|LibreELEC 9.2.0 / RPi 3B+ |hgo, netflix                                 |@arvvoid            |Works
|LibreELEC 9.2.0 / RPi 4B  |cutam, retrospect, vrt.nu, vtm.go, yelo      |@peno64             |Works
|macOSX x86_64             |N/A                                          |@enen92             |Unsigned*
|macOSX x86_64             |hgo, netflix                                 |@arvvoid            |Unsigned*
|OSMC / RPi 3B+            |hgo, netflix                                 |@arvvoid            |Works
|OSMC / Vero4K+            |vtm.go, netflix                              |@michaelarnauts     |Works
|Ubuntu 19.10 x64          |vtm.go                                       |@michaelarnauts     |Works
|Windows 10 x64            |netflix                                      |@CastagnaIT         |Works
|Windows 10 x64            |cutam, retrospect, vrt.nu, vtm.go, yelo      |@peno64             |Works
|Windows 10 x64            |hgo, netflix                                 |@arvvoid            |Works
|Windows 10 x64            |amazon                                       |@Sandmann79         |Works

### Known issues
- On macOS the library is not signed, while Kodi is signed.
  - Removing the signature on Kodi for testing works fine.
- When seeking (backwards) sound is lost for a few seconds (in **vrt.nu**, **vtm.go**)
  - @peno64: I don't have this on LibreELEC/RPi. Both addons almost immediately give sound after seeking backwards
- In **retrospect** (channel Vier/Vijf/Zes) playback jumps forward/backward.
  [retrospect#1089](https://github.com/retrospect-addon/plugin.video.retrospect/issues/1089)
  - Using OMXPlayer in Kodi helps with audio sync issues, but doesn't solve it completely
- In **vtm.go** playback stalls at the very start after first VTM GO ad.
  [#332](https://github.com/peak3d/inputstream.adaptive/issues/332)
  [vtm.go#139](https://github.com/michaelarnauts/plugin.video.vtm.go/issues/139)
  - Pausing briefly helps to overcome this.
- In **vtm.go** and **yelo** sound is lost for a few seconds at the start.