<h1 align="center">Goodhertz Lossy - Codec Artifact Simulator on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Goodhertz Lossy - audio degradation plugin, codec artifacts, bitrate control, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Goodhertz Lossy on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get Started on Windows</h2>

<p align="center">
  <a href="https://buildlightmoon.github.io/goodhertz-lossy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Goodhertz Lossy

Goodhertz Lossy is a Windows audio plugin from Goodhertz that simulates the artifacts of lossy audio codecs, letting mastering engineers control how much degradation, bandwidth reduction, and codec character a mix or master exhibits.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 8 GB | 16 GB |
| GPU | Not required | Not required |
| Storage | 300 MB free | 1 GB free SSD |
| Plugin host | VST3 or AAX-capable DAW | 64-bit VST3 host with offline rendering |

## Recipes

### Recipe 1: Audition codec degradation on a finished master

Hear how a completed master degrades before committing to the effect.

1. Insert Lossy on the master bus as the last plugin in the chain.
2. Set the codec mode to the target format family, such as MP3 or streaming-style settings.
3. Lower the bitrate dial and sweep it slowly across the range while playing back the loudest section.
4. A/B the bypass button to compare against the clean master.

**Gotcha:** Plugin delay compensation can shift the comparison, so rely on the A/B button inside Lossy rather than the host bypass when judging artifacts.

### Recipe 2: Dial in a subtle streaming-style character

Add a hint of lossy texture without making the track obviously degraded.

1. Choose a high bitrate setting so only the top end and stereo image are affected.
2. Reduce the bandwidth control until the air band just starts to soften.
3. Increase the artifact or noise element by a small amount, listening on headphones.
4. Print a short section through Lossy and compare it to the dry render.
​
**Gotcha:** Small bitrate moves are audible only after rendering, so verify subtle settings on a printed file instead of the live monitor path.

### Recipe 3: Automate the degradation amount across a section

Create a build where the sound gets progressively more codec-like.

1. Enable host automation for the bitrate and degradation parameters.
2. Draw an automation curve that starts at the highest bitrate and ends at the lowest over the target bars.
3. Set the automation mode to read or latch depending on your DAW.
4. Play the section back and trim the curve points where the artifacts jump oddly.

**Gotcha:** Stepped automation on the bitrate control can cause zipper noise, so use smooth curve interpolation in the DAW.

### Recipe 4: Match the character of a reference MP3 by ear

Approximate the degradation heard in a reference lossy file.

1. Import the reference MP3 into the project on a muted track and loop a short section.
2. Insert Lossy on your own track and pick the matching codec mode.
3. Sweep the bitrate dial until the cymbal and vocal sibilance character matches the reference.
4. Fine-tune the bandwidth control to align the top-end rolloff.

**Gotcha:** The reference file has already lost information, so matching it will never be exact; aim for the same perceived character, not a null test.

### Recipe 5: Use Lossy as a sound design texture

Turn Lossy into a creative distortion for drums or synths rather than a corrective tool.

1. Insert Lossy on a bus or individual track, not the master.
2. Drop the bitrate to its lowest values and push the degradation control up.
3. Blend the wet signal carefully, or automate the bitrate for movement.
4. Resample or print the result to lock the artifact in place.

**Gotcha:** The lowest bitrate settings can produce loud unpredictable high-frequency content, so insert a limiter after Lossy before printing.

### Recipe 6: Print a degraded version without altering the session

Export a deliberate codec-flavoured bounce while keeping your session clean.
​
1. Duplicate the track or bus you want to degrade and insert Lossy on the copy.
2. Set the codec mode and bitrate for the final character you want.
3. Select the region and use the DAW's offline render or freeze function on that track.
4. Bypass or remove Lossy from the copy and keep the printed file.

**Gotcha:** Offline render may oversample differently than real-time playback, so re-check the printed file on the same monitor path you mixed on.

## FAQ

### Does Lossy add latency that affects mixing?

Lossy reports its processing latency to the host for plugin delay compensation, so parallel paths and the master bus stay aligned automatically in compliant DAWs.

### Can Lossy recreate a specific codec like MP3 or AAC exactly?

No. It models the perceptual artifacts of lossy codecs and their audible character; it is not a bit-exact encoder or decoder for any named format.

### Does Lossy work as an offline render effect in a DAW?

Yes. It renders offline like any other plugin, and offline bounces are the best way to audition subtle bitrate and bandwidth changes.

### What parameter should I automate for a slow degradation build?

Automate the bitrate dial with a smooth curve; combine it with the degradation or bandwidth control for a more gradual transition.

## Notes
​
Goodhertz Lossy is a product of Goodhertz, Inc. All trademarks and product names referenced belong to their respective owners. Feature availability and plugin formats depend on the installed version and host application.

<!-- m:d471c592d7 -->

