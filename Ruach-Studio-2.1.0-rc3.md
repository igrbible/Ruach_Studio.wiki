# Ruach Studio 2.1.0-rc3: Windows, natively, from any folder

*Released on 26 November 2026 as a release candidate · [the pre-release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0-rc3) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) · [the visiting card](https://ruachstudio.art) · [the announcement](https://github.com/igrbible/Ruach_Studio/discussions/18)*

2.1.0-rc3 is the third candidate for 2.1.0: rc2 with everything made in the two days since. A `git pull` of main brings it, as main is at 2.1.0-rc3; the Studio's own updater offers it when you ask for release candidates (Engine → Updates → «release candidates too»). The Windows and Mac packages and the Linux AppImage are on the [release page](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0-rc3). 2.0.10 stays the latest release until 2.1.0.

Most of this candidate is Windows. rc2's Windows rounds showed a Studio that still leaned on Linux in its corners: a room that needed ffmpeg and found none, a part of Engine → Models that wanted bash, a Cyrillic folder name or tag that stopped a job on a system whose code page is not UTF-8. Each was one of a class, so each class was closed whole: the package now brings its own FFmpeg and FluidSynth and builds every native program beside the engine, every model part fetches through Python, and every file, pipe and console of the Studio names UTF-8, with a guard that keeps the old code pages out. Every model the Studio runs was tried on a Windows machine with no card, and what that run found is fixed here.

Two choices came with it. The WSL2 package is gone: Windows runs natively from RuachStudio.exe, one way to keep working well instead of two to keep half working. And Pinokio is cut to a minimal Linux menu, unsupported: its Install and Start run the same scripts as a terminal, on Linux with an NVIDIA card. From 2.1.0 on the Studio installs from GitHub, and questions and bug reports are answered in [Issues](https://github.com/igrbible/Ruach_Studio/issues) only.

Beside Windows, the Refiner learned to play a stem through an amp: an Amp (NAM) step with ten captures by their authors under MIT and room for your own. The players draw the take in stereo, its pan in colour, and the compare window grew taller, with the live spectrum in its head.

**Windows, natively**

- **RuachStudio.exe knows the native zip alone**: the WSL2 package and its launcher mode are gone (its `.wsl` search, `--wsl`, `--stop`, `--uninstall`, the tray's «Uninstall…»); started outside the unpacked folder, the exe says so in words.
- **Its own programs**: FFmpeg 9.0.2 (ffmpeg and ffprobe, a pinned release build) and FluidSynth 2.5.7 come in `runtime\`, so the Remaster, the Videographer, the Reader, stems as FLAC, the Bank Builder and the Orchestra's SF2 instruments work without installing anything; an install made before gets them from Engine → Models.
- **The Writer, the style listener's GGUFs, the Narrator's Drama 3 and sound to MIDI**: llama-server, llama-mtmd-cli, audio.cpp's server and the MIDI transcriber are built for Windows beside the engine, for a card and for the processor; where one is missing, its room says so in words.
- **UTF-8 from any folder**: a Studio unpacked into a folder with spaces or Cyrillic (`C:\Users\Тестер Иванов\Downloads\Ruach Studio 2.1`) and songs in one (`D:\Музыка 2026\Мои треки`) work as anywhere else: every file, pipe and console of the Studio speaks UTF-8, never the system's code page, and every .exe of ours carries UTF-8 as its code page.
- **Every part of Engine → Models without bash**: the stems, Whisper, the upscale, the decoders and the rest come through a Python twin of the fetch script, at the same pins and through the same checks; a download cut short is no longer taken for a whole file, and a download's progress counts its own files.
- **What the Windows run of every model found**: the upscale runs (UniverSR's code where Engine → Models puts it, its packages with the install); stems asked before their models say so at once; where PyTorch runs on the processor, the stems, the upscale and a backing's split say «processor» and hold no card; a Narrator engine whose model, server or licence is missing is no longer reported ready.
- **The Studio's Pythons on Windows**: Engine → Models makes the Artist's, the Videographer's and Higgs TTS 3's own Python when you fetch them, with PyTorch for your card (or for the processor); Higgs and a missing Qwen painter point to Engine → Models and LoRAs, never to a bash script.
- **The tester's report names every program**: RuachStudio.exe's «Tester's report…» lists ffmpeg, ffprobe, FluidSynth and the programs beside the engine, each with its path and version, or why it does not start.
- **The Videographer's own font**: DejaVu Sans comes with the Studio, so the animatic's cards, the clip's titles and karaoke are drawn alike on Windows, macOS and Linux, Cyrillic, Greek and Hebrew included.
- **The model cards come with every install**: the licences and credits of the models the Studio runs on come into `models/misc/cards/` from the install on every system.

**The Refiner's Amp (NAM)**

- **A stem through an amp, a pedal or a rig**: the Amp (NAM) step plays a stem through a capture made with Neural Amp Modeler, beside Pianoteq: a lane of its own in the DAW or the stem's version, at the stem's loudness and length, a generic cab after a guitar amp head on Auto, dry/wet that keeps the stem's place.
- **Ten captures with the install**: guitar amps, a bass amp, a pedal and a rig, each by its author under MIT, from Engine → Models' part «nam» (3 MB).
- **Your own captures**: «Add capture…» takes a .nam file from your computer; the lab checks that the step can play it and keeps it in `user/nam/` under a safe name, or says in words why not.

**The players and the compare window**

- **A stereo wave**: the left channel's peaks above the middle and the right's below, in the player, the compare window and the Refiner's tree, so a part panned to one side shows; a mono take stays mirrored.
- **The pan in colour**: each stretch of the stereo wave is tinted by its pan, one hue toward the left and another toward the right, rolling softly from one to the next; a centred song looks as it did.
- **The compare window**: it opens at the height ×2 gave it (164 px), ×2 now doubles that; its 👍 follows 🔥 and 💎 and 👎 takes them off, as on the Librarian's cards; the player's live spectrum plays in its head, up to 800 px wide, following the version heard.

**The Videographer**

- **A night queue**: a clip's whole render, its key frames, shots, their upscale and the cut, as one order, tonight or now, stage after stage over every free card.
- **Faster key frames by Qwen-Image 2.1**: each card reads every prompt of its share in one pass and keeps the painter on the card for the share.
- **«Hero as the last frame» removed**: it froze every shot into one portrait; a plan that asked it is shot as without it, and the log says so.

**Guards**

- **A track mastered past full scale is tamed before training**: the Train room scales a track whose decode goes past 0 dBFS to −0.1 dBFS before the decoder encodes it.
- **Private voices stay private under every name**: the Studio's own publishing of its 💎 sets and workspaces knows its private voice adapters by name and by pattern.
- **A missing ffmpeg is said in words** in every room that needs it; a file whose «never for training» mark cannot be read stays out of training and says why.

**Pinokio and WSL2**

- **Pinokio, a minimal Linux menu, unsupported**: on Linux with an NVIDIA card, Pinokio's Install and Start run the same scripts as a terminal (`bash launcher/install.sh --yes`, then the lab and `./start.sh`); on Windows and macOS it only points to the Studio's own packages. A Pinokio install moves over with its models, settings and songs: [INSTALL.md › Moving from a Pinokio install](https://github.com/igrbible/Ruach_Studio/blob/main/INSTALL.md#moving-from-a-pinokio-install).
- **WSL2 is gone**: Windows runs natively from the zip; [INSTALL_WINDOWS.md](https://github.com/igrbible/Ruach_Studio/blob/main/INSTALL_WINDOWS.md) is the native zip's own guide and comes inside it. Engine → Folders takes a Windows path on Windows as it is typed (`D:\Music`, a folder with spaces or Cyrillic, a share).

**What to try**

- On Windows, unpack the zip into a folder with spaces or Cyrillic in its name, start RuachStudio.exe, sing a song with Cyrillic lyrics, and send the tester's report from its tray menu if anything fails.
- On Windows, render a clip in the Videographer and remaster a take: ffmpeg is in the package now.
- In the Refiner, split a take's stems, add an Amp (NAM) step on the guitar or the bass, and try one of the ten captures; then add a .nam of your own.
- Open a take panned wide in the player and in the compare window and watch the colours roll; rate a version with 🔥 in the compare window.
- Queue a clip's render for the night in the Videographer.

**Install or update**

- **Linux, from git**: `git pull` brings 2.1.0-rc3; in the Studio, Engine → Updates with «release candidates too» ticked offers it; or `git fetch --tags && git checkout v2.1.0-rc3`.
- **Linux, the AppImage**: download `RuachStudio-2.1.0-rc3-core-x86_64.AppImage` with its `.sha256`, `sha256sum -c` it, `chmod +x` it and start it in place of the old one; your models, songs and settings stay where they are.
- **Windows 11**: download the Windows zip and `SHA256SUMS.txt`, check the sum (`certutil -hashfile FILE SHA256`), unpack, start `RuachStudio.exe`. Unpacked over your rc2 folder, it runs the install once more before the Studio starts. A WSL2 install: unpack the native zip beside it and follow INSTALL_WINDOWS.md.
- **macOS 13.3 or later, Apple Silicon**: download the Mac zip, check its sum (`shasum -a 256 FILE`), unpack it and open `RuachStudio.command`.
- **Pinokio (Linux only, unsupported)**: Install and Start run the scripts above; questions go to Issues, not to Pinokio.

**Known limits**

- A release candidate: what is in it works and was checked; the last polish comes in 2.1.0.
- A long song can end before its planned Outro: on the 3B models two plans past 5 minutes stopped before their plan's end with the Outro unsung. «Follow my sections» asks before a plan past 4:00; for a long song, split the lyrics or extend the take.
- Windows and the Mac are still a beta: the Trainer and the Audio I/O tab are Linux's for now and say so, an SFZ instrument does not play on Windows yet, and nothing is signed.
- AppImageUpdate follows the latest release (2.0.10), not candidates; update an rc AppImage by downloading the next one.
- Linux needs an NVIDIA card with the driver 570 or newer for full speed; an Intel Arc runs the engine as a beta.

**Known bugs, open and being fixed for the next candidate**

- **MIDI export, «MuScriptor per stem», while every NVIDIA card is busy** (a training run, another job): the stems step is refused, and the dialog shows neither the refusal nor an end. Meanwhile use «MuScriptor on the mix», which runs on the processor when the cards are busy. The fix covers every job that needs a card: a dialog that says what holds the cards and offers the processor where the model runs there, waiting for a card, or cancelling, and a refused job always ends with its reason.
- **A long song on the 3B models can stop before its Outro** (see above); the measured fix is being chosen now.
- **On the 3B, FW and TW models a very long take without «Follow my sections» can stop at 2:00.** It stays so on these models; the coming 4.6B does not stop there.
- **Windows: the last Linux-only spots of the lab** (a few process and memory lookups through /proc in some rooms) are being closed. If a Stop, a lock or a progress line misbehaves on Windows, the tester's report («Tester's report…» in the tray menu) shows us where.

**Downloads**

- The source tarball and the tag `v2.1.0-rc3`.
- `RuachStudio-2.1.0-rc3-core-x86_64.AppImage` with its `.sha256` and `.zsync`.
- The Windows 11 zip and the Mac zip (beta), with `SHA256SUMS.txt`.

**Thanks**

To the Windows testers whose reports and tester's reports found what rc2 still missed; to Steven Atkinson for Neural Amp Modeler and to the authors of the ten captures that come with the install (MIT); to the FFmpeg developers and Gyan.dev for the Windows build, and to the FluidSynth team; to the DejaVu fonts' authors; to m-a-p for YuE2, SheetSage2 and MERT-v2-FullSong; to anime-song for SheetSage2-Refined; to ServeurpersoCom for yue2.cpp and ggml-org for ggml and llama.cpp; to Fish Audio for Drama 3 (Built with Fish Audio) and to Boson AI for Higgs TTS 3 (Built with Higgs TTS 3 licensed from Boson AI USA, Inc.).

Everything, entry by entry: [CHANGELOG.md](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) and `heresy/docs/HERESY.md` (HERESY 2982–3013).

Questions and bug reports go to [Issues](https://github.com/igrbible/Ruach_Studio/issues), where we answer them. On Windows, attach the tester's report: «Tester's report…» in the menu of the Studio's icon beside the clock, or `RuachStudio.exe --report` (it lands on the Desktop).
