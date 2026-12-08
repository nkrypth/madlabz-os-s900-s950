# Changelog

## 5.01 - S900 fixes

- **S900 one-step save settings** (`DISK *04`) — dial `2` on the save page writes just the overall settings without erasing the OS from the disk
- **COLORBOX knobs fixed on S900** (`UTILITY *02`) — ADC code has been removed since it appears the input filter is fixed on S900 and can't be modified

## 5.0 - stable release

- **Live pass-through / COLORBOX** (`UTILITY *02`) — turn your sampler into a live audio pass-through (ADC→DAC monitor), no sampling required, with independent filter tracking / anti-alias bypass for input and output
- **Extended RAM diagnostics & Skip Bad RAM** (`UTILITY *01`) — report failing RAM and keep working around a bad chip instead of a dead sampler; each build also ships an included standalone RAM Test disk

## 5b4 - new experimental FAT/WAV builds

- **Virtual sample slicing** (`EDIT SAMPLE *05`) — slice a sample or loop into up to 64 independently playable slices, with no extra memory used
- **FAT12 / WAV support** (S950 FAT and S900 FAT) — read and write PC-formatted floppies and import 8/16-bit mono WAVs up to 48 kHz; saves are native Akai `.S9` / `.P9` files
- **Bigger S900 directory** — 98 objects instead of 66: up to 96 samples, 64 with loud + soft per keygroup, 48 with one sample per keygroup; programs up to 72 keygroups; multi-disk loading
- **Tempo-sync LFO** — the keygroup LFO locks to incoming MIDI clock on musical divisions (set by the stock LFO Rate)
- **Filter-cutoff LFO** (`EDIT PROGRAM *14`, S900 `*13`) — a second, per-keygroup LFO destination: the filter cutoff
- **Sample start / end / pitch over MIDI** — it's now 14-bit a movable live play window and a wide transpose
- **Filter tracking / bypass is per keygroup** (`EDIT PROGRAM *04 *FltrTrack`) instead of one global setting on `UTILITY *01`
- **CC map is fixed** — the 33 CC parameters are the same on both machines; the assignable editor page (`MIDI *05`) is gone
- **S900 / S950 Madlabz OS parity** — 5b3 had previously dropped couple features for S950

## 5b3 - recommended for S950 users
- **Dropped Data Encoder movement sent via MIDI (S950)** - it had to go, to make room for other fixes in tightly packed codebase, S900 retains this feature
- **Sample corruption fixes (S950)** — fixed two cases where samples would be append with noise at the end, only S950 build was affected
- **Sample Start fixes (S950)** — now covers the whole multi-segment sample, only S950 was affected by this bug
- **CC values clamped to range (S950)** — CC values on keygroup parameters are now clamped to each field's own min/max, S900 already handles this properly
- **Minor cosmetic fixes/changes** — fixed truncated message (S900), MIDI SYNC renamed to MIDI POLY (S900), Start is now Smpl Start in CC Map.

## 5b2

- **Madlabz OS ported to S950** — it retains majority of the newly added functionality 
- **Restructured CC MAP to be identical on both machines** — S900 retains the VX only fields, while S950 added **One-shot** and **LFO Desync** keygroup switches 
- **Madlabz OS Settings persistence improvements** — SAVE/LOAD ALL will write MADLABZ OS settings object on the disk instead. It now cross-loads between an S900 and an S950.
- **Few minor UI tweaks** — mostly clean up and few optimizations, etc.
- **Mistakes prevention (S900)** - Double-confirm on destructive actions and time-stretch will explain with message why it refused
- **Graceful fault recovery** — OS fault will attempt to return you to menu instead of freezing
- **Segment-pool overflow guard (S950)** — a sample-chain build that would overrun the replay pool refuses with "Full. Erase something" instead of corrupting.
- **RS232 removed (S900)** - MIDI pages renumber to match the S950

## 5b1

First public beta — the initial MADLABZ OS release.
