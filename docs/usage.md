# Use Strike

[Install Strike](installation.md) &middot; [Back to the overview](../README.md)

This guide describes Strike 5 on the car. Screenshots show the interface with sample data.
Strike Connect, the phone app, is on the
[App Store](https://apps.apple.com/us/app/strike-connect/id6835586586) for iPhone with iOS 15 or newer, sold separately,
and on [Google Play](https://play.google.com/store/apps/details?id=com.strikebyd.connect) for Android 7 or newer.

## Recording and storage

Open **Recordings > Settings** on the car.

- **Off** disables ordinary recording.
- **Continuous** records while the car is on.
- **Driving only** pauses in Park.
- Choose clip length, quality, codec, frame rate, resolution and lens correction for the footage you save.
- **Cabin audio** is optional for ordinary recordings. It does not add audio to surveillance clips.

Keep **Recorder** enabled in Services. A running service can be waiting for a
camera or the selected recording mode; check Live and a completed clip after setup.

Recordings and surveillance can use internal storage, SD or USB, with separate
space limits. Retention removes the oldest finished clips within those limits.
Clips still being written cannot be deleted. Use the library's selection controls
to remove several clips at once.

Changing the live-stream quality does not change the quality of saved recordings.
Codec playback support can differ between browsers.

The **Performance** page scores how hard your recording settings make the head unit
work while driving, out of 100, and shows which settings cost the most.

<img src="../art/screenshots/recording-settings.webp" alt="Recording settings with mode, clip length, quality, codec, frame rate, resolution, lens correction, cabin audio and storage limit" width="850">

<img src="../art/screenshots/playback.webp" alt="Car clip player with the full camera mosaic, playback controls and camera selection" width="850">

## Parked surveillance

In **Surveillance > Settings**, turn on **Surveillance on** and choose when it starts:
**On turn off**, or **On lock**, which waits for the car to lock after it is switched off,
or one minute if the lock state is unavailable. Keep Recorder enabled.

**Smart** checks movement and confirms people and vehicles before saving an event.
The clip starts 5 seconds before the detection and continues for 20 seconds after
the last one. Continued activity splits into clips of up to 2 minutes.
**Proximity** sets how close a person or vehicle has to be, from **Very near** to **Very far**.
Farther settings include smaller subjects and can trigger more events.

**Continuous** records throughout the armed period using the configured clip
length. Surveillance has its own quality, frame rate, codec and storage settings.
Surveillance clips do not contain cabin audio.

- **Night boost** brightens surveillance clips and live view when it is dark. Daylight footage is not changed.
- **Show the camera that saw it** makes event pictures show only the camera that saw the person
  or vehicle. Movement-only clips keep every camera.
- **Show a red screen on an event** fills the head unit with red and a message you choose,
  for 5 to 30 seconds. It does not operate the horn, lights, locks or other vehicle controls.
  The red screen can hide while the event clip is still recording.

Parked capture keeps the cameras and head unit awake. Battery use varies with
the car, firmware, settings and nearby activity. **Battery protection** in **Settings**
pauses surveillance and remote access while parked below the battery level you choose,
or when the 12 V battery is low, and resumes 2 % above that level. The **Analytics**
page shows each pause, the 12 V battery by day, and what each stop cost the battery.

Electric DiLink 100 cars such as the Atto 3 EVO and Dolphin are asked to stay awake while
surveillance runs, and asked again every 5 minutes if they refuse. On DiLink 5 cars such as
the Sealion 7, the **Parked keep-awake** switch in **Surveillance** asks the car to stay awake
while parked and lets go as soon as the car is switched on. It is off by default. While it runs,
the car keeps talking to your key, so keep your keys away from the car. It uses the 12 V battery
and pauses if the battery runs low.

A sudden power cut can leave the clip being written incomplete. Test a parked
session on your own vehicle.

<img src="../art/screenshots/surveillance-settings.webp" alt="Surveillance settings showing mode, start, quality, night boost, proximity and the red screen message" width="850">

## Services and logs

**Services** shows **Shell access**, **Recorder**, **Surveillance** and **Remote access**,
with expandable details and switches. **Log** shows Strike's service log, and **Export**
saves it. Review logs for private information before sharing.

## Browser access

<a id="access-from-your-phone"></a>

On the car's **Remote access** page, copy the **Local network** address and open it in a
browser on a network that can reach the car. Enter the **Browser access** code shown on the car.
Regenerating that code signs out the other browsers. The in-car PIN is separate.

Local addresses use HTTP; use a trusted network. For access over the internet,
choose Cloudflare or zrok. Only one remote service runs at a time.

In Live, choose **Auto**, **Low data**, **Balanced** or **High**. These settings
control the live stream without changing recorded clips. Network conditions and
browser codec support still affect playback.

### Cloudflare with your own domain

1. Add your domain to Cloudflare and create a dedicated tunnel in Cloudflare Zero Trust.
2. Copy the tunnel token from the connector installation command.
3. Add a public hostname such as `car.example.com`, with **HTTP** service `127.0.0.1:8090`.
4. On the car's **Remote access** page, choose **Cloudflare**, open **Settings**, enter the
   **Hostname** and **Tunnel token**, choose when it should run, then save.
5. Turn on Remote access and open your hostname. Enter Strike's browser access code.

Use a separate tunnel for each car. Sharing a tunnel token between two running
devices can send browser requests to either device.

Review [Cloudflare's video delivery policy](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)
when choosing a service for live video and clip playback.

### zrok

1. Create a free zrok account and copy its account token.
2. On the car's **Remote access** page, choose **zrok**, open **Settings**, paste the token
   and choose a share name. The car answers at that name on `share.zrok.io`.
3. Turn on Remote access, open the remote address shown there and enter Strike's
   browser access code.

Service availability depends on zrok.

### When remote access runs

Choose **Always**, **Car off** or **On lock** on the car. Automatic operation
requires the relevant ignition or lock readings. A tunnel does not wake the head
unit. The same Remote access control is also shown in Services.

The **Strike Services** option on the Remote access page is for Strike Connect,
the phone app. [Pairing steps](https://strikebyd.com/pair) are on the website.

<img src="../art/screenshots/online.webp" alt="Car Remote access page showing the remote services, a sample remote address, the local network address and the browser access code" width="850">

## Camera profiles

Strike supports cameras on **DiLink 3, 4, 5, 100 and 300** head units.
Start with **Automatic** in **Settings > Debug > Camera profile**.

- On cars with 360 cameras, Strike finds the 360 camera on its own from BYD's camera map
  and records the four views into one clip. Live view and playback can show all four
  or a single camera.
- On cars without 360 cameras, **Rear camera only** records the rear camera, and camera
  selections that do not exist stay disabled. Automatic detection chooses it on cars that
  only report a rear camera.

Vehicle trims can have different camera equipment even when their model names match.
Some head units need a specific profile. A profile's presence does not establish
compatibility with every head unit or firmware. Check the [confirmed models](../README.md#compatibility)
and [compare firmware and camera setups](https://strikebyd.com/compatibility).

Changing the camera profile restarts capture on its own; you do not need to toggle
Recorder. Expect a brief interruption to recording and live view.

For unsupported or incorrect camera views, create a **Problem and model report** in
**Settings** and send it to Strike from the car. It collects the car's model, firmware,
cameras, storage, network and Strike's log, never the VIN, location, account names or
addresses. Then describe the problem in a [bug report](https://github.com/UnrealSalty/Strike/issues).

## BYD features

Under **Settings > BYD features**, you can turn off selected BYD head-unit apps:

- **BYD DVR app** controls BYD's dashcam app (`com.byd.cdr`, or `com.byd.dvr` on some
  cars). It is often installed even on cars without BYD's dashcam.
- **Telenav navigation** controls the navigation app that comes with the car (`com.telenav.app.arp`).
- **Voice assistant wake word** controls whether the microphone listens for "Hey BYD".
- **Traffic monitor** controls `com.byd.trafficmonitor`, which counts the mobile data each
  app uses on the car's SIM, not road traffic.

Nothing changes unless you choose it. Switch the same feature back on to restore
it. Features absent from the head unit show as not installed. These controls
require authorized shell access; they do not operate vehicle locks, climate or driving.

## Updates and access recovery

### Updates

Use **Settings > Updates** on the car to check, download and install a car release, or use
the same authorized `adb install -r` procedure in the [installation guide](installation.md).
Updates install only from the car's screen. In a phone or computer browser, **Settings > Updates**
shows the versions and can check for a new one.
An update must be signed with the same key as the installed car app. Recording pauses
during installation, and Strike restarts afterward.

A normal update preserves your settings, recordings and access configuration.
Uninstalling Strike or clearing its app data resets access credentials.
Footage stored on the selected recording storage is not an app backup.

### Forgotten in-car PIN

The lock screen's **Forgot PIN?** action shows recovery instructions. With an
authorized ADB connection on most units:

```powershell
adb shell touch /data/local/tmp/.strike_pin_reset
```

Some units use another path; follow the exact command displayed by that
unit's lock screen. Reopen Strike, then set a new PIN under **Settings > Security**.
PIN recovery leaves recordings and other settings in place.

## Privacy and storage

Recording and detection run on the car, and recordings stay on the selected
storage. Strike has no cloud video archive. Remote access providers process the
information needed to operate their services.

Read the [privacy policy](https://strikebyd.com/privacy) for data handling, service
providers, retention and deletion details.
