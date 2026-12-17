# Bluetooth Priority – setup and playback gain

**Windows x64 · Bluetooth Priority 1.1.16 or later**

The short path: **start Bluetooth Priority → attach Equalizer APO to your output → test quietly → adjust dB in the app**. Set up each output once. Driver compatibility varies.

[Magyar útmutató](SETUP.hu.md)

## What to install

| Feature | Requirements |
|---|---|
| Device priority, automatic switching, Windows volume | Bluetooth Priority and a working Windows audio device. |
| Separate playback gain | Bluetooth Priority **1.1.16+**, plus Equalizer APO or APO-XT attached to the output. |

The Windows x64 release includes its .NET runtime. You do not need an SDK, Peace, or another equalizer interface. Bluetooth Priority does not automatically install or attach an APO.

Download the current Windows x64 ZIP from the [latest GitHub release](https://github.com/istvanvass982-tech/Bluetooth-Priority/releases/latest). Check your running version under **About**.

## 1. Start the app

Extract the entire portable ZIP to a writable folder and run **BluetoothPriority.exe**. Its preferences live in the adjacent `Data` folder. For an existing installed edition, use its matching installer/updater. **Do not overwrite an installed edition with the portable EXE:** it uses a different preferences location.

Open the tray panel and select your connected headphones or speakers. Confirm that Windows is playing through that same output.

## 2. Set up one APO

If you already have a working Equalizer APO installation, keep it. Otherwise use either:

- [Equalizer APO official downloads](https://sourceforge.net/projects/equalizerapo/files/) and its [installation guide](https://sourceforge.net/p/equalizerapo/wiki/Documentation/).
- [Equalizer APO-XT official releases](https://github.com/ripDZL/EqualizerAPO-XT/releases/latest). **EqualizerAPO-XT-Setup.exe** selects a suitable build automatically; follow that release's instructions.

Installation and endpoint attachment may require Windows administrator approval. Continue running Bluetooth Priority as your normal user.

1. Lower Windows output volume to **3–5%** and stop loud playback.
2. Open the APO's **Configurator / Device Selector**.
3. Under **Playback devices**, select the actual output you want to use, such as your headset's **stereo** output. Leave recording devices alone for this task.
4. Keep the normal installation options. If stages are shown, **post-mix** processing must be enabled; pre-mix alone is insufficient for this app.
5. Save. Follow any audio-service restart or Windows restart request. If the selector provides a live device test, it must succeed.
6. In Windows Sound settings for that output, **Audio enhancements** must not be **Off**. Choose device default effects when offered.

Back in Bluetooth Priority, a supported output should show an adjustable dB value. This establishes configuration access; test the actual sound next.

## 3. Check the starting profile

A fresh APO installation can include example EQ or preamp settings. **For a completely new, unused installation**, back up the profile and use the Configuration Editor to create a neutral starting profile without active example filters or another preamp. A main configuration containing only a comment, such as `# Neutral starting profile`, adds no processing.

For an existing installation, preserve your filters and microphone settings. Do not replace the entire `config.txt` with an online example. A shared global preamp may need a device-specific adjustment by someone familiar with the profile.

**0 dB means no additional gain from Bluetooth Priority.** Existing EQ and preamps can still apply; multiple preamps can add together.

## 4. Test quietly and adjust

Keep Windows volume low and play a quiet, steady sound. Click the output's **dB** value in either playback list. Try **0 → +1 → 0 dB**. The Windows percentage should stay unchanged. If it works, increase gain gradually; reduce it if you hear clipping or distortion.

| Control | Action |
|---|---|
| **− / +** | 1 dB steps, from −12 to +12 dB. |
| **0 dB** | Reset this output's additional gain. |
| **Undo** | Reverse the last adjustment if it has not changed elsewhere. |
| Bottom **0–100%** slider | Independent Windows volume; the percentage appears to the right of the slider. |

![Example of separate Windows volume and playback gain](images/playback-gain.png)

*Illustrative test fixture: 38% Windows volume and +3 dB playback gain. This is not a user's live configuration.*

Values persist per endpoint in the APO profile across app restarts and output changes. **Attach the APO separately to each new output.** Copying portable `Data` to another PC does not transfer APO installation or endpoint attachments.

## Troubleshooting and rollback

| Problem | Next step |
|---|---|
| No playback dB button | Open **About → Playback gain setup** from the tray menu. Check the output's APO attachment, Windows audio enhancements, and profile write permissions. |
| Value changes without an audible effect | Check the player's output. Try shared Windows audio; exclusive/RAW and some ASIO paths can bypass normal effects. Restart the player or Windows if needed. |
| APO live test fails | Keep gain low, undo your endpoint attachment, and follow the APO's official troubleshooting instructions. |
| Profile is not writable | Check the installation and configuration-folder permissions; do not keep running Bluetooth Priority as administrator to hide the problem. |
| Distortion | Reduce gain. Positive digital gain can clip. |
| Support disappears after a driver update or re-pair | Recheck the endpoint in the APO device selector. |

Use **0 dB** to remove the app's added gain. To detach the APO entirely, uncheck **only that output** in its device selector and follow restart instructions. The app makes `config.txt.bluetooth-priority-before-gain.bak` before its first profile write. Restore a whole older profile only after checking for later edits by other tools.

## Official references

- [Equalizer APO installation and troubleshooting](https://sourceforge.net/p/equalizerapo/wiki/Documentation/)
- [APO-XT setup and configuration locations](https://github.com/ripDZL/EqualizerAPO-XT/blob/main/Wiki/github-wiki/Documentation.md)
- [APO-XT releases and installer selection](https://github.com/ripDZL/EqualizerAPO-XT/releases/latest)
- [APO-XT configuration reference](https://github.com/ripDZL/EqualizerAPO-XT/blob/main/Wiki/github-wiki/Configuration-reference.md)

App instructions reviewed for Bluetooth Priority **1.1.22**. External installers can change.
