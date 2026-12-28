# BRIX Sound Check

Free tool for DaVinci Resolve Studio on Mac. It shows which sound channels you can use, clip by clip, before you sync, make proxies and edit. It works for voices and for all other sound.

**[Download BRIX Sound Check 0.4 for Mac](https://github.com/SirBrixian/brix-sound-check-download/releases/download/v0.4/BRIX_Sound_Check_v0.4_MAC.dmg)**

**New in 0.4: it finds stereo.** Stereo is often recorded on two mono tracks. BRIX Sound Check now tells you when two tracks belong together.

More about it, with pictures and a film: [brixvisual.dk/workflow/brix-sound-check](https://brixvisual.dk/workflow/brix-sound-check)

## What it does

Mark clips in the Media Pool, or open a bin, and start the tool. Every channel gets one word, and every clip gets one line of advice, for example "Use Ch 3. All clear."

| Word | Meaning |
|---|---|
| Voice | Someone is talking, and the level is fine |
| Empty | Nothing you can use |
| Sound | The level is fine, but no voice was found. Good for nature, streets and machines |
| Too low | A voice or other sound, but very low |
| Too loud | The sound hits the top. In 32-bit float you can turn it down. In 16-bit and 24-bit the tops are gone |
| Timecode | The channel holds timecode |
| Dead | You said this channel is Mic 1, but it is empty while another channel has a voice |

No channel is called Dead until you have chosen your mics under Mic setup. The choice is remembered for each camera and for sound recorders. Mic 2 may be empty.

The window only shows the channels your clips have, up to 16.

## Stereo on two mono tracks

| Advice | Meaning |
|---|---|
| Use Ch 1 + 2. Stereo, keep them together. | The two tracks are one stereo recording |
| Use Ch 1. All clear. Ch 2 has the same sound. | The same sound twice. You only need one of them |

It compares neighbouring tracks by listening. It does not use track names. When it is in doubt, it says nothing about stereo.

It only reads. It changes nothing in your project or your files.

## What you need

- A Mac with macOS 15 or newer
- DaVinci Resolve Studio 21.1.2 or newer. Only tested in 21.2.2, on macOS 15.1. The free version is not supported

## What it can read

PCM sound in MXF, MP4, MOV and WAV, in 16-bit, 24-bit and 32-bit float.

It cannot read compressed sound such as AAC and MP3. Many phones record AAC. Those clips show "Can't read".

## Good to know

- Two mics on the same person can look like stereo, unless you choose them as Mic 1 and Mic 2.
- Mics placed far apart and raw M/S are often not found as stereo.
- Stereo is tested on real clips from cameras with built-in stereo mics. Stereo from two separate mics is only tested with sound made for the test.
- More than 4 channels is only tested with files made for the test, up to 12 channels. No real recorder files with more than 4 channels were at hand.
- Hiss from a wireless receiver can sound like wind or water, so it may be shown as Sound.
- An FX5 interview with a wireless mic recorded in 32-bit float is not tested yet.
- It listens to short pieces spread over the clip, not to all of it. A short dropout can be missed.
- It can be wrong about what is a voice. Always listen before you delete anything.

## Install

1. Open the dmg and double-click Install BRIX Sound Check. Resolve can stay open.
2. If your Mac blocks it, click Done. Then open System Settings, Privacy & Security, scroll down and click Open Anyway. Your Mac may ask for your password. This happens because the tool is not notarized by Apple.
3. In Resolve, choose Workspace, Scripts, BRIX Sound Check. If it is not there, quit Resolve and open it again.

To uninstall, open the dmg and double-click Uninstall BRIX Sound Check.

---

This repository only holds the download. Made by [Brix Visual Studio](https://brixvisual.dk). Not affiliated with or endorsed by Blackmagic Design or Sony.
