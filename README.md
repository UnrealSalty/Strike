<div align="center">

<img src="art/wordmark.png" alt="Strike" width="280">

# Your car. On watch.

**Dashcam, parked surveillance and live view for BYD.**

Strike runs on your BYD's head unit and uses the cameras and screen the car already has.
It records your drives, watches the car while it is parked, and shows the cameras live on the head unit or in a browser.
Footage stays on the car. No account or subscription.

[![Latest release](https://img.shields.io/github/v/release/UnrealSalty/Strike?style=flat-square&label=release&color=2b6cff)](https://github.com/UnrealSalty/Strike/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/UnrealSalty/Strike/total?style=flat-square&label=downloads&color=2b6cff)](https://github.com/UnrealSalty/Strike/releases)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/DTBZRgHX3s)

[**Download**](https://strikebyd.com/download) &nbsp;&middot;&nbsp; [**Install guide**](https://strikebyd.com/install) &nbsp;&middot;&nbsp; [**Website**](https://strikebyd.com) &nbsp;&middot;&nbsp; [**Releases**](https://github.com/UnrealSalty/Strike/releases/latest)

<img src="art/screenshots/dashboard.webp" alt="Strike dashboard on the head unit with battery, range, the latest surveillance clip, today's recordings and service status" width="900">

</div>

Strike for the car is at version 5 and is updated often. The newest release is always at
https://github.com/UnrealSalty/Strike/releases/latest. Download `Strike.apk` from the
[download page](https://strikebyd.com/download) or the [latest GitHub release](https://github.com/UnrealSalty/Strike/releases/latest).
Screenshots show the Strike interface with sample data.

## Features

| | What Strike does |
| --- | --- |
| **Dashcam** | Records while the car is on, or only while driving. Choose clip length, quality, frame rate, H.264 or H.265, and optional cabin audio. |
| **Parked surveillance** | **Smart** mode keeps clips of people and vehicles, starting a few seconds before each detection. **Continuous** mode records the whole time. It arms when the car is off, or when it is off and locked. |
| **Live view** | On 360-camera cars, watch all four cameras at once or one at a time, on the head unit or in a browser. |
| **Turn signal camera** | On DiLink 3 head units, the camera on the side you indicate appears in a window on the centre screen. |
| **Battery protection** | Surveillance and remote access pause below a battery level you choose, or when the 12 V battery is low. |
| **Analytics** | Your 12 V battery, battery level, stops, drives, clips and events over today, 7 days or 30 days. |
| **Performance** | Scores how hard your recording settings make the head unit work while driving, and shows what costs the most. |
| **Storage** | Internal storage, SD card or USB, with separate limits for recordings and surveillance. The oldest finished clips make room for new ones. |
| **Browser access** | Open Strike on the local network, through your own Cloudflare domain, or through a zrok link, protected by a browser access code. |
| **Updates and languages** | Install updates from **Settings > Updates**. The interface is available in 28 languages. |

Strike records and detects people and vehicles on the head unit. Remote access is optional.
Strike is an independent project and is not affiliated with BYD.

## In the car

<table>
<tr>
<td width="50%" valign="top"><img src="art/screenshots/live.webp" alt="Live page showing four 360 camera views beside the car connection details and the camera picker" width="440"><br><b>Live view</b><br><sub>All four cameras, with the camera picker and connection details beside the feed.</sub></td>
<td width="50%" valign="top"><img src="art/screenshots/recordings.webp" alt="Recordings library with drive and manual clips grouped by day, with search and filters" width="440"><br><b>Recordings</b><br><sub>Drive and manual clips by day, with search, filters and batch delete.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="art/screenshots/playback.webp" alt="Surveillance clip player with a vehicle detection, playback controls and the All, Front, Right, Rear and Left camera picker" width="440"><br><b>Surveillance playback</b><br><sub>Each event shows what was detected. Watch every camera or just one.</sub></td>
<td width="50%" valign="top"><img src="art/screenshots/analytics.webp" alt="Analytics page with the lowest 12 V reading for each day, battery level, battery protection events and parked stops" width="440"><br><b>Analytics</b><br><sub>12 V battery, battery level and parked stops over 7 days.</sub></td>
</tr>
</table>

<sub>Strike 4.1 interface with sample data and a replayed camera frame. Readings, dates and clip sizes are not measurements.</sub>

<a id="four-cameras-one-recording"></a>

## Cameras

Strike supports cameras on **DiLink 3, 4, 5, 100 and 300** head units.

- **Cars with 360 cameras:** Strike finds the 360 camera on its own from BYD's camera map and records the four views into one clip.
  Choose all four or a single camera in live view and playback.
- **Cars without 360 cameras:** the **Rear camera only** mode records the rear camera.
  Automatic detection chooses it on cars that only report a rear camera.

Camera equipment can differ between trims of the same model.
Leave **Settings > Debug > Camera profile** on **Automatic** unless your head unit needs a specific profile.
See [compatibility](#compatibility) for confirmed models.

<a id="parked-not-blind"></a>

## Parked surveillance

**Smart** mode watches for movement, checks it for people and vehicles, and saves an event clip that starts
5 seconds before the detection. It keeps recording for 20 seconds after the last detection and splits long
events into clips of up to 2 minutes. **Proximity** sets how close a person or vehicle has to be.

**Continuous** mode records the whole time surveillance is armed. Surveillance has its own storage, quality
and frame-rate settings, and its clips do not contain cabin audio.

An optional **red screen** shows your own message on the head unit as a deterrent.

Surveillance keeps the head unit and cameras awake, so it uses power. Battery use depends on the car,
firmware and settings. Electric DiLink 100 cars such as the Atto 3 EVO and Dolphin are asked to stay awake
while surveillance runs. On DiLink 5 cars such as the Sealion 7, the **Parked keep-awake** switch in
**Surveillance** does the same. It is off by default, and while it runs the car keeps talking to your key,
so keep your keys away from the car. **Battery protection** in **Settings** pauses surveillance and remote access below
the battery level you choose, or when the 12 V battery is low, and resumes 2 % above that level.
**Analytics** shows each pause and what each stop cost the battery.

<a id="access-from-your-phone"></a>
<a id="set-up-browser-access"></a>

## Browser access

Open **Remote access** on the car to reach Strike from a phone or computer browser.

| Method | Use it for |
| --- | --- |
| **Local network** | A browser on a network that can reach the car. |
| **Cloudflare** | Your own domain, through a Cloudflare tunnel. |
| **zrok** | A public link, with no app to install. |

One remote service runs at a time. Each browser enters the car's **browser access code** once;
regenerating the code signs the other browsers out. The code is separate from the optional in-car PIN.

Recordings stay on the car. Strike has no cloud video archive.
The [browser access guide](docs/usage.md#browser-access) covers Cloudflare and zrok setup.

<a id="strike-connect-for-your-phone"></a>

**Strike Connect**, the phone app, is on the
[App Store](https://apps.apple.com/us/app/strike-connect/id6835586586) for iPhone with iOS 15 or newer, sold separately,
and on [Google Play](https://play.google.com/store/apps/details?id=com.strikebyd.connect) for Android 7 or newer.
[Pairing steps](https://strikebyd.com/pair) are on the website.

## Get started

1. Install `Strike.apk` on the head unit through ADB with the [install guide](https://strikebyd.com/install).
   There is also an [installation video](https://www.youtube.com/watch?v=lWXKXK3n7y0).
2. Open Strike on the car. A new install opens a step-by-step setup: language, storage and microphone
   permissions, USB debugging, storage, when to record, picture and sound, surveillance and, on cars
   that have it, BYD's autostart list.
3. When the car asks **Allow USB debugging?**, tick **Always allow from this computer** and allow it.
   The setup ends with a last check and starts the recorder.
4. Set up **Remote access** to open Strike from a browser, or pair [Strike Connect](https://strikebyd.com/pair).

To update, use **Settings > Updates** or install the new `Strike.apk` over your existing installation.
Do not uninstall first: uninstalling or clearing app data resets access credentials.

## Compatibility

Strike needs a **BYD head unit running Android 9 or newer** on **64-bit ARM**, with compatible cameras
and ignition readings, and local **ADB on port 5555**.
Installing Strike does not turn on ADB or add cameras the car does not have.
If ADB is locked, [check your head unit](https://strikebyd.com/unlock#check-title) before ordering a
remote unlock (USD 60). Assisted installation of Strike is optional and costs USD 50 extra.

Owners have confirmed Strike on these models.

- Atto 2, with the 360 camera or rear camera only
- Atto 3 (EVO)
- Dolphin
- Dolphin Surf
- Seal
- Seal 6
- Seal 6 Touring
- Seal U
- Sealion 7
- Sealion 8
- Shark (listed as **Shark 6** under **Camera profile**)
- [Denza Z9 GT](https://strikebyd.com/compatibility#car-denza-z9-gt) with DiLink 300 and 360° cameras

Compare your firmware and camera setup in the [compatibility table](https://strikebyd.com/compatibility).
It lists parked surveillance results by firmware. If your car is not listed or a camera does not work,
create a **Problem and model report** in **Settings** and send it to Strike from the car.
It collects the head unit, firmware and camera details, never the VIN, location, account names or addresses.
Then describe the problem in a [bug report](https://github.com/UnrealSalty/Strike/issues) or on [Discord](https://discord.gg/DTBZRgHX3s).

## Help and support

- [Install guide](https://strikebyd.com/install) and [installation video](https://www.youtube.com/watch?v=lWXKXK3n7y0)
- [Install from a computer or phone with ADB](docs/installation.md)
- [Recording, surveillance, browser access and camera profiles](docs/usage.md)
- [Updates, PIN recovery and BYD features](docs/usage.md#updates-and-access-recovery)
- [Downloads](https://strikebyd.com/download)
- [Discord community](https://discord.gg/DTBZRgHX3s) and [bug reports](https://github.com/UnrealSalty/Strike/issues)
- [Privacy policy](https://strikebyd.com/privacy) and [terms of service](https://strikebyd.com/terms)
- [Support development](https://buymeacoffee.com/unrealsalty)

## License

Strike is free to use, but it is not open source. All rights are reserved. Its use is governed by
the [Strike End User License Agreement](EULA.md), which does not allow changes, reverse engineering,
redistribution or commercial use.

## Project and third-party components

This public repository hosts official car releases, documentation, screenshots
and issue reports. Application development is maintained in a private repository.

Third-party components retain their upstream licenses:

- [TensorFlow Lite](https://github.com/tensorflow/tensorflow), Apache-2.0. See [the license](licenses/tensorflow-lite.txt).
- [WebRTC](https://webrtc.org/), BSD-3-Clause. See [the notices](licenses/webrtc-notices.md).
- OkHttp, Okio, ZXing, dadb, AndroidX and the Kotlin libraries, Apache-2.0. See [the license](licenses/apache-2.0.txt).
- [Cloudflare connector notices](licenses/cloudflared-notices.txt) and [zrok notices](licenses/zrok-notices.txt).
