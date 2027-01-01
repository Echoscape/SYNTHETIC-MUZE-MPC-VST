# ECHOSCAPE Synthetic Muse

**A singing synth for the Akai MPC that writes its own lyrics.** Play a key and she sings the next syllable, with the built-in Muse voice or your own UTAU voicebanks.

![Sing page](previews/Synthetic-Muse_SING.png)

## Download

Version 1.3.0:

| File | For | Size |
|---|---|---|
| [Synthetic-Muse-1.3.0-MPC-Gen1-arm32.zip](releases/Synthetic-Muse-1.3.0-MPC-Gen1-arm32.zip) | 32-bit MPCs (Live, Live II, One, X, Key, Force) | 7.7 MB |
| [Synthetic-Muse-1.3.0-MPC-Gen2-arm64.zip](releases/Synthetic-Muse-1.3.0-MPC-Gen2-arm64.zip) | 64-bit MPCs (Live III and other newer models) | 7.8 MB |

## New in 1.3.0

- **32 presets** (16 new), all at an even, clean level. Several of the old ones distorted.
- **The words she sings light up**, and NEW LYRICS shows the new verse straight away.
- **Step effects you place by tapping:** stutters, reverse, gate, tape stop, octave jumps, scat and mute.
- **Melody page:** hold one key and she sings a tune of up to 16 notes.
- **Choir** harmonies and chords, and an **arpeggiator**.
- Clear on and off buttons: pink means on or chosen, ice blue means moving now.
- Projects made with 1.2 open with their settings.

If it ever crashes, the plugin keeps `Muse Log.txt` in its own folder on your drive. Send that file with a [bug report](https://echoscape.github.io/Echoscape-MPC-plugin-manager/#contact): it shows what was loading.

## Pages

![Presets](previews/Synthetic-Muse_PRESETS.png)

![Step effects](previews/Synthetic-Muse_STEPS.png)

![Melody](previews/Synthetic-Muse_MELODY.png)

![Voice](previews/Synthetic-Muse_VOICE.png)

![Key, scale and auto-tune](previews/Synthetic-Muse_TUNE.png)

![Choir](previews/Synthetic-Muse_CHOIR.png)

![Arpeggiator](previews/Synthetic-Muse_ARP.png)

![Microphones and dirt](previews/Synthetic-Muse_FX.png)

![Echo and reverb](previews/Synthetic-Muse_SPACE.png)

![Singer](previews/Synthetic-Muse_SINGER.png)

## Install on the MPC

The easiest way is the [ECHOSCAPE Plugin Store](https://echoscape.github.io/Echoscape-MPC-plugin-manager/). By hand:

1. On the MPC: **Preferences > Enhancements (Beta)**, turn on **Enable Enhancements** and **External Plugin Support** (MPC OS 3.10.1 or later).
2. Unzip the download for your MPC: **Gen1** is for Live, Live II, One, One+, X, Key and Force (32-bit), **Gen2** for the newer 64-bit models such as Live III.
3. Delete the old `ECHOSCAPE - VST - Synthetic Muse` folder from `VST2 Plugins` on the MPC's drive, then copy the new one in.
4. Restart the MPC and load Synthetic Muse as an instrument.

If you put voicebanks inside the old plugin folder (`Content/Voices`), move them out before you delete it. The best place for them is a folder named `SyntheticMuse_Voices` on the MPC's drive. No voicebanks are included.

More from ECHOSCAPE: [Plugin Store](https://echoscape.github.io/Echoscape-MPC-plugin-manager/) · https://thumper1.bandcamp.com · https://ko-fi.com/jamiestarrmusic
