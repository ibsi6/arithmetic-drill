# Arithmetic Drill

[Play solo](https://ibsi6.github.io/arithmetic-drill/) · [Race friends](https://ibsi6.github.io/arithmetic-drill/#multi) · [Try the sounds](https://ibsi6.github.io/arithmetic-drill/#sounds)

Typing a correct answer advances the question automatically. Each solve earns one point. Combos change the effects and sounds only.

## Race friends

1. Choose **Multiplayer**, enter a name, choose a race length and create a room.
2. Copy the invite link or share the eight-character code privately. Keep the host tab open and wait for everyone to join.
3. Start the countdown. Two to six players see the same ordered problems and finish on the same clock. Choose **Rematch** for a fresh set.

All four operations have equal odds. Each player advances at their own speed. The first five solves establish a personal rolling average. To extend your streak, solve the next problem strictly faster than the previous five solves on average, without deleting or replacing a digit. A miss resets your streak. Every solve enters the next average. Race history stays in memory and never trains your solo model. You can export your last race before you leave or start a rematch.

Rooms use WebRTC through PeerJS. The host coordinates the timer and standings. Only room information and game statistics go to other players. No player needs a microphone, account or camera. Peer connections can expose network addresses to other players. Use a trusted group and keep the invite private. These are casual races with client-reported scores. Some networks block direct connections. Two tabs in one browser can also connect locally. Append `?online=1#multi` to test the internet route without the local shortcut.

## Solo

Solo has independent settings, a median-based combo and optional adaptive sampling. Problems, solve times, deletions and digit timing stay in this browser. Use **Back up or restore history** to transfer data from the offline HTML file. Save the backup there and restore it once here. Existing records are kept and duplicates are skipped.

To use your own music, choose **Music pulse & beatmaps** and load a local beatmap archive. Music files remain on your device.

## Sounds

Try the full set, compare milestones or pick a normal hit with the **+** button. The first special hits are 3× and 5×. From 10× onward, each multiple of ten gets a special cue. The sound palette cycles with a pitch lift on longer streaks. Sound settings are local.

Combo effects were edited from Kenney’s [Interface Sounds](https://kenney.nl/assets/interface-sounds), [Digital Audio](https://kenney.nl/assets/digital-audio), [UI Audio](https://kenney.nl/assets/ui-audio) and [Impact Sounds](https://kenney.nl/assets/impact-sounds) under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The game loads [PeerJS](https://github.com/peers/peerjs) for internet rooms.
