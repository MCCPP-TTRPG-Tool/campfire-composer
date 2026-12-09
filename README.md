# Campfire Composer

Make music for your game. No instruments or experience needed.

Campfire Composer runs entirely in your web browser, with 128 real instrument sounds (the full General MIDI set). There's no account, no install and no server. Your songs stay on your own device.

**Play it:** [lunalyze-avc.github.io/campfire-composer](https://lunalyze-avc.github.io/campfire-composer/)

## On an iPad or iPhone
- Open the link in Safari, tap **Share**, then **Add to Home Screen**. It opens full screen like an app.
- One finger draws notes on the grid. Two fingers scroll it.
- Use **Save** now and then to keep a `.campfire` file in Files. Safari can clear website storage you haven't used in a while.

## Saving and sharing songs
- Songs autosave in the browser you're using ("Your songs" on the start screen).
- **Save** makes a `.campfire` file that holds everything, including sounds you recorded or uploaded. Send it to a friend, and they can open it with **Open**.
- **Export** gives you WAV, MP3, MIDI, stems, or a game-ready pack with seamless loops.

## What each export contains
- **WAV / MP3:** the mix you hear in the app, including EQ, space and echo.
- **Seamless loop:** the same mix, with the end folded into the start. WAV loops also store the loop point inside the file (`smpl` chunk).
- **Stems (ZIP):** one file per unmuted instrument, all the same length. Stems use all three layers, so they can be faded in and out in a game engine.
- **Game-ready pack (ZIP):** a loop per section (plus its stems, if you tick that box), a loop of the whole song, `song.mid`, and `music.json` with tempo, loop points, game states, layer info and the mix level of each loop.
- **MIDI:** the notes only. Swing and mute/solo are applied and all layers are included. Game sound effects are left out with a note in the file, and up to 15 melodic instruments get their own channel (any more share channel 15). There's no EQ, reverb or instrument loudness.

## Run it offline on a computer
Download this repository (Code → Download ZIP), unzip it, and open `index.html` in Edge or Chrome.

## Credits
- Instrument samples: FluidR3 GM SoundFont by Frank Wen, converted by gleitz/midi-js-soundfonts. Free to use and share with credit to the authors.
- MP3 encoding: lamejs, a JavaScript port of LAME (LGPL). See `js/lib/LAME-LICENSE.txt`.
