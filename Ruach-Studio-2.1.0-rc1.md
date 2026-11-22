# Ruach Studio 2.1.0-rc1: the Section editor, the Narrator in three columns, versions everywhere

*Released on 21 November 2026 as a release candidate · [the pre-release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0-rc1) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) · [the visiting card](https://ruachstudio.art) · [the announcement](https://github.com/igrbible/Ruach_Studio/discussions/16)*

Since 2.0.9 the Studio has taken close to eighty numbered changes (HERESY 2856 to 2933), with the fixes of 2.0.10 among them. This is the first candidate for 2.1.0: what is in it works and was checked, and the last polish comes with 2.1.0 itself. Pinokio's Update and a `git pull` of main bring it now; the Studio's own updater offers it when you tick «release candidates too» in Engine → Updates. 2.0.10 stays the latest release until 2.1.0.

Here is the walk through it, room by room. The full list is in [CHANGELOG.md](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md), and each change, with what was measured, in `heresy/docs/HERESY.md`.

## The Musician: a take as a strip of its sections

Until now, changing one part of a song meant a new take of the whole song, or a chain of edits one after another, each waiting for the last. The **Section editor** (*Edit › Section editor…* in a take's menu) opens the take as a strip of its sections over the whole room. Click a section and queue one edit for it: replace it, re-sing one line, sing it once more, insert an interlude or a copy of one of the score's parts after it, repeat it, remove it, re-sing from it to the end, or extend. When the queue says what you want, *Assemble the take* sings it as one new take, a child of the source, and the source stays exactly as it was.

A take with no score of its own, sung Direct or brought in from outside, gets one written from its sound first, so the editor works on it too. The new take goes into the player when it lands.

**Follow my sections is off by default now.** In 2.0.10 it was on. It makes the engine follow your lyrics section by section, which keeps a short song's shape, and it is costly on a long one. It now sits under the planning modes, says what it does and what it costs, and its line tells how long a plan your lyrics would make. Past 4:00 Generate asks first, with the numbers measured. An `[Interlude]` with words in it stays an interlude.

**The song lives in the Writer** from its first save. Ctrl+S and every Generate of a titled song keep the lyrics in their own Writer document, and each changed text becomes a version you can go back to.

**MIDI export is one window**: the score's MIDI at once, or MuScriptor on the mix or on each stem, on the take's own beats, with a track per instrument.

**Music cache in 8 bits** (Engine → Compute, off by default) roughly halves the cache's memory, for smaller cards.

## The Narrator: three columns and a director's line

The Narrator was a single column. It is three now: the text on the whole height, «At hand» beside it, and the voice and the engine on the right, with its readings listed on the right with reactions, the way the Musician lists takes. The lyrics editor's tools work in its text, and «[» offers the engine's tags and the voices.

You can read **the first 2, 3 or 5 minutes** of a text to hear whether the voice and the pace are right before the whole book, and **up to four versions at once**, each with its own seed.

**A director's line for Drama 3.** ✨ lets the Writer's model read the whole text and write one line on how to read it. You edit the line, and Drama hears it before every piece. Top-p sits beside the temperature.

**Your own voice** can be renamed, its clip cleaned, and given a male or female profile. **Every reading is kept** in the Writer with its versions.

## The Library and the workspaces

**Workspace emoji**: each workspace and section can carry an emoji, shown in an even column of the tree. A chooser sorts the tree A to Z or by size, and can show the archived or hide the frozen and the empty. Names that began with an emoji have it moved into the new field once, on the first start.

**History of plays and downloads**: Ctrl+H and Ctrl+J, or ☰. Thirty days of plays and ninety of downloads, so the take you played last Tuesday can be found again.

Cards are lower and tidier; a card's workspaces open in one click; play-on starts from 0:00 in the list's own order; there is one play button style everywhere, and ✕ at the top right of every dialog. Deleting a take now frees all of its files: the Narrator's pieces, the Artist's pictures drawn for it, its marks.

## The DAW and the Trainer

The DAW plays «Live» in the browser, or «Forge», rendered by the Studio from the playhead. A lane can be a spectrogram, and detached windows follow your screens.

The Trainer's cards and clock say a run as it is: both towers' learning rates, the phase's epochs, and a clock taken from the recent steps with their evaluations, not from the whole run's average.

## Windows, driven for hours

2.0.9 brought the Studio to Windows as a beta. A user then met `module 'os' has no attribute 'statvfs'` in the Weights panel (issue #15), a thing no one had seen because no one had driven the Windows build the way a user does. That should not happen twice. So before this candidate we drove the Windows build on a clean Windows 11 machine with no graphics card for about four hours, round after round. Each round ran on a zip built by GitHub from the release tree, never on a folder patched by hand: install it, open every room, sing a song on the processor, ask every one of the lab's addresses, read every log, fix what was found, build again.

The first three rounds found what a Windows user would have met in the first ten minutes:

- **The first start's install window stood empty and closed at once**, so its question about the models was never answered. It now shows every step and takes your answer, and an install stopped before its end goes on at the next start.
- **With no NVIDIA card** the Painter's sizes, the Narrator's cards and its voices on the processor erred instead of answering, and the updater pointed to a Linux service. They answer now, and the updater points to the tray's *Check for updates*.
- **The models' 4 GB download ran for minutes without a sign of life.** The install window now says how far it came: «1.3 GB of 2.6 GB (50%)».
- **The Trainer sent you to bash scripts.** It now says that training runs on Linux for now, because each run is a systemd unit of its own.
- **The install brought fewer packages than on Linux**, so the LoRA's measure and the score's MIDI could not run. It brings the same now, and a new version unpacked over an older folder brings its packages up to date before the Studio starts.

The fourth round found nothing: an update unpacked over the old folder asked by the version's name and came up; a clean install brought its models; and the lab's 182 addresses, asked one by one, answered without a single server error.

The Weights panel and the system bar work natively too (issue #15): downloads run through Git for Windows' own bash, never WSL's, and without it the panel says what to install. **RuachStudio.exe** starts the Studio with no console windows, keeps the lab and the engine running, and makes a tester's report on your Desktop that you send yourself.

Windows and the Mac are still a beta: not every room is there yet, and nothing is signed. But the rooms that are there were walked through, not assumed.

## Pinokio takes your answer

Pinokio runs a script's step as an automation unless the step asks for the keyboard, so every question our scripts asked in its terminal, «Download …? [Y/n]» among them, went unanswered. Install, Update and More models now open their terminal to the keyboard. Thanks to @arkinou for the report.

## Known limits

- A long song can end before its planned Outro. On the 3B models two plans past 5 minutes, followed section by section, stopped 44 and 57 seconds before their plan's end with the Outro unsung. «Follow my sections» asks before a plan past 4:00; for a long song, split the lyrics or extend the take.
- AppImageUpdate follows the latest release (2.0.10), not candidates; update an rc AppImage by downloading the next one.
- Linux needs an NVIDIA card with the driver 570 or newer for full speed; an Intel Arc runs the engine as a beta.

## Try it

- Open a take in the Section editor, replace its bridge, insert an interlude after it, and assemble them as one take.
- Read the first 3 minutes of a text in the Narrator, then four versions of a paragraph at once.
- Give your workspaces emoji and sort the tree by size.
- Export a take's MIDI per stem and open it in your DAW.
- On Windows: open the Weights panel and tell us what it says.

Downloads, sums and install steps for Linux, Windows 11 and macOS are on [the pre-release page](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0-rc1).

## Thanks

To uboneh-lab for issue #15, found and worked around by hand before we knew; to cynic2012 for issue #13; to @arkinou on Pinokio; to Timon (timoncool) for yue2.cpp's fixes and the Windows build recipe; to m-a-p for YuE2, ServeurpersoCom for yue2.cpp and ggml-org for ggml; to Fish Audio for Drama 3 (Built with Fish Audio) and to Boson AI for Higgs TTS 3 (Built with Higgs TTS 3 licensed from Boson AI USA, Inc.).

Questions and findings about this candidate are welcome in [its announcement](https://github.com/igrbible/Ruach_Studio/discussions/16), in [Discussions](https://github.com/igrbible/Ruach_Studio/discussions) and in [Issues](https://github.com/igrbible/Ruach_Studio/issues).
