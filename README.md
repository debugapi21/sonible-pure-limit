<h1 align="center">Sonible Pure Limit - AI-Assisted Limiter Plugin for Windows 10/11</h1>

<p align="center"><i>Sonible Pure Limit is an audio limiter plugin from Sonible that uses genre-based profiles and intelligent loudness targeting to shape the final stage of a mix. It is aimed at music producers, mixing engineers, and anyone mastering tracks who wants a fast, controlled ceiling without endless manual tweaking.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Sonible Pure Limit on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://debugapi21.github.io/sonible-pure-limit/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Sonible Pure Limit

Sonible Pure Limit is a limiter plugin, made by the Austrian audio software company Sonible, that automatically suggests limiting settings based on the style of music you feed it. Where most limiters ask you to dial in thresholds, release times, and ceilings by ear, Pure Limit starts from a genre profile and a loudness target, then adjusts the limiting behavior to match. That profile-driven starting point is what separates it from the general-purpose limiters bundled with most DAWs.

The plugin was built for people finishing tracks at home or in small studios, where the last processing stage often gets rushed. On Windows 10 and 11 it runs inside any VST3 or AAX host, sitting at the end of a master chain after EQ and compression. It works on individual busses or on the full mix, and it reports true peak and stereo information so you can see what your export will actually look like before you commit to it.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any DirectX 10 capable display adapter | Dedicated GPU, online connection for license activation |
| Storage | 200 MB free disk space | 500 MB free disk space |
| Host | VST3 or AAX compatible DAW | 64-bit DAW with sidechain support |

## What It Does

* Reads the incoming audio and recommends a limiting profile based on the detected genre.
* Targets a chosen loudness level in LUFS and adjusts gain reduction to approach it.
* Caps output at a user-set true peak ceiling to prevent inter-sample clipping.
* Displays stereo width and correlation meters alongside gain reduction.
* Applies lookahead limiting to catch transients before they overshoot.
* Saves and recalls profiles per project through the plugin's preset system.
* Reports before-and-after loudness so you can compare the processed signal to the source.

## Why It's Useful

If you have ever bounced a track, played it on a phone speaker, and heard it distort in a way your DAW meters never warned you about, true peak limiting is the fix. Pure Limit checks the reconstructed waveform rather than just the sample values, so the ceiling you set is the ceiling that survives the MP3 or streaming encode.

Genre profiles save time when you are working on something unfamiliar. Rather than guessing a release time for a drum and bass track or a ballad, you pick the closest profile and let the limiter begin near a sensible place. You still make the final call, but you start from somewhere reasonable instead of from a blank plugin.

The loudness targeting matters when you deliver to streaming platforms that normalize playback. You can aim for a specific integrated loudness figure and see how far the limiter has to push to reach it, which makes it obvious when a mix is asking for more limiting than it should.

## Getting Started

1. Run the Sonible installer and let it place the VST3 and AAX files in the default plugin folders.
2. Open your DAW and rescan or refresh its plugin list so Pure Limit appears under Sonible.
3. Insert Pure Limit on your master bus as the last plugin in the chain.
4. Open the plugin, press the profile button, and pick the genre that best matches the track.
5. Set your target loudness in LUFS and your true peak ceiling, then play the loudest section of the song.
6. Watch the gain reduction meter and confirm the output peak stays under your ceiling before exporting.

## Common Tasks

**Set a streaming-safe master.** Insert Pure Limit on the master, choose the Pop or Universal profile, set the ceiling to -1.0 dBTP, and target around -14 LUFS. Play the chorus and check that gain reduction stays modest and the true peak meter never crosses the ceiling.

**Limit a drum bus before the mixdown.** Place Pure Limit on the drum bus instead of the master, pick a profile that suits the genre, and set a ceiling a few dB above where you want the final mix to land. This tames transient spikes early so the master limiter has less work to do.

**Compare loudness before and after.** Load a reference track on a muted bus, route it through a second instance of Pure Limit, and read the integrated loudness display on both. Adjust your target until your track sits in the same range as the reference.

**Recover a mix that clips on export.** If your DAW's export shows overs, set the true peak ceiling in Pure Limit to -1.0 dBTP and re-render. The lookahead stage catches peaks the sample meter missed, and the output should now pass through encoders cleanly.

## FAQ

### Does Pure Limit work as a standalone application?

No, it is a plugin and needs a VST3 or AAX host such as Ableton Live, Cubase, Studio One, Reaper, or Pro Tools to run. There is no separate standalone window for loading audio files directly.

### Can I use Pure Limit on individual tracks instead of the master bus?

Yes, it can be inserted anywhere in the signal chain. Producers often use it on drum busses or synth groups to control peaks before the final master stage.

### What loudness targets does the plugin support?

You can type a custom LUFS value or pick from common targets used by streaming services. The plugin then shows how much limiting is needed to approach that figure.

### Does Pure Limit require an internet connection?

You need a connection once to activate the license. After activation, the plugin runs offline, though periodic revalidation may be required by Sonible's licensing system.

## Notes

Sonible Pure Limit is a commercial plugin developed by Sonible GmbH. Windows, VST3, AAX, and Pro Tools are trademarks of their respective owners. Feature availability and licensing terms are set by Sonible and may change between versions.