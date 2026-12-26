# Ruach Studio 2.2.2: old songs brought back, the score changed by your words, a whole song in the Trainer

*Released on 25 December 2026 · [the release and its downloads](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.2.2) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md)*

**Old songs brought back, the score changed by your words, and a whole song in the Trainer.** Name an old Studio's folder and its songs come here with their workspaces, ratings and notes; choose some bars of a score, say what should happen there and hear the versions before you keep one; the Trainer takes seven minutes of song on YuE2-RS-FTW-4.6B at a peak of 14.9 GB of the card where it took 21.3. Two things ship as **experiments**: *New arrangement*, your song in another style under its own voice, and *Send to VirtualDJ*, off by default.

## What is new

### Making and changing a song

- **Change the score by words.** Choose some bars, with the mouse, by a section or by a time, and say what should happen there: an instrumental break, a prelude, a run, a build-up, richer chords. The Writer's model writes only those bars, and the Studio checks every answer and lets no broken one in. You hear the versions beside the old bars before you choose, and one step puts the old score back. It is at the Musician's score, in the Writing Room and on a take's score. The description of YuE2's ABC dialect for the model leans on [timoncool's YuE2-Studio](https://github.com/timoncool/YuE2-Studio) (MIT), with thanks.
- **New arrangement (experimental)**, a card in Setup → Plan: a take or a recording of yours is played in another style over its own chords and sections, then the song's own voice is laid over it as a new take with both stems. **Voice of a song… (experimental)** in the Refiner's DAW lays the voice of another song of the Library as a lane over the music open there. Both work, and both can go wrong: listen to the result before you keep it, and tell us in [#49](https://github.com/igrbible/Ruach_Studio/discussions/49) where they do. After the idea and the draft of Fixou, [fixou5576](https://github.com/fixou5576).
- **Sing again when words are lost**, off by default (Engine → Defaults → Playback): Whisper listens to each new song with lyrics, and when two lines or more were not heard the song is sung once more with the same score and settings and new seeds. Both takes stay, and the page says which holds more of the words. The idea is from leeQzz's fork.
- **The Key list** says in words when it cannot give a key of the other mode, and New song no longer keeps the last song's key ([#53](https://github.com/igrbible/Ruach_Studio/discussions/53)).
- **Mended**: *Over my backing* reads a stem again, and a backing whose guide vocal was split off; a score with a key change after its last note is no longer refused by Instrumental and All modes (found by Fixou); a chip under the Writer's STYLE puts its word into the Writer's STYLE (seen in Fixou's [pull request](https://github.com/igrbible/Ruach_Studio/pull/55)).

### Words, timing and notes

- **Karaoke, the lyrics' timing and *Sung to the end?* read Chinese and Japanese.** A line written without spaces was taken for one word, so every time was a guess. Timings kept earlier are aligned again when you ask.
- **The piano roll** lays the lyrics on the notes by real syllables: *größer*, *être*, *città* are two, an English *you*, *love* or *day* is one.

### Your library

- **Bring songs back from a folder.** After a reinstall, or from an old disk, name the old Studio's folder, or only its `outputs`: its songs are copied here with their workspaces, ratings, notes, playlist and albums, and, on ticks of their own, the Writer's texts, the pictures, the Narrator's voices, the adapters and the instrument banks. The Studio looks first and says what it found and whether there is room. The old folder is never changed, and what you have here wins. In the Librarian's column and in Engine → Folders and Security ([#52](https://github.com/igrbible/Ruach_Studio/discussions/52), [#53](https://github.com/igrbible/Ruach_Studio/discussions/53)).
- **A take's own frame** calls its buttons as its right-click menu does: *Make again* there is *Regenerate* now, and a long name takes a second line instead of being cut ([#48](https://github.com/igrbible/Ruach_Studio/discussions/48)).
- **Windows: what the Refiner made from a take opens again.** Stems, De-Buzz, Remaster, Upscale and the DAW and REAPER projects play, compare and download, where every such file answered «no such file». Found, explained and fixed by [FartyPants](https://github.com/FartyPants) ([#54](https://github.com/igrbible/Ruach_Studio/issues/54)).
- **Send to VirtualDJ (experimental, off by default)**, switched on in Engine → Defaults: a take goes to deck A and the original it was made from to deck B, or two checked takes in the order you checked them. The files are exported to a folder VirtualDJ can read, on this computer or another, and playback is never started. After the idea and the prototype of Fixou ([#43](https://github.com/igrbible/Ruach_Studio/discussions/43), [#44](https://github.com/igrbible/Ruach_Studio/pull/44)).

### Training your own adapter

- **A whole song in far less of the card**: seven minutes on YuE2-RS-FTW-4.6B peak at 14.9 GB where they took 21.3, the 3B and its merges take about 4 GB less by the same count, and what is learnt is the same to the bit. Loading the base takes about 10 GB of the computer's memory where the 4.6B took 27.
- **No song left out in silence**: of a song that still does not fit, the music half hears the first part, as much as fits, and the run's log names it. Before a run starts the Studio says whether the set's longest song fits whole. An adapter made on another model's depth is refused, where it was taken in part without a word.

### AMD, Intel and other cards through Vulkan (beta)

- **The sound decoder stays on the card.** Its most exact products ran on the processor, with the sound copied off the card and back. Measured on an Intel Arc Pro B50, a 40 s song's decode went from 175.7 s to 3.5 s. We have not tried it on an AMD card. **If you have one, please tell us how it does in [#19](https://github.com/igrbible/Ruach_Studio/issues/19)**: the card, the driver, and how long a song took. The engine is `engine\vulkan` in the Windows zip and `./build.sh --vulkan` on Linux. That there was this much to gain was shown by [pull request 28 of khromov/yue2-web](https://github.com/khromov/yue2-web/pull/28).

### Smaller things

- The Videographer without a hero draws every shot from its words; narrow windows keep the Writer's document, the Artist's form and the Librarian's buttons whole; a WAV longer than 93 minutes in 32-bit float is written whole (after a fix in [yue2.cpp](https://github.com/ServeurpersoCom/yue2.cpp)); the Trainer's stereo guard finds its base by itself for an adapter on YuE2-RS-FTW-4.6B.
- The Guide says what the Studio does today: a hundred places checked against the code, in all thirteen languages. Everything is in [CHANGELOG.md](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md).

## Install or update

- **An installed Studio** says itself that 2.2.2 is out and updates in place.
- **Linux, from git**: Engine → Updates offers 2.2.2 and builds the engine again; by hand, `git pull` (or `git fetch --tags && git checkout v2.2.2`), then `./build.sh`.
- **Linux, the AppImage**: download `RuachStudio-2.2.2-core-x86_64.AppImage` with its `.sha256`, `sha256sum -c` it, `chmod +x` it and start it in place of the old one; your models, songs and settings stay where they are.
- **Windows 11 (beta)**: download `RuachStudio-2.2.2-windows-x64-beta.zip` and its `.sha256` (or `SHA256SUMS.txt`), check the sum (`certutil -hashfile FILE SHA256`), unblock it (right-click, Properties, Unblock), unpack it over your 2.2.1 folder or into a new one, and start `RuachStudio.exe`. These are the very bytes of our Windows 11 soak: an update over 2.2.1 and a clean install into a folder with a space and Cyrillic in its name, every room, every one of the lab's GET routes, songs brought back from a folder with Cyrillic and Hebrew names and a path of 363 letters, the Refiner's files played again, the tester's report, and a song on the processor.
- **macOS on Apple Silicon (beta)**: `RuachStudio-2.2.2-macos-arm64-beta.zip` with its `.sha256`, for macOS 13.3 and later. If a song sounds like noise on your Mac, tell us in [#41](https://github.com/igrbible/Ruach_Studio/issues/41).

## Known limits

- **New arrangement and Voice of a song… are experimental.** The model keeps the chords but not the clock: it drifts by seconds, and now and then it drops or adds a few bars. The voice follows the new music beat by beat, and the bars that did not match are named; where too much is missing, play it again with another music seed.
- **Send to VirtualDJ is experimental** and not yet tried on a live VirtualDJ. VirtualDJ sends no answer, so the page can say that the commands went out, never that a deck has loaded.
- The Vulkan engine is a beta, not yet tried on an AMD card. The AppImage does not carry it: there a card other than NVIDIA's leaves the song to the processor.
- On the processor the default sampler, Heun at 64 steps, takes its time. For speed on a CPU, choose *Multistep · AB2* under the Musician's *Sampling and Denoising → Solver*.
- The 256 chain needs an NVIDIA card; the Trainer runs on Linux only.
- Licences: the code is AGPL-3.0 with additional terms; the YuE2-RS-FTW-4.6B weights are CC BY-NC-SA 4.0, the RS x3 decoders and the 256 chain CC BY-NC 4.0 (non-commercial). A creator acting on their own may publish and sell the songs they make (README › Commercial use).

## Downloads

- The source tarball `Ruach_Studio-2.2.2.tar.gz` with its `.sha256`, and the tag `v2.2.2`.
- `RuachStudio-2.2.2-core-x86_64.AppImage` with its `.sha256` and `.zsync`.
- `RuachStudio-2.2.2-windows-x64-beta.zip` and `RuachStudio-2.2.2-macos-arm64-beta.zip`, each with its `.sha256`, and `SHA256SUMS.txt`.
