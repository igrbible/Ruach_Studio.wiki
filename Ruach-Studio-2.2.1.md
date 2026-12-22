# Ruach Studio 2.2.1: an equalized version of every take, designed words on the film

*Released on 20 December 2026 · [the release and its downloads](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.1) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) · [the visiting card](https://ruachstudio.art)*

2.2.1 follows 2.2.0 by six days. It adds two things you can hear and see, and a good deal you will only notice because it no longer goes wrong. The model and the decoder are those of 2.2.0: YuE2-RS-FTW-4.6B v2 and the 256 chain.

## Auto-EQ: version B of every take

Turn on **Auto-EQ on denoise** under the Style, and each new take gets a second version under the same card. Version A is the take as it always was, and nothing touches it. Version B is a copy played through one of the equalizer's presets. The card's EQ button switches between them at the same second, so you compare by ear.

The Studio picks the preset by your Style, tag by tag from the first. The first genre it knows decides; with no genre, the first instrument; with neither, *Tame sand*. So `christian rock` goes to Rock and `jazz ballad` to Jazz. The button beside the switch shows the choice and its curve, and lets you set one preset for every song instead.

- It is **off until you turn it on**.
- For a take you already have: its menu → **EQ Transformation Preview…**. Listen, and keep the one you like as B.
- The Refiner has an **Equalizer** step with the same presets.
- In the API it is `auto_eq`.

We checked the automatic choice by ear on eight styles: seven were right.

## The Videographer: words with a design

The title card, the sung line, the lower third, the section's marker and the end card now come in five designed looks. You choose them over your clip's own picture, and a new plan starts with **Poster**.

- The word being sung lights up at its own time. A line whose words were not timed is shown whole.
- Hebrew lines run right to left.
- A plan cut again keeps its title, author, verse, credits and fonts.

## A Studio that stays up

- **A full graphics card** no longer ends the Studio. Idle models leave the card and the load is tried again. If there is still no room, that one song fails with its reason and the queue goes on.
- **A song too long for the engine's music cache**, or a request the engine refuses, fails its own job in the same way.
- **One take with unreadable files** no longer breaks the whole Library.
- **A file that fails to read is never overwritten with an empty one**, and on Windows a save tries again while the file is being read.
- **Likes and notes** survive a take deleted twice in one day, and the Writer keeps your words when a save is refused.

These came from three rounds of audit of the lab and the page. Every fix is listed in the [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md).

## Smaller things

- The Remaster's cassette colour keeps the song: it used to put out only its hiss.
- In a narrow window every room fills its height again.
- A tip leaves a button the page has just repainted.
- The README's Ring now measures the 4.6B v1 and v2 beside SUNO v6, Musicful V3, the stock YuE2-3B and our fine-tunes: 359 takes, one yardstick.

## The Mac package is back, as a beta

`RuachStudio-2.2.1-macos-arm64-beta.zip` is for Apple Silicon and macOS 13.3 or later. The white noise of [#41](https://github.com/igrbible/Ruach_Studio/issues/41) may have been a 24-bit WAV read as 16-bit rather than bad sound, so the engine now names a WAV's sample format in its log. If a song still sounds like noise on your Mac, please tell us there.

## Install or update

- **An installed Studio** says itself that 2.2.1 is out: Engine → Updates.
- **Linux, the AppImage**: download the new one and start it in place of the old. Your models, songs and settings stay where they are.
- **Linux, from git**: `git pull`, then `./build.sh`.
- **Windows 11 (beta)**: unpack the zip over your 2.2.0 folder or into a new one, and start `RuachStudio.exe`.

The sums and the full steps are on [the release page](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.1).

## Known limits

- **The Key list remembers the key of your previous song**, and *New song* does not reset it, so a new plan can be moved to a key you did not ask for ([#53](https://github.com/igrbible/Ruach_Studio/discussions/53)). Until it is fixed, set the list to *as written* when you start a new song. Moving a score also never turns minor into major: for that, name the key in the Style and plan again.
- On the processor the default sampler, Heun at 64 steps, is slow. For speed choose *Multistep · AB2* under the Musician's *Sampling and Denoising → Solver*.
- The 256 chain needs an NVIDIA card, and the Trainer runs on Linux only.

## If you come from an older version

This Wiki had no articles between 2.1.0-rc3 and 2.2.1. In short:

- **[2.2.0](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.0)**, 14 December: YuE2-RS-FTW-4.6B v2 as the default model, the 256 chain on NVIDIA cards, Heun at 64 steps ([more](https://github.com/igrbible/Ruach_Studio/discussions/46)).
- **[2.1.2](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.2)**, 7 December: your own LoRA trained on the 4.6B, and an equalizer in the player.
- **[2.1.1](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.1)**, 5 December: a fix for the RTX 50 series.
- **[2.1.0](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0)**, 3 December: the first Studio on a model of its own, YuE2-RS-FTW-4.6B v1, and a DAW with projects, MIDI lanes and the Refiner's chain ([more](https://github.com/igrbible/Ruach_Studio/discussions/25)).
