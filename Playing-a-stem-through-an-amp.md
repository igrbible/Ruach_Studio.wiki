# Playing a stem through an amp

*A mini-guide for Ruach Studio 2.1.0-rc3 and later · the tip of the week.*

A generated guitar or bass often sounds right in its notes and polite in its tone. Since 2.1.0-rc3 the Refiner can play that stem through a capture of a real amp, pedal or rig made with Neural Amp Modeler (NAM), the way it plays a piano part through Pianoteq. The take itself is never touched: the amp's sound comes out as a lane of its own in the DAW, or as a new version of the stem.

## Before you start

- The ten captures that come with the Studio (guitar amps, a bass amp, a pedal and a rig, each by its author under MIT) are Engine → Models' part *NAM amps*, 3 MB. A new install brings them; on an older one, the step says they are missing and offers a button to that part.
- The step works on a stem, so the take needs its stems first.

## Steps

1. In the Refiner, pick the take and run **Stems** on it, if it has none yet.
2. Open the **Amp (NAM)** step and choose the stem: the guitar or the bass.
3. Pick a capture from the list. The list is grouped by kind, and each capture shows its gear, who captured it and its licence.
4. Leave **Cabinet** on *Auto*. It adds the generic cab only after the guitar amp heads, which were captured without a speaker. Pedals, the bass amp, the rig and your own captures stay as they are.
5. Set **Drive** for how hard the stem hits the amp, and **Dry/wet** for how much of the amp you hear. With **Output** at zero, the stem keeps its place in the mix at any dry/wet.
6. Run it, and hear the new lane in the DAW or the new version in **Compare all** beside the dry stem.

## Your own captures

- **Add capture…** in the step takes a `.nam` file from your computer. The lab checks that the step can play it and keeps it under `user/nam/` with a safe name. If it cannot play the file, it says why in words.
- A `.nam` you copy into `user/nam/` yourself works too: the list reads that folder each time you open the step.
- Use captures you made yourself, or ones whose authors allow it, and keep their licence in mind when you publish the song.

## Good to know

- The capture runs on the processor, each channel in its own pass, so no card is held while it plays.
- A capture made with a part of NAM the Studio does not read yet is listed dimmed, with the reason beside it.
- A silent stem, or a capture that gives no sound, leaves a sentence saying so, never an empty take.

The whole step, every knob: the Studio's guide (F1) › Refiner › The Steps › *Amp (NAM)*. What else came with this candidate: [Ruach Studio 2.1.0-rc3](Ruach-Studio-2.1.0-rc3).
