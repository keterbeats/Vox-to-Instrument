# Zoo + TrapVox

Two free VST3 plugins for Windows that play other sounds with your voice: the same notes, the same timing.

| | What it does | Download |
| --- | --- | --- |
| **Zoo** | turns a vocal into a cat, a rooster, a horse, a dog, a seagull or small birds | [Zoo.vst3](Zoo.vst3) |
| **TrapVox** | turns it into piano, flute, guitar, brass, 808s and trap drums, 20 sounds in all | [TrapVox.vst3](TrapVox.vst3) |

![Zoo](zoo.png)

![TrapVox](trapvox.png)

## Install

1. Copy the `.vst3` file into `C:\Program Files\Common Files\VST3`. Windows will ask for permission.
2. Rescan plugins in your DAW.
3. Put the plugin first on a track with a dry vocal, and press play.

Each plugin is one file and needs nothing else.

## Zoo

Every syllable triggers one real recording, moved to your note in the octave that suits the animal. When you stop, it stops. Your own voice never reaches the output.

- **Chance of another sound**: how often a different recording of the same animal comes up. At 0% it is always the main one.
- **Main sound**: which of the ten recordings is the usual one.
- **Pack**: one to four animals at once.
- **Spread**: how far the pack drifts apart in time, pitch and stereo.
- **Octave**, **Volume**.

## TrapVox

- **Instruments**: Piano, Dark piano, Bell, Flute, Guitar, Brass, Strings, Pad, Choir.
- **808**: Spinz, Long, Dirty. When your voice slides to another note without a break, the bass slides too; **808 slide** sets how slowly.
- **Drums**: Kick, Snare, Clap, Hat, Open hat, Rim, Perc, Crash. Every hit of your voice plays the chosen drum.
- **Beatbox**: chooses the drum by ear. "Boom" is the kick, "k" or "pf" the snare, "ts" the hat, a long "tsss" the open hat.
- **Key and scale**: puts every note into the scale of the beat.
- **Tail**: how long a note rings after you stop.
- **Octave**, **Volume**.

## Good to know

- Use a dry vocal. With a beat in the background the plugins lose the notes.
- Both look 0.6 seconds ahead. A DAW with latency compensation keeps them in time on playback, but you cannot monitor through them while recording.
- Very fast rap cuts the animal calls short.
- Horse calls and some rooster calls wobble in pitch by nature, so they only roughly sit on the note.
- 64-bit Windows only.

## Build

The source is in [source.zip](source.zip): C++17 and JUCE 7.0.12, cross-built with MinGW-w64 on Linux.

```
cmake -B build -G Ninja -DCMAKE_TOOLCHAIN_FILE=mingw.cmake -DCMAKE_ASM_COMPILER=x86_64-w64-mingw32-gcc -DCMAKE_BUILD_TYPE=Release
cmake --build build --target Zoo_VST3 TrapVox_VST3
```

## Licence

GPL v3, see [LICENSE](LICENSE). The sounds have their own authors and licences: [CREDITS.md](CREDITS.md).
