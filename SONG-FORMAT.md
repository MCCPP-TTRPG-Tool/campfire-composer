# The `.campfire` song format

A `.campfire` file is plain JSON. You can write one yourself, or ask an AI to, then use **Open** in Campfire Composer.

**Try this:** give your AI this page and say, for example, "Write me a calm 8-bar tavern tune as a `.campfire` file."
A complete example that loads and plays: [fireside-walk.campfire](fireside-walk.campfire).

## The outline

```json
{
  "format": "campfire-composer",
  "version": 1,
  "song": {
    "version": 1,
    "name": "My tune",
    "bpm": 96,
    "swing": 0,
    "key": "A",
    "scale": "minor",
    "stayInKey": true,
    "tracks": [
      { "id": "t_tune", "name": "Melody", "instrument": "gm:flute",
        "volume": 0.75, "pan": 0, "mute": false, "solo": false, "layer": 1,
        "octave": 5, "color": "#d9a35a", "view": "piano" }
    ],
    "sections": [
      { "id": "s_camp", "name": "Camp", "bars": 1, "mood": "calm",
        "clips": { "t_tune": [ { "s": 0, "p": 69, "l": 8, "v": 0.75 },
                               { "s": 8, "p": 72, "l": 8, "v": 0.75 } ] },
        "clipsB": null, "showing": "A" }
    ],
    "arrangement": ["s_camp", "s_camp"]
  },
  "samples": {}
}
```

## Rules

- `format` must be exactly `campfire-composer`.
- Include **every field shown** for each track and section. The app does not check them all, so a missing one may misbehave instead of showing an error.
- Each `id` is a short name you choose. Keys in `clips` must match track ids. Names in `arrangement` must match section ids.
- `arrangement` is the play order. A section can appear more than once.
- Leave `samples` as `{}`. It holds recorded or uploaded sounds.

## Notes

Each note is `{ "s": start, "p": pitch, "l": length, "v": loudness }`.

| Field | Meaning |
|---|---|
| `s` | Start, in 16th-note steps from the beginning of the section. One bar is 16 steps. |
| `p` | Melody tracks: MIDI note number (60 is middle C). Drum tracks: a row number, below. |
| `l` | Length in steps. |
| `v` | Loudness from 0 to 1. |

Keep `s` below `bars × 16`.

## Instruments

**Drum kits:** `kit:acoustic`, `kit:electronic`, `kit:chip`, `kit:lofi`. Set `"view": "pads"`.

| Row | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Sound | kick | snare | clap | hat | open hat | low tom | high tom | crash | rim | shaker | cowbell |

**Sound effects kit:** `kit:sfx`, rows 0 to 10: coin, jump, laser, powerup, hit, explosion, blip, heal, whoosh, magic, error.

**Sampled instruments** (`gm:` plus a name), for example:

- Keys: `acoustic_grand_piano`, `harpsichord`, `accordion`, `church_organ`
- Mallets: `music_box`, `kalimba`, `glockenspiel`, `marimba`
- Strings: `violin`, `cello`, `string_ensemble_1`, `orchestral_harp`, `fiddle`
- Winds: `flute`, `recorder`, `ocarina`, `pan_flute`, `oboe`, `whistle`
- Plucked: `acoustic_guitar_nylon`, `banjo`, `koto`, `sitar`
- Bass (set `"view": "bass"`): `acoustic_bass`, `electric_bass_finger`, `fretless_bass`
- Other: `choir_aahs`, `timpani`, `taiko_drum`, `french_horn`, `trumpet`

All 128 names are listed in `js/instruments.js`.

**Built-in synths** (`synth:` plus a name): `square`, `pulse`, `triangle`, `saw`, `sine`, `softpad`, `pluck`, `bell`, `subbass`, `wobble`, `acid`, `brass`, `organ`, `strings`, `blip`, `wind`.

## Song settings

- `key`: `C`, `C#`, `D`, `D#`, `E`, `F`, `F#`, `G`, `G#`, `A`, `A#` or `B`.
- `scale`: `major`, `minor`, `harmonicMinor`, `dorian`, `mixolydian`, `lydian`, `phrygian`, `majorPent`, `minorPent`, `blues` or `chromatic`.
- `mood`: `calm`, `tense` or `intense`.
- `layer` (on a track): `1` plays in every section, `2` in tense and intense ones, `3` in intense ones only.
- `swing`: `0` is straight.
