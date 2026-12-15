<h1 align="center">Xln Audio Addictive Keys - Virtual Keyboard Instrument for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2ea44f?style=flat" alt="Release 2026"></p>

<p align="center"><i>Xln Audio Addictive Keys - virtual piano plugin, electric piano VST, upright bass instrument, studio mic setups</i></p>

<p align="center"><img src="./assets/cover.png" alt="Xln Audio Addictive Keys on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://riverkernelrepo6734.github.io/xln-audio-addictive-keys/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-model mic blend lock in the Studio setup panel so the close and room pairings stay fixed when switching presets.
* Fixed a crash when reopening a saved project that referenced a removed room mic position in the Upright Bass model.
* Improved sample streaming so large acoustic piano patches load about 30 percent faster from an SSD library drive.
* Removed the legacy 32-bit VST2 build from the installer; only 64-bit VST3 and standalone targets ship now.
* Changed the effects rack bypass state to persist with each preset instead of resetting to active on load.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Mic blend lock, faster patch loading, VST3 only |
| 2026.1 | 2026-01-08 | Reworked tone panel, new upright bass presets |
| 2025.4 | 2025-10-21 | Room mic swell control, velocity curve editor |
| 2025.3 | 2025-07-15 | Preset browser search fix, MIDI learn stability |
| 2025.2 | 2025-04-03 | Electric piano model updates, CPU tuning |

## Core features

* Acoustic piano, electric piano and upright bass models, each with its own sample library.
* Studio and live room mic setups with adjustable close and room mic balance.
* Tone controls covering brightness, body and sustain per instrument model.
* Built-in effects rack with reverb, chorus, tremolo and amp-style saturation.
* Standalone application plus VST3 plugin target for use inside a DAW.
* MIDI learn mapping for tone and effect parameters on any controller.
* Preset browser with categories by model, mic setup and effect state.
​
## Migration from previous versions

Version 2026.2 drops the 32-bit VST2 target, so any project that loads the old VST2 plugin will open silent until the track is re-pointed at the VST3 plugin. Preset files keep the same `.akp` format and load unchanged, but the old standalone settings file is no longer read, so custom MIDI mappings need to be re-created in the new settings panel.

Before upgrading, open the standalone app and export your current MIDI mapping and any edited presets to a backup folder outside the install directory. Run the 2026.2 installer, then in the standalone app use File and Import Presets to bring the `.akp` files back in, and re-assign MIDI learn controls in Preferences. In your DAW, replace the VST2 instance on each track with the VST3 version and load the matching preset.

## FAQ

### Why does my old project show a missing plugin after updating?
​
The installer no longer writes the 32-bit VST2 DLL, so hosts that scan only VST2 report the instance as missing. Add the VST3 folder to your plugin paths and rebuild the track with the VST3 version.

### Can I keep the previous version installed alongside 2026.2?

Yes, the VST3 plugin uses a versioned folder, so the older install stays available until you remove it manually. Do not run two standalone applications at the same time, since they share the same preset directory.

### Where are my custom presets and MIDI mappings stored?

Presets live in the user documents folder under Addictive Keys, and MIDI mappings are kept in the standalone settings file in the same tree. Both survive an upgrade unless you remove that folder by hand.

### Does the upright bass model need its own sample download?

It does. The upright bass library is a separate package fetched through the standalone app on first use, while the acoustic and electric piano libraries install with the main installer.

## Notes

Addictive Keys is a product of Xln Audio. Windows is a trademark of Microsoft Corporation. Product names and logos referenced here belong to their respective owners. Feature availability can differ between the standalone application and the VST3 plugin target.

<!-- m:8bb89a85ef -->

