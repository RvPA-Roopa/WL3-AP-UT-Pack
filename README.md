# Wario Land 3 UT Map Tracker

Level maps with auto-tabbing for the map tab of [Universal Tracker](https://github.com/FarisTheAncient/Archipelago/releases/tag/Tracker_v0.3.9)
when playing [Wario Land 3 Archipelago](https://github.com/RvPA-Roopa/Wario-Land-3-Archipelago).

It has a map of each of the 25 levels with every chest, key, Musical Coin,
coin block and locked door marked, an overworld map, and item icons, that automatically swaps 
to whatever level you enter.

## Install

You need Universal Tracker itself and this map pack.

### 1. Universal Tracker

1. Download `tracker.apworld` from
   [Universal Tracker v0.3.9](https://github.com/FarisTheAncient/Archipelago/releases/tag/Tracker_v0.3.9)
   (or newer).
2. Double-click the downloaded file to install it, or copy it into the
   `custom_worlds` folder of your Archipelago installation. If an older
   `tracker.apworld` is already there, replace it.
3. Restart the Archipelago Launcher. "Universal Tracker" will now be updated (and shown if it wasn't previously installed)

**Universal Tracker also needs the Wario Land 3 apworld installed, the same
version the seed was generated with.**

### 2. The map pack

1. Download `WL3AP.zip` from this repository's [Releases](../../releases)
   page. Use the release file, not GitHub's "Download ZIP" button: that one
   wraps the files in an extra folder and the tracker won't find them.
2. Keep the zip somewhere it can stay. Do not unpack it.
3. Open Universal Tracker from the Launcher and connect to your Wario Land 3
   slot. The first time, it asks for the map pack: pick the zip. The maps are
   on the tracker's map tab.

To change the pack later, edit `ut_pack_path` under `wl3_options` in your
Archipelago `host.yaml`.

## Notes

**This is a pack for Universal Tracker only. It has no logic of its own (the
  apworld supplies that), so it does not work as a standalone PopTracker pack.**

## Credits

This repository started as a fork of LizzieTwoShoes's Wario Land 3 AP
PopTracker pack, which is the one to use with PopTracker itself. Most of the
item icons here come from that pack.

Treasure sprites were ripped by ShyGuyXXL.

Other sprite images are from the [Super Mario Wiki](https://www.mariowiki.com/Wario_Land_3).
