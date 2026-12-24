# Arithmetic Drill

[Play solo](https://ibsi6.github.io/arithmetic-drill/) · [Free-for-all](https://ibsi6.github.io/arithmetic-drill/#multi) · [Team tug-of-war](https://ibsi6.github.io/arithmetic-drill/#teams) · [Preview sounds](https://ibsi6.github.io/arithmetic-drill/#sounds) · [Preview visuals](https://ibsi6.github.io/arithmetic-drill/#visuals)

Typing a correct answer advances the question automatically. Each solve earns one point. Combos change the visual effects and sound pitch only.

## Race friends

1. Choose **Multiplayer**, enter a name, choose a game mode, length and operations, then create a private room.
2. Copy the invite link or share the eight-character code privately. Keep the host tab open and wait for everyone to join.
3. For shared music, choose **Add songs for everyone** in the lobby and pick the race song. Wait for the listeners to be ready.
4. Click **Start race**. Two to eight players see the same ordered problems and finish on the same clock. Choose **Rematch** for a fresh set.

**Free-for-all** awards one point per correct answer. The highest score when time runs out wins.

**Team tug-of-war** assigns players to Blue or Pink. Choose a side or let the host move players with the arrows. Each correct answer is one pull. Set **Winning lead** from 1 to 1,000 pulls (default 10). Reach that lead to win immediately, or be ahead at the buzzer. Equal scores at the buzzer are a draw. Each side needs at least one player. Teams may be uneven. Everyone uses the same seed regardless of team.

The host can choose any combination of the four operations. Set both addend ranges and both factor ranges, from 1 to 9,999. Subtraction reverses a sum, and division reverses a product. **Equal per operation** balances the selected operations. **Equal per problem** weights operations by their number of possible operand pairs. The timer offers 30 seconds and 1, 2, 5 or 10 minutes.

**Use solo settings** copies the current operations, operand ranges, base sampling and duration. Races always use a shared random seed and never adapt to individual players. Your browser remembers the last room settings separately from solo. Choose **Edit settings** in the lobby or after a race to change the next round without creating a new room. Everyone sees the updated settings, which lock at the countdown.

Each player advances at their own speed. The first five solves establish a personal rolling average. To extend your streak, solve the next problem strictly faster than the previous five solves on average, without deleting or replacing a digit. A miss resets your streak. Every solve enters the next average. Race history stays in memory and never trains your solo model. You can export your last race before you leave or start a rematch.

Rooms use WebRTC through PeerJS. The host coordinates the timer and standings. Players receive room information, game statistics and any race song the host explicitly shares. No player needs a microphone, account or camera. Peer connections can expose network addresses to other players. Use a trusted group and keep the invite private. These are casual races with client-reported scores. Some networks block direct connections. Two tabs in one browser can also connect locally. Append `?online=1#multi` to test the internet route without the local shortcut.

## Room music

Hosts can select several songs, then choose one for each round. The first new song is selected immediately. The selected audio file, including any embedded metadata, and its title go directly to the room members, including anyone who joins later. Other files stay on the host’s device. Share only music you have permission to share. GitHub does not receive the audio.

Use a browser-supported audio file such as MP3 or WAV, or an .osz beatmap from which the game extracts just the soundtrack. Each song can be up to 20 MiB and 10 minutes, with a 256 MiB decoded audio limit. Music starts at the end of the countdown and loops as needed. A player still loading during a race joins the song at the current position. The visualizer reacts to the audio.

Each listener controls their volume. Use **Mute music** to silence playback while keeping the visualizer, or uncheck **Play room music** in the lobby to use your personal audio settings. **Clear** removes the selection for the room. The drill keeps room songs in memory and drops them when you leave.

## Solo

Solo has independent settings, a median-based combo and optional adaptive sampling. Problems, solve times, deletions and digit timing stay in this browser. Use **Back up or restore history** to transfer data from the offline HTML file. Save the backup there and restore it once here. Existing records are kept and duplicates are skipped.

## Music and backgrounds

Compare **Neon trails**, **Particle orb** and **Spectrum** on the **Visuals** tab. **Neon trails** is the default for solo and multiplayer. You can also choose **Edge glow** or either of the other two effects. All three previews use the same 128 BPM demo until you choose a song, beatmap or live audio source. Your personal music stays on your device.

**Shuffle each round** picks one of four anime backgrounds and holds it for the whole round. Use **Next scene** before starting, select **Keep current** to pin a favorite across rounds, or select **Black**. These previews do not record scores or train the adaptive model.

## Answer sound

The game plays one short sound on each correct answer. Spark is the default. The same sample rises in pitch with the combo, then returns to its base pitch when the streak breaks. Use **Sounds** to try the progression, set volume or mute the sound. Preferences stay in this browser.

The sounds are edited from Kenney’s [Interface Sounds](https://kenney.nl/assets/interface-sounds) and [Digital Audio](https://kenney.nl/assets/digital-audio), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The game loads [PeerJS](https://github.com/peers/peerjs) for internet rooms.
