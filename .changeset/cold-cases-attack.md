---
'@talisman-midi/profiles': patch
'@talisman-midi/lab': patch
---

Adjust Note-Off behavior for Launchpad Pro mk2/3

The Launchpad Pro MK2 sends a Node On with velocity 0 to indicate a performance
pad being released, this update ensures that these MIDI messages are now
correctly interpreted as "release" events.
