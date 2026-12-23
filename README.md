<p align="center"><img src="assets/logo.png" width="104" alt="Acousync logo"></p>
<h1 align="center">Acousync</h1>
<p align="center"><strong>Multiple speakers. One soundtrack.</strong></p>
<p align="center">Play the same audio through Bluetooth, wired and built-in speakers from one computer.</p>
<p align="center">
  <a href="https://github.com/PulindGadhia/Acousync/releases/download/windows-v1.3.2/Acousync-Windows-Setup.exe"><strong>Download for Windows ↓</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1/Acousync-3.4.0-beta.1-arm64.dmg"><strong>Download for Mac ↓</strong></a>
  &nbsp; · &nbsp; <a href="#setup">Setup guide</a>
  &nbsp; · &nbsp; <a href="https://github.com/PulindGadhia/Acousync/issues/new/choose">Report an issue</a>
</p>

![Three independent audio paths converge into one animated waveform](assets/acousync.svg)

Acousync lets you pair a laptop speaker with a Bluetooth speaker or bring speakers from different brands into one group. It uses a microphone to measure when sound reaches your seat, then adjusts playback timing for each output. Use **Online** for browser audio and other apps, or **Offline** for a local music library.

| Platform | Availability | Requirements |
| --- | --- | --- |
| **Windows** | [1.3.2 beta · EXE](https://github.com/PulindGadhia/Acousync/releases/tag/windows-v1.3.2) | Windows 11 x64 recommended, WebView2 and Media Foundation |
| **macOS** | [3.4 Beta 1 · DMG](https://github.com/PulindGadhia/Acousync/releases/tag/v3.4.0-beta.1) | Apple silicon, macOS 14.2 or later |
| **Android** | **Coming soon** | No APK or release date yet |

**How many speakers can I use?** Both desktop apps support **2–8 selectable outputs** per group. Each output must be available to the operating system at the same time. Your Bluetooth adapter, drivers and audio profiles determine how many wireless speakers can play together. Start with two and add one at a time.

## Setup

> [!IMPORTANT]
> These are free beta builds. The Windows installer is unsigned. The Mac app is ad hoc signed and has no Apple notarization. Your operating system may block installation. Keep security protections enabled and stop if a file is blocked or its checksum differs. Download the installer or disk image from Releases. The automatic ZIP and TAR archives contain documentation and artwork.

### Windows

1. Download [Acousync-Windows-Setup.exe](https://github.com/PulindGadhia/Acousync/releases/download/windows-v1.3.2/Acousync-Windows-Setup.exe). Close any running copy of Acousync.
2. Open Setup, choose your shortcuts, then click **Install → Finish**. If the dashboard cannot load, check the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Connect your speakers in Windows Sound settings. Open **Acousync Windows** from Start. The first launch highlights the controls. Choose **Quick tour** to replay it.
4. Follow [Calibrate your group](#calibrate-your-group). For browser audio, start a song, leave **Auto** on and click **Start System Audio**. If several outputs are playing, match **Capture from** to your app’s output in **Volume Mixer**.

<details>
<summary>Windows walkthrough and routing options</summary>

![First step of the Acousync Windows tour with example speakers](assets/windows-setup.png)

- **Mirror mode** keeps the Windows original playing on one selected speaker. **Copies** adjusts the other speakers. The original can play early because Acousync cannot delay it.
- **Group mode** gives Acousync timing control over every selected speaker. To avoid an extra audible copy, assign your browser to a separate silent virtual playback endpoint in Volume Mixer. Choose it under **Capture from** and leave it unchecked in Speakers. No virtual driver is bundled. Restore your app’s output when finished.
- Each **Device** slider displays the level Windows reports. Some speakers also have separate physical volume controls. **All speakers** changes supported device levels together. Expand **Audio details** for signal levels and clock readings.
</details>

### macOS

1. Check **Apple menu → About This Mac** for an M-series chip and macOS 14.2 or later.
2. [Download the Mac disk image](https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1/Acousync-3.4.0-beta.1-arm64.dmg). Open it, drag **Acousync 3.4 Beta** to **Applications**, then eject the image.
3. Connect your speakers, quit any older version and open Acousync from Applications. Review [Apple’s guidance](https://support.apple.com/en-us/102445) if a security alert appears.
4. [Calibrate your group](#calibrate-your-group). Choose **Online → Start System Audio**, allow system audio recording when prompted, then play sound in a supported app.

<details>
<summary>View the Mac dashboard</summary>

![Acousync on macOS showing speakers, listening modes and System Audio](assets/dashboard.png)
</details>

<details>
<summary>Verify either download with SHA-256</summary>

**Windows PowerShell** · Save the [Windows checksum](https://github.com/PulindGadhia/Acousync/releases/download/windows-v1.3.2/Acousync-Windows-Setup.exe.sha256) beside the installer and run these commands in that folder.

```powershell
$expected = ((Get-Content .\Acousync-Windows-Setup.exe.sha256 -Raw) -split '\s+')[0]
(Get-FileHash .\Acousync-Windows-Setup.exe -Algorithm SHA256).Hash -eq $expected
```

**Mac Terminal** · Save the [Mac checksum](https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1/Acousync-3.4.0-beta.1-arm64.dmg.sha256) and DMG in Downloads.

```sh
cd ~/Downloads
shasum -a 256 -c Acousync-3.4.0-beta.1-arm64.dmg.sha256
```

Expect `True` on Windows or `OK` on Mac. This comparison checks file integrity against the published hash. It cannot independently verify who signed or published the file.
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

The Mac app uses SwiftUI and Core Audio. The Windows app pairs a WebView2 dashboard with a native C engine using WASAPI for Windows audio and Media Foundation for track decoding.

1. **Measure arrival time.** Each speaker plays a known signal. The engine compares the microphone recording with that signal to locate its arrival.
2. **Align the group.** Relative delays tell the engine how much earlier to schedule slower outputs. It checks the result with additional tones.
3. **Track drift.** Independent speaker clocks run at slightly different speeds. During playback the engine follows clock readings and makes small timing corrections without repeating calibration tones.

![Mac calibration example with two outputs measured 0.431 milliseconds apart](assets/calibration.png)

**Under 2 ms** is the acoustic target at the microphone. The example shows a 0.431 ms spread during one check. The live graph tracks software timing. To measure physical alignment again, pause the music and choose **Run Audible Sync Check**.

## Troubleshooting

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
