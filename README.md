<p align="center">
  <img src="assets/acousync-live.gif" width="100%" alt="Acousync — Play one song through multiple speakers on Windows or Mac. The dashboard’s CD player animates beside a spinning record.">
</p>

<p align="center">
  <strong><a href="https://github.com/PulindGadhia/Acousync/releases/download/windows-v1.3.2/Acousync-Windows-Setup.exe">↓ Download for Windows</a></strong>
  &nbsp; · &nbsp;
  <strong><a href="https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1-guided/Acousync-3.4.0-beta.1-arm64-guided.dmg">↓ Download for Mac</a></strong>
</p>
<p align="center"><a href="#windows">Windows setup</a> &nbsp; · &nbsp; <a href="#macos">Mac setup</a> &nbsp; · &nbsp; <a href="#calibrate-your-group">Calibration</a> &nbsp; · &nbsp; <a href="#troubleshooting">Help</a></p>

**Acousync plays the same audio through multiple speakers in sync.** Watch a video through your laptop speakers and a Bluetooth speaker, or play a local playlist across speakers from different brands. Acousync uses your microphone to measure when each speaker reaches your seat and adjusts playback timing for the group.

| Online · System Audio | Offline · Your Library |
| --- | --- |
| Play sound from a browser, music player or another supported app. | Import songs, save favorites and play the next track automatically. |
| Choose **Start System Audio** after calibration. | Choose **Add Music**, select a track and press **Play**. |

**How many speakers can I use?** Acousync is designed to support up to eight audio outputs, subject to hardware and operating-system compatibility. Start with two speakers and add one at a time. The computer must be able to play through every output simultaneously.

We’ve tested groups of two and three outputs on physical hardware. Eight outputs have been tested in a software simulation only. Bluetooth capacity depends on the adapter, drivers and audio profiles.

## Setup

| Platform | Free beta | Requirements |
| --- | --- | --- |
| [Windows](#windows) | [1.3.2 · EXE](https://github.com/PulindGadhia/Acousync/releases/tag/windows-v1.3.2) | Windows 11 x64 recommended, WebView2 and Media Foundation |
| [macOS](#macos) | [3.4 Beta 1 · DMG](https://github.com/PulindGadhia/Acousync/releases/tag/v3.4.0-beta.1-guided) | Apple silicon, macOS 14.2 or later |
| Android | **Coming soon** | No APK or release date yet |

Download the **EXE** or **DMG** from this repository’s [Releases](https://github.com/PulindGadhia/Acousync/releases). The automatic ZIP and TAR archives contain documentation and artwork.

### Windows

1. **Download** [Acousync-Windows-Setup.exe](https://github.com/PulindGadhia/Acousync/releases/download/windows-v1.3.2/Acousync-Windows-Setup.exe) and the [matching checksum](https://github.com/PulindGadhia/Acousync/releases/download/windows-v1.3.2/Acousync-Windows-Setup.exe.sha256). Close any running copy of Acousync.
2. **Verify** the file using the PowerShell steps below. Open the installer only if the check passes and you trust the release.

<details>
<summary>Check the Windows download in PowerShell</summary>

Open PowerShell in the folder containing both files. Keep their original names.

```powershell
$expected = ((Get-Content .\Acousync-Windows-Setup.exe.sha256 -Raw) -split '\s+')[0]
(Get-FileHash .\Acousync-Windows-Setup.exe -Algorithm SHA256).Hash -eq $expected
```

Expect `True`. Stop if the result is `False` or you see an error. A match verifies file integrity against the published checksum. It cannot establish the publisher’s identity.
</details>

> [!IMPORTANT]
> **“Windows protected your PC”** may appear because this beta is unsigned. If Microsoft Defender SmartScreen reports an **unrecognized app**, select **More info** to review the filename and publisher. Only if you trust this release, verified the checksum and recognize `Acousync-Windows-Setup.exe`, you can choose **Run anyway** if Windows offers it. Otherwise choose **Don't run**.
>
> Stop if Defender detects a threat, the file differs, or Windows or your administrator blocks installation. Keep security protections enabled. [How Microsoft SmartScreen evaluates downloads](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)

3. **Install** by choosing your shortcuts and clicking **Install → Finish**. Open **Acousync Windows** from Start. If the dashboard fails to load, check the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
4. **Connect** your speakers in Windows Sound settings. Select them in the Acousync sidebar, confirm the PC microphone and [calibrate your group](#calibrate-your-group). **Quick tour** replays the highlighted walkthrough.
5. **Play** a song in Chrome. Leave **Auto** on and click **Start System Audio**. If several outputs are active, match **Capture from** to Chrome’s output in **Volume Mixer**.

<details>
<summary>Windows walkthrough and routing options</summary>

![First step of the Acousync Windows tour with example speakers](assets/windows-setup.png)

- **Mirror mode** keeps the Windows original playing on one selected speaker. **Copies** adjusts the other speakers. The original can play early because Acousync cannot delay it.
- **Group mode** gives Acousync timing control over every selected speaker. To avoid an extra audible copy, assign your browser to a separate silent virtual playback endpoint in Volume Mixer. Choose it under **Capture from** and leave it unchecked in Speakers. No virtual driver is bundled. Restore your app’s output when finished.
- Each **Device** slider displays the level Windows reports. Some speakers also have separate physical volume controls. **All speakers** changes supported device levels together. Expand **Audio details** for signal levels and clock readings.
</details>

### macOS

1. **Check compatibility** in **Apple menu → About This Mac**. You need an M-series chip and macOS 14.2 or later.
2. **Download** the [Mac disk image](https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1-guided/Acousync-3.4.0-beta.1-arm64-guided.dmg) and verify it using the Terminal steps below.

<details>
<summary>Check the Mac download in Terminal</summary>

**Mac Terminal** · Save the [Mac checksum](https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1-guided/Acousync-3.4.0-beta.1-arm64-guided.dmg.sha256) and DMG in Downloads.

```sh
cd ~/Downloads
shasum -a 256 -c Acousync-3.4.0-beta.1-arm64-guided.dmg.sha256
```

Look for `OK`. Stop if the check fails.
</details>

3. **Install** by opening the DMG. Read **01 - Read Me First.pdf** or the plain-text guide. Quit older copies, drag **Acousync 3.4 Beta** to **Applications**, close the guides and eject the disk image. Open the app from **Finder → Applications**. If the app already works, you can keep your existing copy.
   - If you see **“Acousync 3.4 Beta” Not Opened**, follow [Mac first-launch help](#mac-first-launch-help). This beta is ad hoc signed and has no Apple notarization.
4. **Connect** your speakers in macOS, select them in Acousync and [calibrate your group](#calibrate-your-group). Allow microphone access for the measurement.
5. **Play** by choosing **Online → Start System Audio**. Allow system audio recording when prompted, then start audio in a supported app.

<details>
<summary>Illustrated Mac installation guide</summary>

![Acousync installation, first-launch warning and speaker setup on Apple silicon](assets/mac-setup.png)

</details>

<details>
<summary>View the Mac dashboard</summary>

![Acousync on macOS showing speakers, listening modes and System Audio](assets/dashboard.png)
</details>

## Calibrate your group

1. **Select** at least two speakers in the sidebar. Check that each is unmuted. Set comfortable levels and remove headphones before the test.
2. **Measure** where you listen. Choose a microphone that can hear every speaker and grant microphone access. Windows tries to select the PC microphone automatically.
3. **Calibrate** with other audio paused. You’ll hear short test tones. Successful calibration sets supported device levels to **50%**. Start playback at a low app volume.
4. **Listen** using the Online steps above or choose **Offline → Add Music**, import a song and press **Play**. Quick Start reuses saved timing. Recalibrate after moving or reconnecting speakers.

| Listening mode | Best use |
| --- | --- |
| Music | Everyday listening |
| Cinema | Lower buffering for video on stable connections |
| Party | Extra buffering for wireless groups that stutter |

Stop routing before changing modes. Bluetooth latency may still affect video lip-sync.

## How we built it

![Acousync timing simulation. Three waveforms arrive at different times, then align as the slower speakers start earlier.](assets/speaker-sync.gif)

In this simulation, the laptop takes **12 ms** to produce sound. The wired speaker takes **72 ms** and the Bluetooth speaker **132 ms**. Acousync schedules the wired speaker **60 ms earlier** and the Bluetooth speaker **120 ms earlier** than the laptop so the same beat reaches the microphone together.

1. **Measure.** Each speaker plays a known signal. Acousync finds that signal in the microphone recording to measure when it arrived.
2. **Align.** The engine adjusts each output’s start time, then plays another round of tones to check the result.
3. **Track drift.** During playback, Acousync follows the speakers’ independent clocks and makes small timing corrections without repeating test tones.

**Under 2 ms** is the acoustic target at the microphone. The live graph shows software timing. To measure sound at your seat again, pause playback and choose **Run Audible Sync Check**.

<details>
<summary>Engineering notes and eight-output simulation</summary>

The Mac app uses SwiftUI and Core Audio. The Windows app pairs a WebView2 dashboard with a native C engine using WASAPI for audio and Media Foundation for track decoding.

We tested the Windows engine’s timing functions with eight simulated clocks over eight modeled hours. Fixed delays ranged from 12 to 323 ms and clock rates varied from −150 to +200 parts per million. The maximum difference between delay-adjusted playback positions was **0.152 ms** in this model. The simulation did not exercise physical speakers, Bluetooth radios, Windows audio drivers or room acoustics.

</details>

## Troubleshooting

### Mac first-launch help

If Apple says it **could not verify** Acousync, click **Done**. This build has no Developer ID signature or notarization. Only continue if you trust the release and have [checked the download](#macos). A matching checksum alone cannot establish safety.

1. Open **Apple menu → System Settings → Privacy & Security**. Scroll to **Security**.
2. Find **Acousync 3.4 Beta**. Select **Open** if shown, then **Open Anyway**. Authenticate and confirm. This exception applies to the app.
3. If the option is missing, [Apple says it is available for about an hour](https://support.apple.com/guide/mac-help/mh40617/mac) after a launch attempt. Try opening the verified copy in Applications once more, then check Settings again.

> [!CAUTION]
> Stop if macOS reports malware or damage, the checksum differs, the Mac is managed and installation is blocked, or you are unsure. Keep Gatekeeper enabled. If the option remains unavailable, contact your administrator or [report the issue](https://github.com/PulindGadhia/Acousync/issues/new/choose).

### Playback and calibration

| What you hear or see | What to check |
| --- | --- |
| Only one speaker plays | **Ready** means calibration is complete. Start System Audio. On Windows, confirm the source in Volume Mixer. |
| A speaker misses calibration | Confirm microphone permissions and mute settings. Reduce background noise and move the mic within range of every speaker. |
| No signal in Online mode | Check **Monitor Only** for input, then stop monitoring before routing. Some protected audio cannot be captured. |
| A speaker reconnects late | Wait for it to return, then stop playback and recalibrate. |
| Playback stutters | Try Party mode or a smaller group. |

[Report a problem](https://github.com/PulindGadhia/Acousync/issues/new/choose) with the OS, app version, speakers, connection types and steps to reproduce it. Leave out private recordings, serial numbers and device IDs.

## Privacy and removal

Calibration uses the microphone. System audio is processed locally in memory. Preferences, favorites and imported tracks stay on the computer.

- **Windows** · Quit Acousync and uninstall it through **Settings → Apps → Installed apps**. Imported tracks remain in `%LOCALAPPDATA%\Acousync\Music`.
- **Mac** · Quit Acousync and move the app to Trash. Imported tracks remain in `~/Library/Application Support/Acousync34/Music`.

This repository hosts downloads, documentation, artwork and issue reports. The application source is private.
