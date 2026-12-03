<h1 align="center">Slate Trigger 2 - Drum Replacement Plugin for Windows 10/11</h1>

<p align="center"><i>Slate Trigger 2 is a drum replacement and sample triggering plugin from Slate Digital. Producers and mix engineers use it to blend recorded drum tracks with sampled hits, fix inconsistent kick and snare recordings, and recall complete drum setups instantly between sessions.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Slate Trigger 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://szymanskisharon197.github.io/slate-trigger-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Slate Trigger 2

Slate Trigger 2 is a drum replacement plugin that listens to an incoming audio track and fires a chosen sample whenever the signal crosses a threshold. It belongs to the same family as Steven Slate Drums and similar replacement tools, but it is built for inserting directly into a mix session rather than for arranging full kits from scratch. Where most plugins force you to commit a rendered track, Trigger 2 stays live and adjustable, so you can revisit sample choice and dynamics at any point in the mix.

The plugin was designed for studio work: cleaning up sloppy kick patterns, layering a snare with a brighter sample, or replacing a tom that was recorded with a blown head. On Windows it runs inside a DAW as a VST, VST3, or AAX plugin, sitting on the same insert chain as your EQ and compressor. It stores presets alongside the session, so a drum setup you tune on one song can be loaded on the next one from the same project folder.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | No dedicated GPU required; internet for activation | Internet connection for license verification |
| Storage | 2 GB for plugin and sample library | 8 GB free on an SSD for larger custom libraries |
| Host | VST3 or AAX 64-bit compatible DAW | Recent version of a major DAW with VST3 support |

## What It Does

* Detects drum hits in an incoming audio track by threshold and transient sensitivity.
* Fires a chosen sample on each detected hit, replacing or layering the original drum sound.
* Blends up to four samples per instrument slot with independent level and tuning control.
* Adjusts velocity response so soft and hard hits map to different sample layers.
* Recalls the full drum setup, including sample choices and mixer settings, from a saved preset.
* Outputs a clean triggered track alongside the original for parallel blending in the host.
* Syncs sample triggering to the host transport so playback and offline bounce stay aligned.

## Why It's Useful

A recorded kick drum that drifts in timing and tone is one of the most common problems in a home studio mix. Editing every hit by hand takes hours, and a gate or compressor only reshapes the sound you already have. Slate Trigger 2 listens to the track, finds each hit, and drops in a consistent sample, which turns a wobbly performance into something you can build a mix around.

Layering is the other reason people keep it loaded. A snare that sounds thin on its own often just needs a second body underneath it. Trigger 2 lets you stack samples and blend them against the original so the character of the recorded kit survives, which is hard to do with a simple sample player and a volume fader.

Preset recall matters more than it sounds. Drum replacement decisions are easy to lose between sessions, and rebuilding a chain from memory wastes time. Because Trigger 2 saves the whole setup with the session, you can reopen a project weeks later and hear exactly the kit you left, then apply the same preset to the next song in the same album.

## Getting Started

1. Download the Slate Trigger 2 installer and run it, then complete license activation with your Slate account when prompted.
2. Launch your DAW, add a new insert on the drum track you want to process, and choose Slate Trigger 2 from the VST3 or AAX list.
3. In the plugin, pick a sample from the built-in library for the instrument you are replacing, such as a kick or snare.
4. Raise the sensitivity slider until the hit indicator flashes on each drum strike and stops flashing on bleed.
5. Set the mix control so the triggered sample blends with the original track rather than replacing it outright.
6. Play the section back and confirm the triggered hits sit in time; nudge the sample offset if any hits land late.

## Common Tasks

**Replace a kick drum in a full mix.** Insert Trigger 2 on the kick track, choose a kick sample, and set sensitivity just above the bleed floor. Lower the original mix fader slightly so the new sample carries the low end.

**Layer a snare with a brighter sample.** Load a snare sample in a second slot, set its level low, and solo the snare track to hear the blend. Adjust tuning until the layered sample sits in the same key as the kit.

**Save a drum setup for the next song.** Dial in the samples and levels you want, then save them as a preset from the preset menu. Load that preset on the next project's drum tracks to start from the same sound.

**Fix timing on a sloppy tom fill.** Raise the sensitivity until every tom hit triggers, then use the sample offset control to align the replacement with the grid. Bounce or freeze the track once the timing is right.

## FAQ

### Does Slate Trigger 2 work as a VST3 plugin in Reaper?
Yes. Trigger 2 installs as VST3 and AAX, and Reaper's VST3 scanner will pick it up after a plugin rescan. Add it as an insert on the drum track the same way you would any other virtual instrument.

### Can I use my own samples instead of the built-in library?
You can load your own WAV samples into Trigger 2's sample slots and save them as part of a preset. The built-in library is a starting point, not a requirement.

### How do I reduce false triggers from cymbal bleed?
Lower the sensitivity slider until the hit indicator stops firing on bleed, and use the instrument filter to focus on the frequency range of the drum you are replacing. A high-pass filter before the plugin in your DAW also helps.

### Does Slate Trigger 2 add latency during recording?
Trigger 2 reports its latency to the host, and most DAWs compensate automatically. If timing feels off while tracking, check that plugin delay compensation is enabled in your DAW's playback settings.

## Notes

Slate Trigger 2 is a commercial plugin developed by Slate Digital. Windows, VST, VST3, AAX, and DAW names are trademarks of their respective owners. Sample library contents and licensing terms are set by Slate Digital and may change between versions.