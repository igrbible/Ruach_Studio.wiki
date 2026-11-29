# One instrument from your own score

*A mini-guide for Ruach Studio 2.1.0-rc4 and later · [по-русски](One-instrument-from-your-own-score-ru).*

You have a MIDI file or a WAV of the drums or a bass, and you want the Studio to make one instrument from that score: not a whole song, just that part played by a kit or a bass you choose. The model itself (YuE2) sings whole songs, so this is the work of the DAW and its MIDI orchestra, and the model is not asked at all.

## What can play it

- **The MIDI orchestra** (sfizz and FluidSynth): about 3,800 sampled patches, plus the whole General MIDI bank GeneralUser GS.
  - **Drum kits:** DrumGizmo (DRS and Muldjord), Naked Drums, SM Drums, Big Rusty, Swirly, Unruly, Virtuosity, retro drum machines, body percussion.
  - **Basses:** Rickenbacker 4001, a double bass and about ten Karoryfer basses.
  - **Everything else:** guitars, strings and winds (VSCO 2, Sonatina), organ, mandolin, marimba, steel drum, erhu, saxophones, tuba.
- **Layer** in the DAW: any of the 88 banks of the shelf under the song, ambiences and our duduk and shofar among them.
- **Bank Builder** in the Trainer: an SFZ instrument of your own, made from your own recordings.
- **Pianoteq, Organteq and Airteq**, if they are installed on your machine, and **NAM amps** for a guitar or a bass ([Playing a stem through an amp](Playing-a-stem-through-an-amp)).
- **MuScriptor**: turns a recording into MIDI, the drums included.

## From your own MIDI file

1. Open a take in the DAW. If there is no song yet, bring the MIDI file in alone: **Import** in the Library takes `.mid` and `.midi` too, and the take it makes has the file's parts as its lanes.
2. Press **MIDI…** in the DAW's bar and pick the file.
   - Each part becomes a lane of the take. A part is a track with its instrument; the drums come from channel 10.
   - Each lane is named by its track, or by its General MIDI family (`midi_bass`, `midi_drums`…).
   - The General MIDI bank plays it at once, with every note and its velocity as written. The file's tempo map is followed, tempo changes included.
   - Notes past the end of the take are cut, and the bar says how many.
3. Right-click the lane's name → **Its devices in the console** → **MIDI orchestra**. It offers instruments by the lane's family: kits for the drums, basses for a bass. Pick one.
   - **instead** gives the lane that sound as a new version;
   - **over** lays it on top of the lane;
   - **an octave up** or down doubles it.
4. Step through the lane's versions as it plays. **Bounce in place**, or **Mix** with **+stems**, gives you that one instrument as a file.

The orchestra plays from the notes as written in your file. It never hears them again through MuScriptor, so nothing is lost or guessed on the way.

## From a recording (WAV)

1. **Import** the WAV in the Library: a drum loop, a bass line.
2. Open it in the DAW and press **Split into lanes**, with four stems: the drums land on the drums lane, the bass on the bass lane.
3. On that lane, open **MIDI orchestra** in the console as above. It first hears the notes with MuScriptor (Engine → Models → **Sound to MIDI**), then plays them with the instrument you pick, each note as strong as it was played.
4. **Bounce in place** for the file.

In 2.1.0-rc3 this path works too: there the split is made in the Refiner's **Stems** step, not from the DAW.

## Good to know

- The MIDI lanes and the orchestra render on the processor, so no card is held while they play.
- A kit or an instrument of your own: build it in the Trainer's Bank Builder from your recordings, and it joins **Layer** and the MIDI orchestra.
- A MIDI file brought into the score (MIDI → Import…) is something else: it becomes the melody that a whole song is sung on, not one instrument.

Every button and every option is in the Studio's guide (F1) › *The DAW: Stems on Lanes* › *One instrument from your own MIDI file* and *One instrument from a recording*.
