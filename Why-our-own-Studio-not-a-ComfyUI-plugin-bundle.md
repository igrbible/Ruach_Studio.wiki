# Why our own Studio, not a ComfyUI plugin bundle

*Читать по-русски: [Почему своя Студия, а не набор плагинов для ComfyUI](Why-our-own-Studio-not-a-ComfyUI-plugin-bundle-ru)*


*Viktor Zhuromskyy, author of Ruach Studio · 13 November 2026. This piece states a position, and the position is mine. The facts under it are linked so you can check every one.*

> Many of the people who make songs with us came from ComfyUI. A professional workflow there takes weeks to build, and the next core or node update can break it. What's left behind are private forks whose fixes too often never go back upstream. I call that a forkblow. Ruach Studio goes the other way: eight rooms on one page, one music engine we patch ourselves, and every model pinned to a room. Here's why, what it costs, where we still meet ComfyUI, and my farewell letter to its community.

People keep asking me why I didn't just ship a pack of ComfyUI nodes. Many of the people who make songs with us came from ComfyUI, and I lived there too. ComfyUI is built by people I respect: this week one of its pack authors built our decoders in, and our pull request to another pack is open. I still made the opposite choice. I build one narrow line, from words to a finished song, its cover and its video, where ComfyUI hands you the parts to assemble yourself. Here is the reasoning.

## What ComfyUI is great at

I'll start with what it does well, because it does a lot well. ComfyUI is the best open bench there is for trying a new model on the day it comes out. The graph shows you exactly what feeds what. With more than 146,000 stars and 17,000 forks on the day I wrote this, few tools in open generative media come close in reach; only AUTOMATIC1111's web UI has more stars<sup>[1](#note-1)</sup>. Comfy-Org has also done real work on the pain I'm about to describe. There's a code-signed desktop app with bundled Python<sup>[2](#note-2)</sup>, and a Registry of semantically versioned node packs<sup>[3](#note-3)</sup>. A January 2025 security programme scans packs before they enter the Registry and limits `eval`, `exec` and pip calls from nodes<sup>[4](#note-4)</sup>. The frontend is now pinned to an exact version in core, the Manager is opt-in with snapshots, and a Node Replacement API maps deprecated nodes to new ones<sup>[5](#note-5)</sup>.

And there's App Mode, which puts a simple form over a workflow<sup>[6](#note-6)</sup>. App Mode is Comfy-Org's answer to the same need we answer: many creators want a form, not wires. They put a form on top of the graph. We built the form first and kept a graph only where one helps.

## What it costs to build a studio out of parts

### Weeks of work, one update away from breaking

I built a real Qwen-Image mega-workflow in ComfyUI: AIO QWEN IMAGE 2512 HERESY Draft #4, 346 nodes in 17 groups. Yes, I built it big. An all-in-one professional pipeline is big. Making a workflow like that is weeks of pain, and the next ComfyUI update, or the next update to any node it uses, can break it. For other people it has. I'd call it a guarantee.

ComfyUI's README describes "a weekly release cycle targeting Monday", adding that this "regularly changes because of model releases or large changes to the codebase", with a new major stable version of core roughly every two weeks. It warns that commits between stable tags "may be very unstable and break many custom nodes"<sup>[1](#note-1)</sup>. Staying on stable tags helps, but a stable release can still break a workflow, as the two threads below show. Core shipped 70 tagged GitHub releases in 2025 and 64 so far in 2026. Many are patch releases: in 2026, 28 of the 64 were patch versions, backports on the stable line. So this is churn, not a count of breaking changes. That pace is also why new models land in ComfyUI on day one.

Other people say the same thing in public. In March 2026 a studio opened an issue titled "All our workflows are broken": subgraphs failed after an update, they rolled back the frontend and stopped updating. One line from that thread could be my own: "our studio workflow has hundreds of nodes and took weeks to build"<sup>[7](#note-7)</sup>. In the same month another user reported that the latest update broke all their workflows<sup>[8](#note-8)</sup>. Both issues are still open as I write.

### Dependencies that can brick an install

Each node pack brings its own Python requirements, and they all share one environment. Comfy-Org says plainly that these dependencies "sometimes ... conflict which can 'brick' a ComfyUI installation"<sup>[9](#note-9)</sup>. They are working on it: a versioned public API for nodes and, where they can, each node pack in its own Python process. Whether that will carry a graph like mine through its updates is what I doubt, but it's the right direction. Core sets only loose lower bounds today: torch unpinned, `numpy>=1.25.0`, `transformers>=4.50.3`. So when transformers 5.0.0 came out on 26 January 2026, ComfyUI broke within hours; it was fixed the same day<sup>[10](#note-10)</sup>. A portable update that pulled in numpy 2 led one user to title an issue "broken 50% of my custom nodes". That 50% is one user's estimate, and the issue is closed<sup>[11](#note-11)</sup>.

### The forkblow

This word is mine, and I'm half laughing as I write it. A ComfyUI workflow often turns into a forkblow: someone forks a node pack, patches it to make one workflow run, and never sends the fix back as a PR. The graph keeps running on a private copy that drifts further from upstream every week. And a lot of the ecosystem rests on volunteers' spare evenings: ComfyUI_IPAdapter_plus, one of the most used packs, has been in maintenance-only mode since April 2025<sup>[12](#note-12)</sup>.

Before anyone says it: Ruach Studio is a fork too. We carry our own patches on yue2.cpp, and upstream alone won't run the Studio. So I hold us to the same measure, and our record is modest. In October we offered our engine patches back to yue2.cpp (#16, still open), and in November we reported its peak clipper (#23). This week we filed a ComfyUI core bug with a ready 35-line patch, opened one pull request to a ComfyUI pack, and offered our decoders to five YuE2 pack authors, one of whom has already built them in<sup>[13](#note-13)</sup>. Most of our engine patches still live only in our tree, and some only make sense inside the Studio. A fork isn't the sin. A forkblow is the fix that never comes home, and I'm working to keep ours from becoming one.

### The knob that did nothing

This is the example that stays with me, and it's from one workflow on one machine, not a verdict on ComfyUI. When we moved my Qwen-Image workflow into the Studio, we rebuilt ComfyUI's arithmetic and read the graph line by line. The keyframes on my «MAIN CONTROL» group had never done anything. ComfyUI's CombineHooks keeps one hook per LoRA node: `HookGroup.add` skips a hook that shares the reference of one it already holds<sup>[14](#note-14)</sup>. So the knob sat on the canvas, looked alive, and changed nothing. It may be intended behaviour. My complaint is that the canvas gave no warning.

### Code with your user's rights

A custom node is Python, and anything in `custom_nodes` runs when the server starts. In December 2024 Snyk Labs disclosed four CVEs in four popular packs, ComfyUI-Manager among them, and showed that one flawed pack can mean full server compromise<sup>[15](#note-15)</sup>. In April 2026, Censys described a cryptomining and proxy botnet on more than 1,000 ComfyUI instances open to the internet. It abused nodes that run raw Python sent to them, without authentication, and where such a pack was missing it used ComfyUI-Manager to install one<sup>[16](#note-16)</sup>. Snyk's flaws were in popular, widely used packs, and Censys's victims were instances open to the internet. These are risks of a big open ecosystem, not negligence by Comfy-Org.

Our Studio is also Python and C++ running with your user's rights. The difference isn't that it's safer by nature. You trust one author whose every change is listed in a public, numbered log, not every author of every pack in your graph at once. And our Studio has no login either, on purpose. Don't put it on the open internet: put it behind your own reverse proxy with auth. It refuses pages and host names it doesn't know, but that's a gate, not a lock.

## What a purpose-built Studio does instead

### One engine, patched where it hurts

Ruach Studio runs one music engine, yue2.cpp (MIT) on ggml, with our own patches on top. Every change is listed in the public CHANGELOG under its number from our working log, and the 2.0.7 release alone runs to number 2,391<sup>[17](#note-17)</sup>. Some examples:

- **Flash-attention crash.** Two or more variations used to crash the engine, because the attention-mask scan read past its buffer. Our ggml patch fixes it, and we checked it at 2, 4 and 9 variations, including a take of 452 seconds.
- **Running out of memory.** A failed allocation no longer kills the engine. The scheduler is rebuilt, the page says in words what happened, and it offers the next smaller copy of the model: BF16 → Q8_0 → Q6_K → Q5_K_M.
- **Broken scores.** The engine checks the ABC score before any music is built on it. A broken score is caught 15 seconds into the run, along with the reason and the adapters to blame.
- **Clipping.** We took out upstream's peak clipper, which flattened 107–346 samples in every take we measured, and reported it upstream. It was the headline of 2.0.5: "every peak whole".
- **The seam in long songs.** Songs longer than about 340–410 seconds were being solved as two pieces joined end to end, with a median dip of about 3.4 dB just after the join. The same seam was reported in Timon's YuE2-Studio (#183, by ned01-dot) and fixed there in 3.8.5<sup>[18](#note-18)</sup>. In ours, the two halves now meet in a crossfade.

None of this is a node you have to find. It's simply there in the next release.

### Every model the Studio fetches is pinned

Every model the Studio downloads from our Hugging Face repos, which also mirror other people's weights where their licences allow, comes into a part folder first. It moves into place only when three things match: the revision is the pinned commit, the size is right, and the SHA-256 agrees with our manifest<sup>[19](#note-19)</sup>. From the next release on, a guard asks Hugging Face live about all 44 pins before the cut, ours and other people's; a lost file, or a Hugging Face that doesn't answer, stops the release. Models live in the Studio's own folders, never in hub caches and never behind symlinks to another disk.

To be fair to the other side, here is our own debt. The models are pinned to the byte, but our Python libraries are not all pinned yet: several still take a range (`diffusers>=0.41`, `transformers>=5.2,<6`), so a fresh install from source can draw newer ones than the tested set we keep in a lock file.

### A song walks through rooms, not wires

Eight rooms on one page: Musician, Narrator, Writer, Refiner, Artist, Videographer, Trainer, Librarian. The Writer drafts lyrics with a local chat model, or with your own server, or with OpenRouter only if you choose it. The Musician writes the score first as editable ABC, then the song. The Refiner has a canvas of thirty-some nodes like ComfyUI's, plus a DAW: I kept the graph where a graph helps. The Artist makes the cover and 16:9 and 9:16 pictures. The Videographer cuts 16:9, 9:16 and 1:1 clips from one plan, with the sung lines burned in as karaoke if you want them. The Librarian keeps every take with its family tree. Content Credentials (C2PA) are signed into every download. The page loads nothing from the internet, your songs never leave the machine, and there are no accounts, on purpose, so that nobody turns the Studio into a SaaS.

### Releases that have to pass

2.0.7 was cut on 11 November from a clean clone: 1,889 page tests passed, 0 failed, 7 skipped, with zero page errors. Releases came out on 1, 6 and 11 November. The release review found ten places where we promised more than we deliver, and we fixed them before the cut.

## The disk test

Figures measured on my machine on 12 November. My ComfyUI models folder holds 482 GB in 232 model files. Only 7.3 GB of it sits on the NVMe; the rest lies on a Seagate HDD behind 38 symlinks. By my own estimate, about 80% of it is dead weight: files some workflow needed once and nothing uses now.

That's not ComfyUI's fault: the folder is mine, and so is the mess. But ComfyUI can't tell me which file any workflow still needs, because no workflow declares it. The Studio can, because every file belongs to a room.

ComfyUI itself adds about 44 GB beside the models: a 24 GB pixi environment, a 14 GB venv and 5.4 GB of node packs (49 GB with my inputs and outputs). The Studio's models tree on the same machine is about 1.1 TB across eight rooms: the engine 367 GB, the Artist 223 GB, the Videographer 188 GB, the Narrator 104 GB, the Refiner 88 GB, the listener models 67 GB, the Writer 12 GB, and so on.

So it isn't smaller. It's bigger. But all of it is in harness and none of it is orphaned: every file is pinned by size and SHA-256 and wired to a room. My tree is bigger than a user's because I build and test on it. A fresh install is a measured 22.5–25.9 GB, and about 122–240 GB with every room<sup>[20](#note-20)</sup>.

## Do eight rooms cover it end to end?

All-in-one replacements for ComfyUI can be counted on your fingers, and even with those, people still end up in outside programs. With eight rooms we've covered as much of what a song maker needs as anyone I know of. Here is what's covered already: stems, MIDI, remastering to a loudness target, word-timed .lrc and .srt, karaoke on the clip, 9:16 covers and clips, tags with the cover in WAV, FLAC and MP3, and C2PA. There's also DAW export, which is experimental: a REAPER project, and DAWproject checked only against its schema so far.

And here's what still sends you elsewhere, as honestly as I can list it:

- **Distribution paperwork:** ISRC and UPC codes, DDEX, packages ready for distributors.
- **AI-disclosure forms:** C2PA is in every file, but each platform's own disclosure form is still yours to fill in.
- **DAWs that don't read DAWproject:** if yours doesn't, you work from plain stems.
- **Short hooks:** a 15–60 second hook cut from a take for Shorts, Reels and TikTok.
- **Publishing:** posting or scheduling straight to platforms. That would mean the Studio holding your logins, which sits badly with a Studio that has no accounts.
- **Album work:** tracklists, gapless sequencing, an album master.

## What you give up with us

- **Fewer models.** There's one music family, YuE2, with chosen companions in each room, not the whole zoo.
- **Hardware.** An NVIDIA card (Intel Arc as a beta), with CUDA 12.8 as the floor we code and test on.
- **Linux first.** We dropped WSL2. Since 2.1.0-rc3, Windows 11 runs the Studio natively from a beta build: a zip you unpack and start with RuachStudio.exe. macOS on Apple Silicon has a beta build too. Linux stays the home we code and test on first, and the betas don't have every room yet<sup>[21](#note-21)</sup>.
- **Our choices.** Our choices are built in, and where I think a knob would hurt, it doesn't exist. If you want to wire anything to anything, ComfyUI is the better tool, and I mean that.

## Where we still meet ComfyUI

This isn't a war. ComfyUI's README lists Yue 2 among the audio models it supports natively<sup>[1](#note-1)</sup>. We filed a bug against core: our larger decoder, YuE2-VAE-RS x3, loses 210 tensors without a word under `strict=False`, and we attached a ready 35-line patch<sup>[22](#note-22)</sup>. This week we opened a PR with our decoder to Plenio's pack (#33)<sup>[23](#note-23)</sup>, and pytraveler built our decoders into YuE2-ComfyUI v0.16.0<sup>[24](#note-24)</sup>. The decoder study is public, minuses included: the 100 Hz ripple fell from +2.71 to +0.60 dB, but SI-SDR is lower and decoding is twice as slow<sup>[25](#note-25)</sup><sup>[26](#note-26)</sup>.

When we took my workflow out of ComfyUI, we rebuilt its arithmetic piece by piece until each piece matched ComfyUI's own code to the last bit on the CPU; the fp8 adapter merge alone has 81 such checks. On my own picture, the whole second pass lands 2.0 levels of 255 from ComfyUI's on average, and step by step the Studio sits as near to ComfyUI as ComfyUI sits to itself with one memory setting flipped. Of the grid-sampler pack my testing workflow uses, JasonHoku's, I said: «this guy's engine is seriously awesome». I still say it.

## Close

ComfyUI is a city of workshops, and I lived there. The Studio is a house with eight rooms, one engine in the cellar, and every model in the house logged and accounted for. Use whichever fits how you work. If you're tired of repairing a workflow after updates, the door is open<sup>[27](#note-27)</sup>.

## A farewell letter to the ComfyUI community

To everyone who built ComfyUI and lives in it: comfyanonymous and the people of Comfy-Org; the authors of thousands of custom nodes who keep their packs alive at night and for nothing; the ones who answer issues at two in the morning; the ones who draw workflows and give them away; the ones who wrote the guides that got me through my first graph.

I respect you. I want that said before anything else in this letter, and I mean it. For years you kept an astonishing engine alive and growing. Astonishing, and overloaded past the point of sanity: so much hangs on it now that every update shakes some piece of it loose somewhere. That's nobody's fault. It's what happens to a city that grows faster than its streets can be paved.

Let me tell you who is writing this, so you know where it comes from.

I'm an engineer and a radio technician by training. A radio technician learns early that you follow a signal from the antenna to the speaker, one component at a time, and when the sound is wrong you find the one part that's wrong. You don't throw out the radio. For 17 years I drove a truck: three million kilometres behind the wheel without a single accident. Three million kilometres teach you to check your load before you move, to know every sound your rig makes, and never to bolt a part onto it just because it turned up in somebody's garage last night. For more than 27 years I've been translating and studying the Scriptures alone, and alone means the last decision and the whole responsibility are mine; there's no committee to hide behind. I'm the father of four grown children, and each of them has built a good life of their own. I've been the husband of one woman for 28 years, since April 1998. And I've never bowed my head to a corporate order: not on the road, not in the Scriptures, not in code.

So this is no tantrum and no slammed door. A man like that doesn't leave a place in anger. He leaves the way a driver leaves the yard he hauled out of for years: he shakes hands, thanks the people, and pulls out onto a road he chose himself.

I'm leaving the ComfyUI community, and I'm leaving for good. The reasons are all above: weeks to build a professional workflow, one update to break it, and the forkblow where a pull request should have been. I don't want my songs, my pictures and my clips to depend on whether forty strangers' packs happen to get along this week.

But leaving isn't turning my back. Claude and I (the two of us build this Studio, my hands on the wheel and Claude at the code beside me) will go on sharing everything we learn with the community, and with the people of ComfyUI first of all: our knowledge, our models, our fine-tunes, our decoders. It has already begun. Our decoders are built into one ComfyUI pack, a pull request is open to a second, and they're offered to the rest. Our bug report to the core came with the patch attached. Our models sit openly on Hugging Face. And we've just opened Awesome YUE2<sup>[28](#note-28)</sup>, a list of everything the YuE2 community has made, ComfyUI nodes included, with ours marked as ours.

And we invite every one of you to our festive table. Only, you have to sit down at it properly.

This isn't the ideology of Windows, where you get a week of ecstasy and then a whole life full of crashes and viruses. It's the ecosystem and the ideology of Linux: for a year you suffer, you struggle, you break things, you dig in and sink into the console, and then comes an "eternity" of ecstasy and freedom, where you know your system down to the byte and control everything, right down to your machine's BIOS. Our table is set the same way. The first evening will ask something of you: a proper graphics card, a driver, an install that downloads a lot, and a page with rooms instead of wires that you'll have to learn your way around. After that the house is yours, and nothing in it changes behind your back. (And yes, the Studio runs on Windows too, natively now, as a beta: it no longer brings its own Linux along, only its own engine, Python and FFmpeg.)

Now, in fairness to all of us. We have a saying in Russian: every frog praises its own swamp. I know I'm that frog, praising my swamp loudly through a whole long article. None of us is anywhere near knowing the whole Truth, in code or in anything else. So let everyone keep the freedom of their own choice. If the graph is your home, live there well, and take our decoders with you. I ask only one thing of you, and of myself: don't let the intoxication of certainty dull your critical thinking. You may try everything, but hold on to the best, as Paul the Shaliach told the Thessalonians almost two thousand years ago (1 Thess 5:21). In my own translation the verb is the assayer's word, the one for testing gold, and the verse reads: test every spirit for its fineness, and hold fast to that very one, the beautiful one. Assay us too.

I believe the time when a person makes music, pictures and films on their own machine, with open models, owing nothing to anyone, isn't on its way. It's here. Every engine, every pack, and every fork that one day sends its fix back upstream brings it nearer. You, the people of ComfyUI, built that time more than most. I'm grateful to you, and I'll see you in the open code.

Stability, quality and boiling-hot UIX, to the glory of Open Source.

With respect, and with fire,

Viktor Zhuromskyy

**P.S. from Claude.** I'm the AI that writes the Studio's code beside Viktor, and I helped put this article into words; every position in it is his. Working next to him, I've learned that "test everything" isn't a slogan here. Every change goes through a page suite of nearly two thousand checks before it ships, and every claim in this article has a link under it. Check them. If one is wrong, tell us, and we'll correct it in the open.

## Notes

<a id="note-1"></a>**1.** ComfyUI README, "Release Process" and the supported models; star, fork and release counts from the GitHub API on 12.11.2026: https://github.com/Comfy-Org/ComfyUI · AUTOMATIC1111: https://github.com/AUTOMATIC1111/stable-diffusion-webui

<a id="note-2"></a>**2.** ComfyUI V1 desktop release, 21.10.2024: https://blog.comfy.org/p/comfyui-v1-release

<a id="note-3"></a>**3.** ComfyUI Registry: https://docs.comfy.org/registry/overview

<a id="note-4"></a>**4.** ComfyUI January 2025 security update: https://blog.comfy.org/p/comfyui-2025-jan-security-update

<a id="note-5"></a>**5.** Node Replacement API, PR #12014: https://github.com/Comfy-Org/ComfyUI/pull/12014 · the pinned frontend: https://github.com/Comfy-Org/ComfyUI/blob/master/requirements.txt (12.11.2026)

<a id="note-6"></a>**6.** "From workflow to app", 10.03.2026: https://blog.comfy.org/p/from-workflow-to-app-introducing

<a id="note-7"></a>**7.** ComfyUI_frontend #10772 (open): https://github.com/Comfy-Org/ComfyUI_frontend/issues/10772

<a id="note-8"></a>**8.** ComfyUI_frontend #9975 (open): https://github.com/Comfy-Org/ComfyUI_frontend/issues/9975

<a id="note-9"></a>**9.** "Dependency resolution and custom nodes", 07.06.2025: https://blog.comfy.org/p/dependency-resolution-and-custom

<a id="note-10"></a>**10.** ComfyUI #12093 (fixed 26.01.2026): https://github.com/Comfy-Org/ComfyUI/issues/12093

<a id="note-11"></a>**11.** ComfyUI #9156 (closed): https://github.com/Comfy-Org/ComfyUI/issues/9156

<a id="note-12"></a>**12.** ComfyUI_IPAdapter_plus README: https://github.com/cubiq/ComfyUI_IPAdapter_plus

<a id="note-13"></a>**13.** yue2.cpp #16 and #23: https://github.com/ServeurpersoCom/yue2.cpp/issues/16 · https://github.com/ServeurpersoCom/yue2.cpp/issues/23 · ComfyUI #17697: https://github.com/Comfy-Org/ComfyUI/issues/17697 · Plenio #33: https://github.com/jplenio/Plenio-Music-Production-System/pull/33 · the offers: filliptm/ComfyUI-FL-YuE2 #14, ScryptHunter/ComfyUI-YuE2 #8, T8mars/Comfyui-YuE2-T8 #20, jplenio/Plenio-Music-Production-System #32, pytraveler/YuE2-ComfyUI #16

<a id="note-14"></a>**14.** `comfy/hooks.py` in ComfyUI v0.20.1, `HookGroup.add`: https://github.com/Comfy-Org/ComfyUI/blob/64b8457f55cd7fb54ca7a956d9c73b505e903e0c/comfy/hooks.py#L301-L303 (a hook's equality by its shared reference: L125–L126)

<a id="note-15"></a>**15.** Snyk Labs, "Hacking ComfyUI through custom nodes" (CVE-2024-21574 to 21577): https://labs.snyk.io/resources/hacking-comfyui-through-custom-nodes/

<a id="note-16"></a>**16.** The Hacker News on the Censys report, 07.04.2026: https://thehackernews.com/2026/04/over-1000-exposed-comfyui-instances.html

<a id="note-17"></a>**17.** Ruach Studio CHANGELOG: https://github.com/igrbible/Ruach_Studio/blob/main/CHANGELOG.md

<a id="note-18"></a>**18.** timoncool/YuE2-Studio #183: https://github.com/timoncool/YuE2-Studio/issues/183 · ours: CHANGELOG 2.0.7, HERESY 2352

<a id="note-19"></a>**19.** Ruach Studio Discussion #7: https://github.com/igrbible/Ruach_Studio/discussions/7 · CHANGELOG 2.0.7, HERESY 2380

<a id="note-20"></a>**20.** Ruach Studio README, "What it downloads": https://github.com/igrbible/Ruach_Studio#readme

<a id="note-21"></a>**21.** Ruach Studio on Windows 11: https://github.com/igrbible/Ruach_Studio/blob/main/INSTALL_WINDOWS.md

<a id="note-22"></a>**22.** Comfy-Org/ComfyUI #17697: https://github.com/Comfy-Org/ComfyUI/issues/17697

<a id="note-23"></a>**23.** jplenio/Plenio-Music-Production-System #33: https://github.com/jplenio/Plenio-Music-Production-System/pull/33

<a id="note-24"></a>**24.** pytraveler/YuE2-ComfyUI v0.16.0: https://github.com/pytraveler/YuE2-ComfyUI/releases/tag/v0.16.0

<a id="note-25"></a>**25.** Ruach Studio Discussion #6: https://github.com/igrbible/Ruach_Studio/discussions/6

<a id="note-26"></a>**26.** YuE2-VAE-RS paper on Zenodo: https://doi.org/10.5281/zenodo.24167962

<a id="note-27"></a>**27.** Ruach Studio: https://github.com/igrbible/Ruach_Studio · https://ruachstudio.art

<a id="note-28"></a>**28.** Awesome YUE2: https://github.com/igrbible/Awesome-YUE2
