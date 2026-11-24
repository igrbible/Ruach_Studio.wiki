# Ruach Studio 2.1.0-rc2: the whole of YuE2 in the install, a voice for each paragraph, comping in the DAW

*Released on 24 November 2026 as a release candidate · [the pre-release](https://github.com/igrbible/Ruach_Studio/releases/tag/v2.1.0-rc2) · [CHANGELOG](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) · [the visiting card](https://ruachstudio.art) · [the announcement](https://github.com/igrbible/Ruach_Studio/discussions/17)*

2.1.0-rc2 is the second candidate for 2.1.0: rc1 with everything made in the two days since. Pinokio's Update and a `git pull` of main bring it now, as main is at 2.1.0-rc2; the Studio's own updater offers it when you ask for release candidates (Engine → Updates → «release candidates too»). 2.0.10 stays the latest release until 2.1.0.

Two things shaped this candidate. The first came from a Windows user: a cover would not start on the native build, because the transcriber that writes a score from a recording was never downloaded. The answer was not to add one more model to one more list, but to make the install bring the whole of YuE2, so that every room of the Musician works from the first start, on Linux, Windows and the Mac alike. Behind that silent cover stood two faults of ours: its file picker was off but looked alive, its line told the user to start the server with a flag, and a download refused as a whole said «0 fetched, 0 failed» in green. Now everything a missing model turns off looks off and names that model, with a button to fetch it, and a refused download says it was refused. A tester sent the browser's own audit too, and the page now passes it.

The second is a rule we keep: when a bug turns out to be one of a class, the whole class is closed, not the one case that showed it. rc1's Windows rounds had found rooms that spoke only Linux one at a time; for rc2 every part of the Studio's lab was read for the same kind of call, and every place that would have failed on Windows was closed in one go, or made to say in plain words that it is Linux's for now. The automatic Windows and Mac builds now ask every room once before they ship, so the next such room is found by the build and not by you.

**The whole of YuE2 in the install**

- **Every part of YuE2 from the first start**: beside the Studio's default backbone and its two decoders, an install now brings m-a-p's own YuE2-3B at the same quant and the transcriber (SheetSage2 with MERT-v2-FullSong) with its Refined mode, so a cover, a remix, a backing's score and the Library's sheet need nothing more. The models are 11.9 GB at Q8_0 (18.6 GB at BF16 on a 24 GB card), the whole install 29.3 GB on an 8–16 GB card and 36.0 GB on a 24 GB card; each file is still said with its size and asked first, so nothing comes that you did not see.
- **An update brings the transcriber once**: Pinokio's Update and `bash fetch-models.sh --update` fetch the transcriber and its Refined mode where they are not here yet (2.9 GB, asked first), not m-a-p's backbone. A backbone is your choice and stays one, in Engine → Models and LoRAs; the transcriber is what the rooms need. On Windows without Git for Windows, Engine → Models and LoRAs now fetches the transcriber itself instead of saying it cannot.
- **A missing model says so, and where to get it**: a control the Studio turns off because a model is missing now looks off (a file picker dimmed, its button dashed), and its line says in plain words which model it needs, with a button that opens Engine → Models and LoRAs at that model's row: the transcriber for a cover from a recording and a vocal over your backing, Whisper for the lyrics check, karaoke timing and the Narrator's transcription, SheetSage2-Refined, BF16, Qwen-Image 2.1, MiniMax H3. No line of the Studio tells you to start the server with a flag any more; and a download the Studio could not start (Windows without Git for Windows) says so and why, never «0 fetched, 0 failed».

**Windows, the Mac and Pinokio**

- **The rooms that run a Python of their own find it on Windows**: the Refiner's jobs (stems, debuzz, remaster, upscale, the take's look), the DAW's renders and your plugins' steps looked for Linux's `.venv/bin/python` and could not start on Windows; the Narrator's Drama 3 looked for its own the same way. They find them now. The Section editor's «Re-sing this line» and Whisper on the processor no longer stop at their start; a Stop ends the whole worker it started (the Videographer's and the Narrator's); the system bar shows each drive's speeds on Windows and a Mac's disks; with no NVIDIA card the answers say so in words, never «[WinError 2]».
- **What is still Linux's says so instead of failing**: the Audio I/O tab, moving the Studio's folders, the https door without openssl and the Studio's own writer (on Windows and the Mac, Engine → Writer and Artwork takes LM Studio, Ollama, vLLM or OpenRouter); a LoRA's tip says when its measure could not be made. A plain sentence where a room is not there yet is better than an error code you have to look up.
- **Non-Latin letters as they are**: the engine's window under RuachStudio.cmd and the install's console show Cyrillic as it is (it was gibberish in code page 866); the install's scripts run by hand with their output in a file no longer stop at «──»; a Stop on a Russian Windows no longer fails on taskkill's own answer.
- **No firewall question at the first start**: the Studio listens on this computer alone until you choose private networks (or your own list) in Engine → Security; after a restart from its icon beside the clock, Windows asks its firewall question once. The access window says so. Linux is unchanged.
- **The debug journal brings the logs**: Engine → Debugging's *Download the journal* and *Send the journal…* put the Studio's and the lab's own logs beside the journal; on Windows, a Mac and under Pinokio, where there is no systemd, they came empty, so a report of «nothing plays» arrived without a single line of the engine. They now carry the end of each one's own log file, scrubbed as every journal is; on a Mac the engine's log, and under Pinokio both, are now kept in files for it.
- **Every room asked before a build ships**: the automatic Windows and Mac builds now ask every part of the Studio's lab once, so a room that fails only there is found before you download it.

**The Musician**

- **How long a song can really be**: the Musician used to promise 8:00 to any song, while the model's window, which holds the style, the lyrics and the score before the first note, decides how much music is left. Beside Max length a chip now says it for the song you are writing (≈ m:ss, amber when Max length goes past it): a long song with long lyrics may hold 6:30, not the 8:00 asked, and you know it before you sing. Max length is 10:00 at most in every mode, Direct too; the Musician's built-in Speech profile is gone (readings live in the Narrator); a request whose minimum length stood above its maximum is sent at its maximum and said, no longer refused by the engine.
- **The Section editor's words follow its cuts**: after Repeat, Remove or Insert the new take's lyrics are laid out as its music is (a removed verse gone, a repeated chorus twice), shown with their differences in the editor, and kept in the Writer as a sub-version of the song's version (v2.0.3 → v2.0.3.1), which opens with its differences against the version it came from. The words never guess: with no score to follow, they stay as they were.
- **The chord guard**: a plan with a chord that swallowed its notes (its closing quote never written, the notes after it read as its name) is planned again with a new seed before anything is sung. Chords that swing between the key's chord and its semitone neighbour bar by bar, or a double sharp or flat, are named under the score with «Rewrite the score», and nothing more is done for you: chromatic music does this on purpose too. A modulation or a lifted last chorus is no warning at all.

**The Narrator**

- **A voice for each paragraph**: in a narration read by sentences, a chip by each paragraph's first line picks the voice it reads in, held by the paragraphs after it until another is chosen, with a thin band in that voice's colour along them. The text stays clean, with no tags in it; the voices follow their paragraphs when the text is edited, and Reuse and Regenerate bring them back.

**The Library and the workspaces**

- **A take's menu of workspaces is the Librarian's own tree**: Library › Workspaces and Move to in a take's right-click menu list the workspaces as the Librarian's left column does, in its order (by emoji, A to Z or most takes) and with its filters (the frozen, the empty, the archived under Archived), each workspace's emoji in a column of its own.
- **Every chooser of workspaces is the same tree**: the workspace in hand, Add and Move, a workspace moved, a take's own workspaces, the Videographer's find and the Trainer's stereo guard list the workspaces as the Library's column does, in its order, each emoji in an even column, the Studio's marks after the name, the frozen and the 💎 sets there but muted with why. A workspace's sections open in a petal to its right inside the same overlay (→ opens it, ← or Esc closes it), and «+ New section of …» is in it.
- **A move stays in its realm, an add links across**: Move to offers only the workspaces of the take's own realm, the Musician's for a song and the Narrator's for a reading; Workspaces can link a take into the other realm, under «Link into…». The rules were audited end to end, and what the audit found went with it: a move no longer drops a song's links in the Narrator's workspaces, a workspace made from a take's menu belongs to the take's realm and keeps the emoji you choose, a song that stands only as a link counts as «Not in a workspace», and «Out of the other workspaces» stays in the workspace's realm.

**The DAW, the Refiner and the Trainer**

- **Comping in the DAW**: a selection on a lane can be taken from another version of its stem (a cleaned voice, say) with «Take it from another version ›»: laid at its place with short crossfades, drawn with that version's wave and name, heard and mixed from it, the lane's own version everywhere else; a right-click or Undo takes it away. The best phrase of each version, in one lane.
- **The Refiner's Compare node**: two inputs, A and B, any two versions of the take (the original, a step's file, a mix); Compare opens them in the Compare window. On the canvas a wire from the take sets A and one from a step sets B; the list has it under This Take.
- **The Trainer's curves together read true**: the held-out checks are dots in each curve's own scale, the run's events (a part frozen, a resume, a changed learning rate) are thin lines with their words, the running average no longer smears a sudden change into a slope, and each curve's box says how wide its scale is, so a tiny wobble is not taken for a trend. A run still training ends its charts a little past its last step, not at the planned end, and moves on as it goes.

**Downloads, the page and the guide**

- **A second way to every model file**: when Hugging Face does not give a file whole and right, the Studio's downloads try Hugging Face again without its Xet client, then hf-mirror.com, and say which one delivered it; every file from any of them is checked against the SHA-256 the Studio knows before it comes, so nothing but the published file is ever kept.
- **Two-tone icons**: Engine › Appearance › Icons can fill the line icons' shapes faintly in the theme's own colours (the accent for what makes, red for what takes away, green for what keeps), every theme its own way; one colour stays the default.
- **Cleaner in the browser's own tools**: no button inside a drawer's title (a title reached by the keyboard shows its tip), and every field of the Studio has a name, so autofill and DevTools stop flagging them.
- **A richer install window**: installing the Studio as an app from Chrome or Edge shows two pictures of it, the Musician by night, and its shortcuts are the four every system shows: New song, Musician, Narrator, Librarian.
- **The guide in Hebrew**: with the page in Hebrew, F1 opens the whole guide and the Narrator's in Hebrew, right to left, each button named as the interface names it.

**And more from the last day**

- **The Trainer shows the run you chose**: with a run chosen, steps 1–3 are its material, its set and its knobs, read only; «New run» opens the form fresh and «New run from this one» fills it from the run.
- **The Trainer's charts**: the run's events show in every view, and the combined view shows at most about 120 held-out dots, each a few saves' mean with every value in its tip.
- **No command lines**: the Trainer's missing base is said in words with the «Engine → Models» button, as every other missing model is.
- **The Narrator's voice in a song's clip**: the Videographer lays a Narrator take over the clip, the song 12 dB down under it and back after it, its words as titles of their own in italics below the sung lines.
- **The guide (F1)** covers all of the above in its thirteen languages.
- **Engine → Models on Windows says the size that comes**: without Git for Windows the transcriber's row says 2.9 GB (the F32 pair and its Refined mode, what Windows downloads), and its download ends at «every file here» with no false call for Git for Windows. Found by this candidate's own Windows soak.

**What to try**

- Write a long song with long lyrics and watch the chip beside Max length; then sing it.
- Remove a verse in the Section editor, assemble, and open the new take's lyrics in the Writer's versions.
- Choose the workspace in hand and open a workspace's sections in the petal to its right.
- In the Narrator, give one paragraph of a narration a voice of its own from the chip in its margin.
- In the DAW, select a phrase on the vocal lane and take it from the cleaned version of the voice.
- Wire a take and a step's result into the Refiner's Compare node and switch between them in the Compare window.
- On a fresh install, make a cover of a recording on the first day: the transcriber is already there.
- On Windows: split a take's stems in the Refiner and render the DAW's mix; if anything fails, send the journal from Engine → Debugging: it carries the logs now.
- Engine › Appearance › Icons › Two-tone, in two or three themes.

**Install or update**

- **Linux, from git or Pinokio**: Pinokio's Update or `git pull` brings 2.1.0-rc2; in the Studio, Engine → Updates with «release candidates too» ticked offers it; or `git fetch --tags && git checkout v2.1.0-rc2`. Pinokio's Update then asks once for the transcriber and its Refined mode (2.9 GB); from git or the Studio's updater, `bash fetch-models.sh --update` asks the same.
- **Linux, the AppImage**: download `RuachStudio-2.1.0-rc2-core-x86_64.AppImage` with its `.sha256`, `sha256sum -c` it, `chmod +x` it and start it in place of the old one; your models, songs and settings stay where they are, and a model the new version's controls need (the transcriber for covers) is offered by its control's «Engine → Models» button.
- **Windows 11**: download the Windows zip and `SHA256SUMS.txt`, check the sum (`certutil -hashfile FILE SHA256`), unpack into a short folder, start `RuachStudio.exe`. Unpacked over your rc1 folder, it runs the install once more before the Studio starts, bringing the packages the new version needs and asking about the models it does not find.
- **macOS 13.3 or later, Apple Silicon**: download the Mac zip, check its sum (`shasum -a 256 FILE`), unpack it and open `RuachStudio.command`.

**Known limits**

- A release candidate: what is in it works and was checked; the last polish comes in 2.1.0.
- A long song can end before its planned Outro: on the 3B models two plans past 5 minutes, followed section by section, stopped 44 and 57 seconds before their plan's end with the Outro unsung. «Follow my sections» asks before a plan past 4:00, and the chip beside Max length now says how much the window holds; for a long song, split the lyrics or extend the take.
- Windows and the Mac are still a beta: not every room is there yet (the Trainer, the Audio I/O tab and the Studio's own writer are Linux's for now, and say so), and nothing is signed.
- AppImageUpdate follows the latest release (2.0.10), not candidates; update an rc AppImage by downloading the next one.
- Linux needs an NVIDIA card with the driver 570 or newer for full speed; an Intel Arc runs the engine as a beta.

**Downloads**

- The source tarball and the tag `v2.1.0-rc2`.
- `RuachStudio-2.1.0-rc2-core-x86_64.AppImage` with its `.sha256` and `.zsync`.
- The Windows 11 zip and the Mac zip (beta), with `SHA256SUMS.txt`.

**Thanks**

To the Windows testers whose reports, journals and DevTools panels found what rc1 still missed: a silent cover, a «0 fetched» in green and an empty journal each became a change for everyone. To m-a-p for YuE2, and for SheetSage2 with MERT-v2-FullSong; to anime-song for SheetSage2-Refined; to ServeurpersoCom for yue2.cpp and ggml-org for ggml; to Fish Audio for Drama 3 (Built with Fish Audio) and to Boson AI for Higgs TTS 3 (Built with Higgs TTS 3 licensed from Boson AI USA, Inc.).

Tell us what you hear, and what still speaks Linux on your Windows.

The walk through it, room by room: [the Wiki article](https://github.com/igrbible/Ruach_Studio/wiki/Ruach-Studio-2.1.0-rc2).

Everything, entry by entry: [CHANGELOG.md](https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md) and `heresy/docs/HERESY.md`.

Questions and findings about this candidate are welcome in [its announcement](https://github.com/igrbible/Ruach_Studio/discussions/17), in [Discussions](https://github.com/igrbible/Ruach_Studio/discussions) and in [Issues](https://github.com/igrbible/Ruach_Studio/issues).
