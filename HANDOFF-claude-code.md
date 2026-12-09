# Campfire Composer — implementation handoff for Claude Code

> **Working document — not part of the app. Do not merge into `main` or include it in a pull request.**
> Owner: **Lunalyze**. She has approved these contributions. Open PRs against `main`; never push to `main`.
> Work only from this file. Do not read, quote, or publish `REVIEW-2026-12-08.md`: it contains third-party private context that must not leave the contributor's machine.

**Repo:** `https://github.com/lunalyze-avc/campfire-composer`
**Default branch:** `main`
**Basis:** commit `5797052`. Line numbers may drift; find code by the function names below.
**What this is:** four small, independent PRs, plus two owner-gated follow-ups and one backlog item that must **not** be implemented in this batch.

---

## 0. Mission

Implement the fixes that are already specified and verified. Keep each PR small, self-contained, and easy for a non-author to review. Do not expand scope, refactor, reformat, or add dependencies. If you find another problem, write it in the PR description (or a separate issue) instead of fixing it.

The owner has her own list of fixes. These are proposals, not a takeover. If a product choice is genuinely hers, **stop and ask in the PR**; do not guess.

**Deliver in this order:**

| # | Branch | PR title | Files | Size | Depends on |
|---|---|---|---|---|---|
| 1 | `fix/game-pack-mix` | Render game-pack loops and stems at the same layer level | `js/export.js` | XS | — |
| 2 | `fix/midi-export-parity` | Make MIDI export match the audible song | `js/export.js` | S–M | — (rebase after #1) |
| 3 | `fix/autosave-honesty` | Make autosave report failure honestly | `js/storage.js`, `js/ui-core.js` | S | — |
| 4 | `docs/export-contents` | Document what each export contains | `README.md`, `js/ui-modals.js` | XS | after #1–#2 |

**Owner-gated follow-ups (do not open without a yes):**

- `fix/midi-programs-cc` — synth/user program mapping and CC7/CC10 for MIDI (§8.1).
- `chore/gitattributes` — line-ending policy (§8.2). Do not mix with functional PRs.

**Backlog (spec only; do not implement):** MIDI import (§9.1), text/announced note grid (§9.2), cancellable export (§9.3), `navigator.storage.persist()` (§9.4).

---

## 1. Project orientation

### 1.1 What it is

A static single-page app. No `package.json`, bundler, test runner, CI, or build step. `index.html` loads classic `<script>` IIFEs in a fixed order; each attaches to `window.CC`. There are 128 sample packs in `samples/` (roughly 0.55–1.02 MB each) loaded on demand as `<script>` tags.

The audio path is shared: `export.js:renderPlan` builds the same `CC.mix.buildGraph` that live playback uses. **Do not fork or replace that path.**

### 1.2 How to run

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

`file://` may work, but a local server is safer for sample loading and the audio context.

### 1.3 File map

| File | Role |
|---|---|
| `index.html` | Shell, script load order, ARIA landmarks, modals, toasts |
| `js/engine.js` | Audio context, mixer graph, scheduler, event bus (`CC.events`), `CC.mix` |
| `js/instruments.js` | Catalog, sample loading, synths, `GM_PROGRAM`, `GM_DRUM_NOTE`, `kitRows`, `LEVEL` |
| `js/song.js` | Song model, presets, generators, undo history, `normalize` |
| `js/generate.js` | One-click re-rolls (`CC.gen`) |
| `js/export.js` | Offline render, WAV/MP3/MIDI/ZIP, stems, game pack |
| `js/storage.js` | Autosave, IndexedDB library, `.campfire` save/open |
| `js/ui-core.js` | `ui.edit`, save-state label, modals, toasts, undo/redo |
| `js/ui-modals.js` | Export dialog, help, settings, credits |
| `js/ui-editor.js` | Canvas note grid (keyboard + pointer editing) |
| `js/ui-side.js` | Side panels, Code Lab |
| `js/wave.js`, `js/lanes.js`, `js/layout.js`, `js/theme.js`, `js/theory.js`, `js/ui-panels.js`, `js/ui-surface.js` | Waveform, lane ruler, responsive layout, theme/contrast, theory, panels, performance surface |
| `js/lib/lame.min.js` | Vendored MP3 encoder |
| `samples/*.js` | GM sample packs (do not edit) |

### 1.4 Data model (memorise this)

```js
song = {
  version, name, bpm, swing, key, scale, stayInKey, layersFollowMood,
  masterVolume, tracks, sections, arrangement, states, samples
}

section = {
  id, name, bars, mood: 'calm' | 'tense' | 'intense',
  clips: { [trackId]: [note] }, clipsB: null | { ... }, showing: 'A' | 'B'
}

note = { s, p, l, v }
// s = step, 0 .. bars*16-1   (16 steps per bar, fixed 4/4)
// p = MIDI note (melody) or row index (drums)
// l = length in steps (>=1)
// v = velocity 0..1

track = {
  id, name, kind: 'melody' | 'drums', instrument,
  volume, pan, mute, solo, layer: 1 | 2 | 3,
  fx, octave, color, view, rowSamples, synth?
}
```

- `activeClips(section)` returns `clipsB` when `showing === 'B'` and it exists, else `clips` (`song.js:46`).
- `newSection(name, bars, mood)` and `newTrack(song, instrumentId, name)` are the constructors (`song.js:30–45`).
- Drum instruments are any id starting with `kit:` (`song.js:35`). `kit:sfx` is also `kind: 'drums'`.
- Undo is whole-song JSON snapshots, max 300 (`song.js:504–520`).

### 1.5 The one architectural rule

**Live playback and offline export share one graph.** `renderPlan` calls `CC.mix.buildGraph` and `CC.mix.applyMix` (`export.js:11–48`, `engine.js:101+`). PR 2 changes **only** the separate MIDI writer; it must not touch `renderPlan`, `renderLoop`, `wav`, `zip`, or the live scheduler.

---

## 2. Ground rules (non-negotiable)

1. **No build system, bundler, framework, TypeScript, npm dependency, test framework, or CI.** The app is deliberately zero-build.
2. **Match the surrounding style.** 2-space indent, semicolons, single quotes, `const`/`let`, arrow functions where the file uses them, classic IIFE (`(function (CC) { ... })(window.CC);`). No tabs.
3. **Do not reformat.** Change only the lines you need. `git diff --stat` must show only the intended files and a small number of lines.
4. **Preserve CRLF.** The repo stores CRLF. If a whole file shows as changed, you normalised the line endings: revert and redo. Check with `git diff --stat` and `git diff --ignore-all-space`.
5. **One concern per PR.** No drive-by cleanups, renames, or dependency updates.
6. **Do not touch audio for non-audio PRs.** For PR 1/3/4, a WAV exported before and after must have the same hash (or state why not).
7. **Do not add or change a LICENSE.** The repo has none. The owner's licensing decision is separate; the in-app Help already documents the sample/soundfont terms.
8. **Do not copy code or text from other repositories.** No external source.
9. **Keep the UI copy plain and friendly.** Match the existing tone ("Saving…", "Not saved — download a copy"), not enterprise wording.
10. **Preserve accessibility.** Keep ARIA live regions, labels, focus traps, and keyboard paths. If you add a control, label it.
11. **Do not include working documents in app PRs.** `REVIEW-2026-12-08.md` and this file are not part of the app. `git add` only the files named in each spec.
12. **Do not claim a test you did not run.** If you cannot run a DAW, a screen reader, or a phone, say so in the PR.

---

## 3. How to verify (general)

Before opening any PR:

```bash
git diff --check                 # no whitespace errors
git diff --stat                  # only expected files, small line counts
git diff --ignore-all-space      # confirm no accidental reformat
```

- **No whitespace-only diffs.** If `--ignore-all-space` shows nothing but `--stat` is large, you changed line endings.
- **WAV regression check:** before the change, export a short WAV (or a pack) and keep the hash; after, export the same song and compare. For PR 2 this proves the MIDI work did not touch audio.
- **Manual browser pass:** Chrome or Edge, plus one second browser if available. Check the console for errors.
- **Report exactly what you ran.** In the PR: `[x]` for run, `[ ]` for not run, with a one-line reason.

**Evidence rule:** an implementation must not grade itself. For MIDI, use an independent SMF parser (not `midi()` comparing to `midi()`). For stems, sum the files and compare to the loop numerically, or run the DAW null test. If you cannot run the independent check, say so.

---

## 4. PR 1 — Game pack: loops, stems, and `music.json` must describe the same audio

### 4.1 Problem (verified in the current code)

In `exportGamePack` (`js/export.js:226–266`):

- The section loop is rendered with no level: `renderLoop(song, [s.id])` (`:237`). Inside `renderPlan`, that becomes `moodLevel(section.mood)` when `layersFollowMood` is on (`:28`).
- Every stem is rendered with `{ solo: t.id, level: 3 }` (`:245`), i.e. all layers.
- `entry.stems` includes only unmuted tracks with notes in that section (`:243`).
- `meta.layers` includes every track, muted or not (`:257`).

So for a calm section with layer-2/3 parts, the shipped loop is the calm mix but its stems contain the intense layers. Summing stems does not reproduce the loop. `music.json` can list a layer with no stem file.

### 4.2 Change (recommended: one level per section, all layers when stems are present)

In `exportGamePack`, compute one level per section and use it for both the loop and its stems:

```js
// If stems are included, render the loop with all layers so the stems sum to it.
const level = stems ? 3 : (song.layersFollowMood ? M().moodLevel(s.mood) : 3);
const buf = await renderLoop(song, [s.id], { level });
```

Then, inside the stem loop:

```js
const sb = await renderLoop(song, [s.id], { solo: t.id, level });
```

Why `stems ? 3`? A pack with stems is for an engine that fades layers itself; the loop should be the full mix so the stems sum to it. If `stems` is false, keep the mood level so the loop matches what the user hears in the app.

Also, in the same function:

- Add `schemaVersion: 1` and `layersFollowMood: !!song.layersFollowMood` to `meta`.
- Add `mixLevel: level` to each section `entry`.
- Filter `meta.layers` the same way as `entry.stems`:

```js
meta.layers = song.tracks.filter(t => !t.mute).map(t => ({
  id: t.id,
  track: t.name,
  layer: t.layer || 1,
  playsFrom: ['', 'calm', 'tense', 'intense'][t.layer || 1]
}));
```

- Add `id` and `layerNumber` to each `entry.stems` item (keep the existing `track`, `layer`, `file` fields for compatibility).
- In `packReadme` (`:268–287`), add one sentence:

```
Stems are rendered with all layers, and the section loop uses the same mix,
so playing all stems together reproduces the section loop.
```

Optional but nice: only include the `stems/` line when `meta.sections.some(s => s.stems.length)`. Do not make this a separate refactor.

### 4.3 Acceptance criteria

- [ ] With `stems: true` and `layersFollowMood: true`, every loop and its stems use the same `level`.
- [ ] `music.json` contains `schemaVersion: 1`, top-level `layersFollowMood`, and per-section `mixLevel`.
- [ ] `meta.layers` excludes muted tracks and each entry has `id`, `track`, `layer`, `playsFrom`.
- [ ] Every stem listed in `entry.stems` exists in the ZIP; every muted track is absent from both `entry.stems` and `meta.layers`.
- [ ] With `stems: false`, the loop still uses the mood level (unchanged from before).
- [ ] `exportStems` (the standalone "Separate instrument stems" export) is untouched: it already renders `level: 3` (`:219`).
- [ ] The pack README explains the stem mix.
- [ ] No audio change when `stems: false`.

### 4.4 How to test

1. Make a song with `layersFollowMood: true`, a **calm** section, and a layer-3 track with notes in that section.
2. Export the game pack with stems.
3. Open `music.json`: confirm `schemaVersion`, `layersFollowMood`, per-section `mixLevel: 3`, filtered `layers`, and stems.
4. Compare the ZIP listing with `entry.stems`: every file exists; muted tracks are absent.
5. Null test (preferred): import the loop and all stems into a DAW, invert the stems bus, sum with the loop. It should cancel to near-silence (not digital zero: 16-bit rounding and the master path). If it does not cancel, the per-track graph is not linear somewhere; investigate before shipping.
6. Numeric alternative if no DAW: write a throwaway script that parses the 16-bit PCM WAVs, sums the stems, and reports the RMS/max difference against the loop. Report the numbers in the PR. Do not commit the script unless the owner wants it.
7. Repeat with `stems: false`: the loop should match the in-app calm mix.

### 4.5 Risks and scope

- All-layer loops are louder/denser than the calm in-app mix. That is the point for an engine pack, but document it.
- If the owner prefers the other policy (loop and stems both at the section's mood level), that is a valid choice — but then higher-layer stems are silent/missing, which defeats adaptive music. Surface the choice in the PR.
- Summing stems may not be bit-exact because each stem goes through the master path separately. Test for cancellation, not equality.
- Do **not** change `exportStems`, `renderPlan`, or `renderLoop` in this PR.

### 4.6 PR description (fill in the real test results)

```markdown
## What this does
Renders a game-pack section loop and its stems with the same layer level, so the stems add up to the loop and `music.json` describes the files that exist.

## Why
Right now the loop is rendered at the section's mood level, but each stem is rendered with all layers. In a calm section with intense layers, the shipped mix is inconsistent, and `music.json` lists muted tracks with no stem file.

## Changes
- `js/export.js`: one `level` per section, used by the loop and its stems.
- `js/export.js`: `schemaVersion`, `layersFollowMood`, per-section `mixLevel`; `meta.layers` filtered like `stems`; stem entries get `id`/`layerNumber`.
- `js/export.js`: one sentence in the pack README.

## How I tested
- [ ] Exported a calm section with a layer-3 track and stems; checked `music.json` and the ZIP listing.
- [ ] DAW null test (or numeric stem-sum check): <result>.
- [ ] `stems: false` still uses the mood level.
- [ ] WAV hash of a normal export unchanged.

## For a human
The pack used to ship a "calm" loop next to stems that still contained the intense layers, so a game developer could not reproduce the loop by playing the stems. Now the loop and stems use the same mix. If you would rather the loop always match the calm in-app mix, say so and I will switch the policy.

## Product choice for Lunalyze
For a pack with stems I chose **all layers** so the stems sum to the loop. The alternative is mood-level stems; I do not recommend it for adaptive music.
```

---

## 5. PR 2 — MIDI export should be a faithful score of the audible song

### 5.1 Problem (all verified by reading the code)

The audio path computes each onset as `t0 + n.s * sd + swingOffset(S, n.s)` (`export.js:39`). The MIDI path computes `(b + n.s) * TPS` (`export.js:153`). Because it re-implements timing, selection, channels, and instrument mapping, it has drifted:

1. **Swing is ignored.** Audio delays odd 16th steps by `swing * 0.5 * stepDur` (`engine.js:33`); MIDI writes straight ticks. A shuffled song exports straight.
2. **Mute/solo is ignored.** Audio gates each track through `trackAudible` (`engine.js:94–99`); MIDI loops over every track (`export.js:136`) and never checks `mute`/`solo`. Muted parts come back; a solo exports the whole band.
3. **The SFX kit becomes nonsense.** `kit:sfx` rows are `coin, jump, laser, …` (`instruments.js:164–167`). `GM_DRUM_NOTE` only covers the 11 drum rows (`:175`), so the fallback `60 + n.p` (`export.js:151`) turns game sounds into arbitrary GM percussion on channel 9.
4. **Channels collide.** `(melodicCh === 9 ? ++melodicCh : melodicCh) % 16` (`export.js:138`) wraps after 16 melodic tracks; the 16th lands back on channel 0 and the 25th on channel 9. More than 15 melodic tracks cannot fit.

Two things are **not** defects and must stay:

- MIDI velocity does not include the app's `LEVEL` compensation (`instruments.js:553`). That is correct for a score; the receiving synth has its own level response.
- Master EQ and reverb are not in the MIDI. The dialog says "The notes only" (`ui-modals.js:308`). Keep that promise.

### 5.2 Change (core parity only)

In `midi(song, plan)` (`js/export.js:117–163`):

**a. Compute the audible set once.**

```js
const anySolo = song.tracks.some(t => t.solo);
const audible = song.tracks.filter(t => !t.mute && (!anySolo || t.solo));
```

Use `audible` instead of `song.tracks` for the track loop. Do **not** filter by `layer`/mood: exporting all layers is normal for a DAW score, and stripping them loses data. Document this.

**b. Apply swing to note-on and note-off, preserving duration.**

```js
const swingSteps = (n.s % 2) ? (song.swing || 0) * 0.5 : 0;
const on = Math.round((b + n.s + swingSteps) * TPS);
const off = Math.max(on + 1, on + Math.round((drums ? 1 : n.l) * TPS) - 1);
```

Use `n.s` parity (not `b + n.s`) to match `swingOffset(S, n.s)` in the audio. Shifting both on and off preserves note length; shifting only the on would shorten swung notes. Clamp `off` so a one-step note is at least one tick.

**c. Assign channels from a fixed table.**

```js
const MELODIC_CHANNELS = [0, 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15];
let melodicIndex = 0;
// inside the track loop:
const ch = drums ? 9 : MELODIC_CHANNELS[Math.min(melodicIndex, MELODIC_CHANNELS.length - 1)];
if (!drums) melodicIndex++;
```

After the 15th melodic track, share channel 15. Add one text meta event in the first affected chunk: `More than 15 melodic tracks; extra tracks share channel 15`. Never put a melodic track on channel 9. Do not use `% 16`.

**d. Skip unmapped drum rows and explain.**

```js
let omitted = 0;
// per note, drums:
const rowId = rows[n.p] && rows[n.p].id;
const key = CC.instruments.GM_DRUM_NOTE[rowId];
if (key === undefined) { omitted++; return; }
```

After the track's notes, if `omitted > 0`, add one text meta event (`0xff 0x01`):

```
<count> note(s) omitted (no General MIDI drum equivalent)
```

This covers `kit:sfx` and any unmapped row. Keep the track chunk (with its name and the marker) so a DAW shows why it is empty.

**e. Keep the file shape.**

Format 1, PPQ 480, tempo track, 4/4, section markers, note-off order before note-on at the same tick. Keep `midi()` as the single MIDI writer used by the game pack (`:261`).

### 5.3 What not to change in this PR

- Do not add `SYNTH_PROGRAM`, `user:` mapping, or CC7/CC10. That is the owner-gated follow-up (§8.1).
- Do not change `renderPlan`, `renderLoop`, `wav`, `midi`'s callers, or the pack's `song.mid` wiring.
- Do not add a second MIDI exporter.
- Do not change velocity to include `LEVEL`.

### 5.4 Acceptance criteria

- [ ] Muting a track removes its note events from the `.mid`.
- [ ] Soloing a track exports only that track's notes (drums only if soloed).
- [ ] Swing moves odd 16th onsets by `swing * 0.5` steps; even steps unchanged; note lengths preserved.
- [ ] `kit:sfx` tracks emit no `60 + row` notes; they get one text marker.
- [ ] With 16 melodic tracks, channels are 0–8 and 10–15, then 15; channel 9 is never melodic.
- [ ] Empty audible tracks still produce a named chunk (or are deliberately filtered — state which).
- [ ] Format 1, PPQ 480, tempo and 4/4 time signature unchanged.
- [ ] WAV/MP3 export hash is unchanged (MIDI-only PR).
- [ ] The implementation is checked with an independent SMF parser, not `midi()` against itself.

### 5.5 How to test

**Required manual checklist** (export from the browser, then inspect with the independent parser and a DAW):

| Case | Expected |
|---|---|
| Mute a track | No note events for it in the `.mid` |
| Solo a track | Only that track's notes (drums still on ch 9) |
| Swing 0 → 0.4 | Odd 16th onsets move +24 ticks (`0.4 × 0.5 × 120`); even steps unchanged; lengths preserved (tempo-independent) |
| `kit:sfx` track | No `60 + row` notes; one marker text event |
| 16 melodic tracks | 15 unique channels (0–8, 10–15); 16th+ share channel 15; channel 9 never melodic |
| Empty track | Named chunk, no note events (or documented omission) |
| Open in FL Studio / Reaper | Names, programs, drums on ch 10, no channel-9 melodic track |

**Independent parser.** Add a small, dependency-free `tools/smf-dump.mjs` (header, track chunks, VLQ, running status, note on/off, CC, program, meta) that prints `track tick type channel key velocity text`. Keep it in `tools/`, never in `index.html`. Run it on the exported file and paste the relevant lines into the PR. If the owner does not want the tool committed, run it locally and do not commit it.

**Optional Node harness.** If you want an automated test, load `js/export.js` in a `vm` with a minimal `window.CC` stub (`CC.mix.stepDur/sectionSteps/swingOffset/moodLevel`, `CC.song.activeClips`, `CC.instruments.GM_PROGRAM/GM_DRUM_NOTE/kitRows`), call `CC.exporter.midi`, and parse the bytes with `tools/smf-dump.mjs`. Mark clearly that the stub mirrors the real maps; the parser is the independent oracle. Do not add dependencies.

**Audio regression.** Export a WAV before and after; compare hashes. They must match.

### 5.6 Risks

- Swing rounding can put a one-step note's off at/before its on; clamp.
- Shared channels make program/CC changes ambiguous; put the warning in the MIDI and the README.
- Omitting SFX may surprise a game developer who heard them in the app; the marker and docs must explain it.
- Do not "fix" velocity with `LEVEL`; it double-compensates on another synth.
- Keep format 1/PPQ 480; no need to change the file structure.

### 5.7 PR description (fill in the real test results)

```markdown
## What this does
Makes MIDI export a faithful score of the audible song: swing, mute/solo, SFX, and channels.

## Why
MIDI re-implements timing and selection instead of reusing the audio path. Swing is dropped, muted tracks come back, the game-SFX kit becomes random GM percussion, and more than 15 melodic tracks wrap onto channels already in use (eventually including the drum channel).

## Changes
- `js/export.js`: audible set from mute/solo; swing on note-on and note-off; fixed channel table; skip unmapped drum rows with a text marker; channel-sharing marker.

## How I tested
- [ ] Mute/solo cases.
- [ ] Swing case (expected +24 ticks at 0.4).
- [ ] `kit:sfx` case (no notes, one marker).
- [ ] 16 melodic tracks (no melodic channel 9).
- [ ] Independent SMF dump output attached.
- [ ] WAV before/after hash identical.
- [ ] Opened in <DAW> (or: not run, no DAW available).

## For a human
The `.mid` used to be a different performance from what you hear. Now it follows the same swing and mute/solo, keeps drums on channel 10, and does not turn game sound effects into random drum hits. It still contains **all layers** even when a section is calm, because a DAW score should have the full arrangement; the MIDI dialog/README will say that.

## Product choices for Lunalyze
- Keep all layers in MIDI (recommended) or filter by mood?
- SFX: omit with a marker (recommended) or map to GM percussion? Most have no honest GM equivalent.
```

---

## 6. PR 3 — Autosave should not claim success it cannot verify

### 6.1 Problem (verified)

The chain:

1. `put()` wraps every write in `.catch(e => console.warn(...))` and resolves (`storage.js:31`).
2. `saveNow()` awaits that and then emits `autosaved` unconditionally (`storage.js:67–68`).
3. `ui.edit` sets the label to "Saving…" (`ui-core.js:49`), and the only listener flips it to "Autosaved" on the event (`:55`).
4. The localStorage write is inside an empty `catch` (`storage.js:66`).
5. If `indexedDB` is missing, `db()` rejects (`:9`), `put` catches it, and the UI still says "Autosaved".

A private window, a denied quota, a corrupted database, or a browser with IndexedDB disabled produces a false assurance. The README already warns that Safari can clear storage (`README.md:12`) and tells users to save a `.campfire` file (`:16`). The UI should say the same thing.

`beforeunload` calls `saveNow` (`app.js:254`), but IndexedDB is asynchronous; only the localStorage write is synchronous. If that fails, the last line of defence is gone.

### 6.2 Change

**`js/storage.js`:**

```js
async function put(store, v) {
  try { await tx(store, 'readwrite', s => s.put(v)); return { ok: true }; }
  catch (e) { console.warn('save failed', e); return { ok: false, error: e }; }
}
```

`storeSample`/`deleteSample` still work; they ignore the return value. Do not change `get`/`del`/`all` in this PR.

```js
async function saveNow(song) {
  if (!song) return { local: false, idb: false };
  if (!song.projectId) song.projectId = CC.song.uid('p');
  const rec = { id: song.projectId, name: song.name, updated: Date.now(), song: JSON.stringify(song) };
  let local = false;
  try {
    localStorage.setItem('cc.autosave', rec.song);
    localStorage.setItem('cc.autosaveTime', String(rec.updated));
    local = true;
  } catch (e) { console.warn('localStorage save failed', e); }
  const r = await put('projects', rec);
  const idb = !!r.ok;
  if (local || idb) CC.events.emit('autosaved', rec.updated, { local, idb });
  else CC.events.emit('autosaveFailed', { local, idb });
  return { local, idb };
}
```

**`js/ui-core.js`:**

```js
let saveFailToast = false;
CC.events.on('autosaved', () => setSaveState('Saved in this browser'));
CC.events.on('autosaveFailed', () => {
  setSaveState('Not saved — download a copy');
  if (!saveFailToast) {
    saveFailToast = true;
    toast('This browser couldn’t save your song. Use Save (Ctrl+S) to keep a copy.');
  }
});
```

Keep the 700 ms debounce (`storage.js:59–60`). Retry on the next edit, not on a timer. Do not auto-download. Do not block editing.

**Optional:** after a successful load, call `navigator.storage.persist()` once, guarded, and ignore refusal. Do not build UI around it (see §9.4).

### 6.3 Acceptance criteria

- [ ] Both stores working: "Saving…" → "Saved in this browser".
- [ ] IndexedDB blocked, localStorage works: "Saved in this browser"; no failure toast.
- [ ] localStorage blocked, IndexedDB works: "Saved in this browser"; no failure toast. Note in the PR that the "Continue" card reads localStorage and may not appear; the song is still under "Your songs" (IndexedDB).
- [ ] Both fail: "Not saved — download a copy" and exactly one toast per session; editing and Save still work.
- [ ] Normal reload still restores via "Continue" / "Your songs".
- [ ] `beforeunload` still calls `saveNow`; do not promise IDB completion.
- [ ] No new dependency; no auto-download; 700 ms debounce unchanged.

### 6.4 How to test

- DevTools → Application → Storage → IndexedDB → delete `campfire-composer` (or block IndexedDB); verify the failure path.
- Fill localStorage to quota (loop `localStorage.setItem` until it throws); verify IDB-only success still says "Saved in this browser".
- Private window; verify the message is understandable and Save still works.
- Stub `indexedDB.open` to throw; verify "Not saved" and one toast.
- Normal path: edit, wait, verify "Saved in this browser"; reload, verify "Continue".
- `beforeunload`: verify the localStorage path still runs.

### 6.5 Risks

- Transient failures can cause a false alarm; retry on the next edit, one toast per session.
- Scary wording for beginners; keep it plain and actionable.
- Safari can evict storage after a successful save; "Saved in this browser" is not durability. The file save remains the backup.
- Do not remove the localStorage autosave; it is the resume path (`app.js:43–49`).
- Do not make the status span a button; if you add a retry button, keep the `aria-live` region separate (`index.html:78`).

### 6.6 PR description (fill in the real test results)

```markdown
## What this does
Makes the autosave label honest: "Saved in this browser" only when a store actually succeeded, and "Not saved — download a copy" plus one calm toast when both failed.

## Why
`put()` swallows the error, `saveNow()` still emits `autosaved`, and the UI flips to "Autosaved". On iPad that matters, because the README already warns Safari can clear storage.

## Changes
- `js/storage.js`: `put()` reports success/failure; `saveNow()` reports localStorage and IndexedDB separately and emits `autosaved` or `autosaveFailed`.
- `js/ui-core.js`: truthful label and one toast per session.

## How I tested
- [ ] IndexedDB denied.
- [ ] localStorage quota full.
- [ ] Private window.
- [ ] Normal reload / Continue.

## For a human
The app used to say "Autosaved" even when nothing was saved. Now it says what actually happened, and if both stores fail it tells you to download a copy. It never blocks editing or downloads a file for you.

## Product choice for Lunalyze
Is "Saved in this browser" the wording you want, or would you prefer "Autosaved (this browser only)"?
```

---

## 7. PR 4 — Document what each export contains

### 7.1 Change

**`README.md`:** add a short section after the export list (keep the existing tone):

```markdown
## What each export contains

- **WAV / MP3** — the full mix, including the master EQ and space/echo.
- **Seamless loop** — the same mix, with the end folded into the start and a loop point stored in the WAV (`smpl` chunk).
- **Stems (ZIP)** — one file per unmuted instrument, all the same length. Stems use all three layers, so they can be faded in an engine.
- **Game-ready pack (ZIP)** — a loop and stems per section, `song.mid`, and `music.json` with tempo, loop points, game states, layer info, and the mix level.
- **MIDI** — the notes only: swing and mute/solo are applied, all layers are included, game SFX are omitted with a marker, and up to 15 melodic tracks get their own channel (extra tracks share channel 15). No EQ, reverb, or per-instrument loudness.
```

**`js/ui-modals.js:308`:** keep the existing MIDI option but add the limitation:

```js
opt('midi', '🎼 MIDI file', 'The notes only, to open in other music software (like FL Studio). No EQ, reverb or instrument loudness.'),
```

**`README.md:7`:** the "Play it:" line has no URL. Verify the GitHub Pages URL is live (fetch it) before adding it. If it is live, use the exact URL; if not, leave the sentence and note it in the PR.

### 7.2 Do not do in this PR

- **Do not change the sound/soundfont credit.** The in-app Help (`ui-modals.js:417–433`) already names FluidR3/Frank Wen and lamejs/LGPL, and the owner confirmed that is the intended provenance page. The README wording ("free to use and share with credit") vs in-app "MIT license" can be harmonised later, after the owner verifies the upstream terms. Do not guess or relabel.
- **Do not add a LICENSE.** That is the owner's decision.
- **Do not change the page title `Campfire Composer (New Look)`** (`index.html:13`) without asking; it is a branding choice.
- **Do not touch `samples/`, `css/`, `icons/`, or the app logic.**

### 7.3 Acceptance criteria

- [ ] The README section is accurate for the current exports after PRs 1–2.
- [ ] The MIDI dialog line is updated, and no other export copy is reworded.
- [ ] The Pages URL is verified live (or the line is left alone and noted).
- [ ] No sound credit or LICENSE change.
- [ ] No code behavior change.

### 7.4 PR description

```markdown
## What this does
Adds a short "What each export contains" section to the README and one limitation line to the MIDI export option.

## Why
The app makes confident claims about exports, but the limits (MIDI has no EQ/reverb/LEVEL; stems use all layers; SFX are omitted) are not written down. This makes the pack and MIDI predictable for a game developer.

## Changes
- `README.md`: export contents and limits.
- `js/ui-modals.js`: one line under MIDI.
- `README.md`: verified Pages link (if live).

## How I tested
- Read it; no code behavior changed.
- [ ] Pages URL fetched successfully (or: not added, URL not verified).

## For a human
This is a docs-only PR so nobody has to guess what is inside a WAV, a stem, or a `.mid`. It does not change how anything sounds.
```

---

## 8. Owner-gated follow-ups (do not open without a yes)

### 8.1 MIDI programs and CC (optional PR 2b)

Only if the owner wants it. Two small additions to `midi()`:

- **Synth programs.** Add a best-effort map in `js/instruments.js` and export it:

```js
const SYNTH_PROGRAM = {
  square: 80, pulse: 80, triangle: 38, saw: 81, sine: 73,
  softpad: 89, pluck: 45, bell: 14, subbass: 38, wobble: 87,
  acid: 87, brass: 62, organ: 16, strings: 50, blip: 80, wind: 75
};
```

Use it for `synth:*`; `gm:*` keeps `GM_PROGRAM`; `user:*` falls back to program 0 (Acoustic Grand Piano). Add a comment: "best-effort GM approximations; audio is unchanged." Surface the map in the PR so the owner can change one entry.

- **CC7/CC10 at t=0.** `[0xb0 | ch, 7, Math.round(volume * 127)]` and `[0xb0 | ch, 10, Math.round((pan + 1) / 2 * 127)]`. CC is channel-wide; if channels are shared, the last track wins. Document that.

Do not include this in the core MIDI PR; it makes review harder.

### 8.2 `.gitattributes` (optional, owner-gated)

The working tree shows CRLF noise on Windows. A `.gitattributes` can help future diffs, but on a CRLF repo it can also create a one-time renormalisation diff. If the owner asks:

- Use `* -text` to freeze the current bytes (safest), **or** a one-time `git add --renormalize .` commit the owner approves.
- Do not mix it with a functional PR.
- Do not rewrite history.

---

## 9. Backlog — specs only, do not implement in this batch

### 9.1 MIDI import, scoped (4/4, 1/16, GM only)

The note model is friendly: `{ s, p, l, v }` (`song.js:31`), and the Code Lab already writes notes that way (`ui-side.js:423–439`). The friction is musical: fixed 4/4/16-step grid (`engine.js:31–34`), GM program/drum guessing (`instruments.js:138, 175`), and no place for CC/bend/tempo maps.

A scoped v1 would: accept `.mid`/`.midi` with a size/note cap; place notes with `step = Math.round(tick / (PPQ / 4))`; group by track/channel; map the drum channel (MIDI channel 10, index 9) through reversed `GM_DRUM_NOTE` and drop unmapped notes with a count; map other channels through reversed `GM_PROGRAM` (fallback piano); write one undo step; import into the current section (or create sections to fit); show a summary. Out of scope: CC, bend, sustain, sysex, tempo maps, odd meters, mid-file program changes, triplets, merging into an existing track.

Do not start this until the owner asks. It is a feature, not a fix.

### 9.2 Text/announced note grid

The canvas grid is keyboard-operable but has no text representation of the notes. A read-only "Notes in this section" list (track, bar, beat, note name, length) plus `aria-live` announcements on add/delete would be a real improvement. This is a UX design decision; do not implement unasked, and do not claim WCAG compliance.

### 9.3 Cancellable export

Export disables the button (`ui-modals.js:315`) and reports progress (`:317`), but large packs can take minutes and there is no cancel. A flag checked between renders and between MP3 blocks is enough; do not build a worker. Later.

### 9.4 `navigator.storage.persist()`

After a successful load, call it once, guarded, and ignore refusal. It reduces eviction risk; it does not replace the honest autosave label (PR 3) or the file save. Do not build UI around it.

---

## 10. PR mechanics

### 10.1 Branches and commits

- Branch from `main`: `fix/game-pack-mix`, `fix/midi-export-parity`, `fix/autosave-honesty`, `docs/export-contents`.
- If you have write access, push the branch to `origin` and open a PR against `main`. If not, fork and open a cross-repo PR. **Never commit to `main`.**
- Commit messages: imperative, scoped, e.g. `fix(game-pack): render loop and stems at one level`, `fix(midi): apply swing and mute/solo`, `fix(storage): report autosave failures`, `docs: list export contents`.
- Keep commits logical; 1–3 per PR is fine.
- Rebase on `main` before opening; do not force-push after review without asking.
- PR 1 and PR 2 both touch `js/export.js` on different lines. If PR 1 is still open when you start PR 2, base PR 2 on `main`, then rebase after #1 merges — or stack it on the PR 1 branch if that is easier for the owner to review. Do not let the two branches drift.

### 10.2 PR body

Every PR must contain:

1. **What this does** — 2–3 sentences.
2. **Why** — the user-visible problem, with file references.
3. **Changes** — file-by-file bullets.
4. **How I tested** — actual results; `[ ]` for anything not run, with a reason.
5. **For a human** — plain-language explanation, no jargon; an ASCII diagram if it helps.
6. **Product choices for Lunalyze** — anything that is genuinely her call.
7. **Risk / rollback** — what could break, how to revert.

Keep the human-readable section short. Do not mention private repos, private conversations, or the review file.

### 10.3 Definition of done (each PR)

- [ ] Diff matches the spec; no unrelated changes.
- [ ] `git diff --check` clean; `git diff --stat` small; no whitespace-only churn.
- [ ] Manual checklist run and reported.
- [ ] Independent check for MIDI/stems (or explicitly not run, with a reason).
- [ ] No new dependencies/build/CI.
- [ ] UI copy plain; accessibility preserved.
- [ ] Working documents not committed.
- [ ] PR body has the "For a human" section.

---

## 11. Appendix — current code anchors

These are from commit `5797052`. If they drift, find them by function name and follow the live code, not this copy. The snippets show the **current** code, including the defects described above; do not copy them verbatim.

### 11.1 `midi()` — `js/export.js:117–163`

```js
function midi(song, plan) {
  const TPQ = 480, TPS = TPQ / 4;
  const vlq = (n) => { const b = [n & 0x7f]; while ((n >>= 7)) b.unshift((n & 0x7f) | 0x80); return b; };
  const trackChunk = (events) => {
    events.sort((a, b) => a.t - b.t || a.order - b.order);
    const bytes = []; let last = 0;
    for (const e of events) { bytes.push(...vlq(e.t - last), ...e.d); last = e.t; }
    bytes.push(0, 0xff, 0x2f, 0);
    return [0x4d, 0x54, 0x72, 0x6b, (bytes.length >>> 24) & 255, (bytes.length >>> 16) & 255, (bytes.length >>> 8) & 255, bytes.length & 255, ...bytes];
  };
  const text = (s) => Array.from(new TextEncoder().encode(s));
  const tracks = [];
  const tempo = Math.round(60000000 / song.bpm);
  const meta = [{ t: 0, order: 0, d: [0xff, 0x51, 3, (tempo >> 16) & 255, (tempo >> 8) & 255, tempo & 255] }, { t: 0, order: 0, d: [0xff, 0x58, 4, 4, 2, 24, 8] }];
  let base = 0;
  plan.forEach(id => { const s = sec(song, id); const name = text(s.name); meta.push({ t: base * TPS, order: 0, d: [0xff, 0x06, name.length, ...name] }); base += M().sectionSteps(s); });
  meta.push({ t: base * TPS, order: 0, d: [0xff, 0x06, 8, ...text('loop end')] });
  tracks.push(trackChunk(meta));
  let melodicCh = 0;
  song.tracks.forEach(tr => {
    const drums = tr.kind === 'drums';
    const ch = drums ? 9 : (melodicCh === 9 ? ++melodicCh : melodicCh) % 16;
    if (!drums) melodicCh++;
    const nm = text(tr.name);
    const ev = [{ t: 0, order: 0, d: [0xff, 0x03, nm.length, ...nm] }];
    const prog = CC.instruments.GM_PROGRAM[(tr.instrument || '').slice(3)];
    if (!drums) ev.push({ t: 0, order: 0, d: [0xc0 | ch, prog === undefined ? 80 : prog] });
    const rows = drums ? CC.instruments.kitRows(tr) : null;
    let b = 0;
    plan.forEach(id => {
      const s = sec(song, id);
      const notes = CC.song.activeClips(s)[tr.id] || [];
      notes.forEach(n => {
        if (n.s >= M().sectionSteps(s)) return;
        const key = drums ? (CC.instruments.GM_DRUM_NOTE[rows[n.p] && rows[n.p].id] || 60 + n.p) : n.p;
        const vel = Math.max(1, Math.min(127, Math.round((n.v === undefined ? 0.8 : n.v) * 127)));
        const on = (b + n.s) * TPS, off = (b + n.s + (drums ? 1 : n.l)) * TPS - 1;
        ev.push({ t: on, order: 2, d: [0x90 | ch, key, vel] }, { t: off, order: 1, d: [0x80 | ch, key, 0] });
      });
      b += M().sectionSteps(s);
    });
    tracks.push(trackChunk(ev));
  });
  const header = [0x4d, 0x54, 0x68, 0x64, 0, 0, 0, 6, 0, 1, 0, tracks.length, (TPQ >> 8) & 255, TPQ & 255];
  const all = header.concat(...tracks);
  return new Blob([new Uint8Array(all)], { type: 'audio/midi' });
}
```

### 11.2 `exportGamePack()` — `js/export.js:226–266`

Key lines to change:

```js
const buf = await renderLoop(song, [s.id]);                       // :237  loop
...
const sb = await renderLoop(song, [s.id], { solo: t.id, level: 3 }); // :245  stem
...
meta.layers = song.tracks.map(t => ({ ... }));                   // :257  all tracks
```

### 11.3 Autosave — `js/storage.js:31, 62–69`

```js
const put = (store, v) => tx(store, 'readwrite', s => s.put(v)).catch(e => console.warn('save failed', e));
...
async function saveNow(song) {
  if (!song) return;
  if (!song.projectId) song.projectId = CC.song.uid('p');
  const rec = { id: song.projectId, name: song.name, updated: Date.now(), song: JSON.stringify(song) };
  try { localStorage.setItem('cc.autosave', rec.song); localStorage.setItem('cc.autosaveTime', String(rec.updated)); } catch (e) {}
  await put('projects', rec);
  CC.events.emit('autosaved', rec.updated);
}
```

### 11.4 Save label — `js/ui-core.js:46–55`

```js
function afterChange(label, parts) {
  CC.song.commit(state.song, label);
  CC.storage.autosave(state.song);
  setSaveState('Saving…');
  CC.engine.setSong(state.song);
  ui.render(parts);
}
function setSaveState(t) { const e = $('#save-state'); if (e) e.textContent = t; }
CC.events.on('autosaved', () => setSaveState('Autosaved'));
```

### 11.5 Maps

- `GM_PROGRAM` — `js/instruments.js:138` (name → program, 128 entries).
- `GM_DRUM_NOTE` — `js/instruments.js:175` (11 rows).
- `kitRows(track)` — `js/instruments.js:190–196` (returns `{ id, name, override }`).
- `SYNTHS` preset ids — `js/instruments.js:141–158`.
- `CC.instruments` export — `js/instruments.js:583`.
- `CC.mix` export — `js/engine.js:401`.
- `CC.events` — `js/engine.js:6–9`.
- `trackAudible` — `js/engine.js:94–100`.
- `renderPlan` level rule — `js/export.js:28–30`.
