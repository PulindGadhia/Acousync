![Acousync — Multiple speakers. One soundtrack.](assets/acousync.svg)

<p align="center">
  <strong><a href="https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1/Acousync-3.4.0-beta.1-arm64.dmg">Download for Mac ↓</a></strong>
  &nbsp; · &nbsp; <a href="#first-listen">Setup guide</a>
  &nbsp; · &nbsp; <a href="https://github.com/PulindGadhia/Acousync/releases/tag/v3.4.0-beta.1">Release notes</a>
  &nbsp; · &nbsp; <a href="https://github.com/PulindGadhia/Acousync/issues/new/choose">Report an issue</a>
</p>
<p align="center"><b>3.4 Beta 1</b> &nbsp; • &nbsp; Apple silicon &nbsp; • &nbsp; macOS 14.2 or later</p>

Play a browser video through your MacBook and a Bluetooth speaker, or share a local playlist across several speakers. Acousync measures when each speaker reaches your microphone and uses those measurements to align playback at your listening position.

![The Online dashboard with a Bluetooth speaker, built-in speakers, individual volume sliders and three listening modes](assets/dashboard.png)

## Install on macOS

> [!IMPORTANT]
> This free beta is ad hoc signed. It has no Apple Developer ID signature or Apple notarization. macOS may block first launch. Only proceed if you trust this release. Intel Macs, iPhones and iPads are unsupported.

1. Check **Apple menu → About This Mac** for an Apple M-series chip and macOS 14.2 or later.
2. Download the **DMG** from [Releases](https://github.com/PulindGadhia/Acousync/releases). The automatic source archives contain documentation and images only.
3. Open the DMG, drag **Acousync 3.4 Beta** into **Applications**, then eject the disk image.
4. Quit any older version. Launch the app from Applications.
5. If macOS cannot verify the developer, review [Apple’s guidance](https://support.apple.com/en-us/102445). If you trust the app, look for **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. Stop if macOS reports damage or malware, or your administrator blocks installation.

<details>
<summary>Verify the download in Terminal</summary>

Download the matching <a href="https://github.com/PulindGadhia/Acousync/releases/download/v3.4.0-beta.1/Acousync-3.4.0-beta.1-arm64.dmg.sha256">SHA-256 file</a> alongside the DMG. Keep both filenames unchanged.

```sh
cd ~/Downloads
shasum -a 256 -c Acousync-3.4.0-beta.1-arm64.dmg.sha256
```

Look for `OK`. This checks the file against the published checksum. It does not independently establish publisher identity.
</details>

## First listen

1. **Connect** two outputs in macOS. Start with the built-in speakers and one Bluetooth speaker. Select both in the sidebar.
2. **Measure** at the seat where you listen. Select a microphone that can hear both speakers and allow microphone access. Take earbuds out of your ears before calibration. **Calibrate** plays audible tones and sets selected volumes to **50%** on success.
3. **Choose a source** below. Start with a low master volume.
4. **Balance** individual speakers in the sidebar. The master slider changes the whole mix.

| Source | What to do |
| --- | --- |
| **Online** · System Audio | Pick a mode, click **Start System Audio**, grant system audio recording access and play audio in a supported app. **Monitor Only** checks levels without routing. |
| **Offline** · Local library | Click **Add Music**, import a track, then press Play. Imported copies stay available after the original file moves. |

### Choosing a listening mode

| Mode | When to try it |
| --- | --- |
| Music | Start here for everyday listening. |
| Cinema | Reduce buffering for video on stable connections. Bluetooth delay may still be visible. |
| Party | Give wireless groups extra buffering when playback breaks up. |

Stop System Audio before switching modes. For a previously measured group, **Quick Start** can reuse saved timing. Recalibrate after speakers move or a connection changes.

## Reading the sync check

![Speaker Sync shows 0.431 ms spread at the last check with two active outputs](assets/calibration.png)

In this example, two speakers reached the microphone **0.431 ms apart** during one check. The target is under 2 ms. Results vary by hardware, room and listening position. The live clock estimate tracks software timing. To measure acoustic alignment again, pause playback and choose **Run Audible Sync Check**. Ordinary playback uses no repeating test tones.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| Only one speaker plays | Check both selections and device volumes. Confirm System Audio is routing, then try another source. Protected audio may be unavailable. |
| A speaker misses calibration | Check its mute setting and microphone permission. Reduce background noise and ensure the mic can hear each speaker. |
| Audio drifts after reconnecting | Recalibrate the group. Estimated timing has no current acoustic measurement. |
| Playback stutters | Stop routing, choose Party and restart routing. |

[Share a bug report](https://github.com/PulindGadhia/Acousync/issues/new/choose) with your Mac model, macOS version, speaker models and steps to reproduce. Omit serial numbers, device identifiers and personal recordings.

## Privacy and removal

Calibration and sync checks use the microphone. System Audio processes captured sound in memory on the Mac. Acousync does not upload audio or send analytics. Device settings, timing history, library paths and favorites stay local. Review permissions under **System Settings → Privacy & Security**.

To uninstall, stop routing, quit and move the app to Trash. Imported music remains in `~/Library/Application Support/Acousync34/Music`. Back up any tracks you want before removing that folder.

This repository hosts downloads, documentation and issue reports. The application source is private.
