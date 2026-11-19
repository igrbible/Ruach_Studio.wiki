# Negative prompting, or how not to prompt in YuE2

*Читать по-русски: [Негативный промптинг, или как не нужно промптить в YuE2](Negative-prompting-or-how-not-to-prompt-in-YuE2-ru)*

*Ruach Studio · 18 November 2026. A short article with one probe under it: 75 blind takes, rated by ear.*

> Name what you want, never what you do not. A short style, the lead instrument first, the right genre for the ensemble you want, and the stems for whatever still slips in. That is the whole method, and the rest of this page is why.

## The habit we are leaving behind

The sound services taught a way of prompting: a long style piled with instruments, effects and production words, and then a tail of «no this, no that, without the other». Many people bring that habit to YuE2. It does not make a song cleaner; it chokes it.

Viktor Zhuromskyy, the Studio's author, put it plainly after hearing the probe below: keep the style short and do not overload it with instruments and effects; YuE2 on its own is a very clean model, and the chance that it adds an instrument you did not expect is tiny; a genre tag pulls in the instruments usual in that genre; negative tricks choke the vocal line, and the model slurs as if someone had stepped on the singer's ear; and if an unwanted instrument does come, take it out of its stem in the DAW rather than force the model at the render. In his words, the time of negative prompts is over for DiT-era models.

So the Studio no longer offers or teaches negative prompting anywhere. In 2.0.9, now in the making, the Writer's instructions carry no «put "No X." sentences at the end» advice, the spoken-word recipe no longer says «Absolutely no singing», the Instrumental switch puts `Instrumental,` in front of the style and appends nothing (it used to add «no vocals, no singing, no choir, no spoken words»), and the instruments cheat-sheet's presets lost their «no …» words.

## The probe

On 18 November 2026 the Studio sang 75 blind takes on three cards:

- a piano ballad (`piano ballad, female vocal, tender, emotional, slow tempo, intimate`), 6 seeds, the tails aimed at guitar, drums and ambient drones;
- a fingerpicked guitar ballad (`fingerpicked acoustic guitar ballad, male vocal, warm, intimate, slow tempo`), 4 seeds, the tails aimed at drums, piano and synth pads;
- a flamenco instrumental (acoustic guitar, rasgueado, percussive slaps on the body), 5 seeds, the tails aimed at vocals, singing, choir and spoken words.

Each seed was sung five times with the same music seed, sound seed and lyrics. Only the end of the style changed: the plain style, then the same unwanted instruments written four ways: `-guitar`, `no guitar`, `avoid guitar`, `without guitar`. The negative words never named the lead instrument the style asks for: they aimed only at what might leak in. The takes were lettered blind, and an ear rated 51 of the 75 without knowing which tail was which.

| Tail | Takes rated | Clean of the unwanted sound |
|---|---|---|
| plain style | 10 | 2 |
| `-x` | 10 | 2 |
| `no x` | 10 | 4 |
| `avoid x` | 11 | 0 |
| `without x` | 10 | 0 |

## What it shows

**The plain style already lets things in.** The guitar ballad brought drums, synth pads or a piano on 2 of its 4 seeds; the flamenco instrumental brought a vocal or choral drone on all 5. That is the honest baseline, and it is what a negative tail would have to fix.

**No tail fixes it.** `no x` came out clean on 4 takes against the plain style's 2: too few to call it a cure. `avoid x` and `without x` let the unwanted sound in on every seed of the two cards heard whole, so they may even call up what they name. The minus form did no better than the plain style.

**The words cost the song.** With a negative tail the singing is choked and the diction slurs. The verdict by ear: this does not work, at all.

**One more thing the ear heard.** A voice over one solo instrument comes out thinner than over an ensemble that carries it. The lyrics suffer on a lone instrument too, so a «just piano and voice» style is a choice with a price.

## How to prompt instead

1. **Keep the style short.** Aim at 200 characters without spaces, never more than 400 (past 800 the Studio refuses to sing). A short style sings clean; a long one blurs the composition.
2. **Choose the genre for its ensemble.** A genre's name brings the instruments usual in that genre: a rock ballad brings drums and an electric guitar, a chamber piece brings strings, a trap beat brings 808s. When you do not want what a genre brings, choose a genre that does not bring it rather than forbid it.
3. **Name the lead first.** The instrument named first takes its place in front; the voice and two or three companions follow it.
4. **Let the lyrics carry the form.** The arrangement belongs to the lyrics' section tags (`[Intro]`, `[Verse]`, `[Chorus]`, `[Interlude]`, `[Outro]`), not to sentences in the style.
5. **Give the voice an ensemble.** Unless you truly want one instrument alone, give the lead some company: a rhythm section, a pad, strings.
6. **Change the seed, not the words.** An instrument comes in where the model's training says the song wants it, and the seed decides much of that. Hear several seeds before you rewrite the style.
7. **Mute it afterwards.** An unwanted instrument that still comes is caught in the Refiner's stems and muted in the DAW. Do not force the model at the render.

### Two styles, before and after

| Instead of | Write |
|---|---|
| `piano ballad, female vocal, tender, emotional, slow tempo, intimate, no guitar, no drums, no ambient drones` | `piano ballad, female vocal, tender, emotional, slow tempo, intimate`, then another seed if drums come, or mute the drum stem |
| `Instrumental, flamenco guitar, rasgueado, no vocals, no singing, no choir, no spoken words` | `Instrumental, acoustic flamenco guitar, rasgueado, percussive body slaps, trance-like pulse`, and if a vocal drone comes, mute the vocal stem in the Refiner |

## In the Studio (2.0.9)

- The Musician's guide (F1 → Musician) has the stop **Negative Prompting, or How Not to Prompt**, in all twelve languages.
- The Writer and the idea writer are told the positive way: name what should sound, choose the genre for its ensemble, the lead first, never «no …», «without …», «avoid …» or minus words, and an unwanted instrument to the stems.
- The Refiner splits a take into stems; the DAW mutes the one you do not want.

Ruach Studio: [github.com/igrbible/Ruach_Studio](https://github.com/igrbible/Ruach_Studio) · [ruachstudio.art](https://ruachstudio.art) · [Discussions](https://github.com/igrbible/Ruach_Studio/discussions)
