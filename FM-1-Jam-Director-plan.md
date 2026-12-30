# FM-1 Jam Director: firmware feature plan

*As of 2026-12-30 · Freebuff*

An open firmware for the M-VAVE FM-1 that turns every unit into a jam node, and lets one unit (the conductor) run the room and Ableton Live from one place.

## What it does

Every player has an FM-1 between their sequencer and their synths. The FM-1 filters notes to the conductor's scale, sends MIDI clock, and passes the rest through. One FM-1 is the conductor. It holds tempo, key, scale, section timeline and roles, sends them over WiFi, and drives Ableton Live: clock, scene launch, and one filter band per player.

Audio never enters the FM-1. The bands are audio filters in Ableton Live, set by MIDI from the conductor.

## Design rules

- No extra hardware per player. Each chain is sequencer, FM-1, synths.
- The conductor sends intent: tempo, key, scale, section, band values. Each FM-1 makes its own exact clock locally, so WiFi jitter cannot make notes late.
- Works offline. A node keeps the last state and keeps playing if WiFi or the conductor drops.
- One firmware, three roles: conductor, node, fallback.
- Built on fm1-base and felucca-bsp, same family as midimonitor_fm1. Keep the licences clean (MPL-2.0 app, device firmware is GPL-free build from the SDK rule in fm1-base).
- Install m-bootloader with m-flasher first, so a bad build can be unbricked.

## Hardware facts the firmware must live with

| Port | What it is | Limit |
| --- | --- | --- |
| TRS MIDI jack | Input only, TRS-A | One source, no output |
| USB-C | Device mode or host mode | Never both at once. Host handles USB-MIDI and USB sticks only. No USB audio. No power on the port, so use a powered hub |
| Bluetooth | BLE peripheral and central at once | Two links. Can bridge controller to synth |
| 3.5 mm audio | Output only | No audio input |
| WiFi | 2.4 GHz station | Needs a shared access point or hotspot |
| Battery | About 12 h | Warn at 30 min left |

Known hardware warning: FM-1 units sold since autumn may carry a UC25HQ80 flash chip. Some firmware can lose saves and refuse later installs. Test on your own two units first.

## Roles

- **Conductor**: the leader unit. Holds the jam state, broadcasts it, drives Ableton Live. Its screen shows the whole room.
- **Node**: a player unit. Takes state from the conductor, filters its own chain, outputs clock.
- **Fallback**: a node trusted to take over as conductor when the leader stops sending. Chosen by the operator, not automatic.
- **Solo**: a node with no conductor. Full local control (key, scale, tempo) and no network needed.

## Feature plan by release

### v0.1 Solo: one FM-1 as a scale box

Goal: a single FM-1 filters its own chain and runs its own clock.

- MIDI router: TRS in, USB host in, BLE central in. Outputs to USB host, BLE peripheral, BLE central, and its own synth engine.
- Message filter: channel, note, CC, clock and SysEx pass-through settings per route.
- Scale engine: 12 keys, scales major, natural minor, harmonic minor, dorian, phrygian, lydian, mixolydian, pentatonic minor, pentatonic major, plus two user scales. Two modes: drop out-of-scale notes, or snap them to the nearest scale note.
- Per-output rules: each output has its own channel, transposition, note range, and scale mode. Bass output can get a low range limit.
- Clock: internal tempo 40-240 BPM, tap tempo, Start, Stop, Continue. Clock comes from the FM-1 itself, sent to USB and BLE outputs.
- Screen page HOME: tempo, key, scale, route activity. Page ROUTES, SCALE, CLOCK, GLO.
- Settings saved to flash.

Done when: an external sequencer plays into the TRS jack, out-of-scale notes are dropped or snapped on the synth behind USB, and the synth follows the FM-1 clock.

### v0.2 Room: conductor and WiFi sync

Goal: one conductor keeps every FM-1 in the same key, scale, tempo and section.

- WiFi station: join a 2.4 GHz network with a simple setup page or config file. The conductor can also host a hotspot if the chip supports soft AP mode; otherwise use a small travel router or a phone hotspot.
- Discovery: nodes find the conductor by UDP broadcast on a fixed port. No router setup needed.
- State broadcast from conductor: tempo, beat phase, key, scale, mode (drop or snap), section name, bars to next section, per-node rules.
- Local clock: each node free-runs clock from the last tempo and beat phase. The conductor message nudges phase gently, a few milliseconds at a time, so audio never jumps.
- Heartbeat every 250 ms. A node misses three and marks the conductor offline, keeps the last state.
- Assign node numbers 1 to 8 so the conductor and Ableton can address each player.
- Fallback: a named node takes the conductor role when the leader is gone. Manual confirm on its screen.
- Screen page NETWORK: role, conductor name, signal, last sync age, node number.

Done when: two FM-1s share key, scale, tempo and section; pulling the conductor's WiFi leaves the node playing on the last state; the fallback takes over within two seconds.

### v0.3 The room has rules: group jam features

Goal: the conductor shapes the jam without touching each player's gear.

- Section timeline: an ordered list of sections, each with a name and bar count. Examples: Intro 16, Build 32, Drop 32, Break 16, Outro 16. Play, advance, jump back, hold.
- Section cues on every screen: section name, bar and beat, bars left to the next section, and a countdown flash in the last bar.
- Role bands (note space): the conductor gives each node a note range, low, mid or high, so players do not fight over the same register.
- Energy level 0 to 100: conductor knob or encoder. Nodes show it and map it to a rule, for example note density limit or octave limit.
- Solo token: only one node may solo at a time. The conductor gives it; the previous holder loses it.
- Forced silence: the conductor can mute a node for a number of bars, or a whole section for everyone except one role. This sends MIDI CC 7 or note-off cleanup to the node, which stops passing notes and releases held ones.
- Cue cards: short text lines sent to nodes, shown big on the screen. Eight preset slots plus free text typed on a web page.
- Vote: the conductor opens a binary question. Each node has YES and NO on two keys. Results show on the conductor.
- Patch scatter: the conductor sends a preset number to all nodes at once, picked from a short table with the same preset number on every unit.
- Web page on the conductor for editing all of the above from a laptop.

Done when: a 30 minute jam runs through the section timeline with cue cards, one solo token handoff, one forced silence section and a patch scatter, with all screens matching.

### v0.4 Ableton control: the conductor drives Live

Goal: the conductor FM-1 is the control surface for the audio and effects side of the jam in Ableton Live.

Topology: conductor FM-1 USB-C in device mode, plugged into the laptop that runs Live. Live sees one USB-MIDI device called e.g. FM1_DIRECTOR. Bluetooth MIDI to the laptop works as a backup. The conductor does not host synths, so device mode is right.

What the conductor sends to Live:

- **MIDI clock and transport.** Clock at 24 ppqn, Start and Stop. Live is set to external clock sync. This makes the conductor the tempo master for the whole room, so notes and audio cannot drift apart. Alternative: Live is master clock, the conductor reads it and forward to nodes. Pick one per jam, not both.
- **Scene launch.** One section equals one Live scene. The conductor sends a MIDI note or a message the Live device maps to that scene. Scenes hold each track's clip state and mute states: a Break scene can mute the drum tracks, a Drop scene brings them back.
- **Filter band per player.** One MIDI channel per player: node 1 uses channel 1 up to node 8 channel 8. On each channel the conductor sends CC 74 for band center frequency and CC 71 for band width. Live maps each channel's CC 74 to the frequency of that player's Auto Filter.
- **Level and mute per player.** CC 7 on the player's channel sets track level. CC 110 above 64 mutes, below 64 unmutes, mapped to the track's mute or a gain device.
- **Energy.** CC 1 on the player's channel can drive a filter or reverb send on that track, so the overall energy knob does something audible.
- **Cue and solo.** Solo token raises CC 64 for the soloed player's track. Held notes clean up on unmute.

Suggested CC map:

| CC | Channel | Meaning | Live target |
| --- | --- | --- | --- |
| 74 | 1 to 8 | Band center | Auto Filter frequency on that player's track |
| 71 | 1 to 8 | Band width | Auto Filter resonance or Q on that track |
| 7 | 1 to 8 | Player level | Track volume |
| 110 | 1 to 8 | Mute above 64 | Track mute or gain |
| 64 | 1 to 8 | Solo above 64 | Solo or a gain device |
| 1 | 1 to 8 | Energy | Filter or send on that track |
| note C0 to G0 | 16 | Scenes 1 to 8 | Scene launch buttons |
| note C1 | 16 | Start timeline | Device play button |
| note C#1 | 16 | Stop timeline | Device stop button |

Two ways to build the Live side:

1. **No Max device.** A MIDI track receives from FM1_DIRECTOR with all channels. In Live's MIDI Map mode, click each player track's Auto Filter frequency, wiggle the matching CC on the conductor, and repeat per player. Map scene launch buttons the same way. Works with stock Live.
2. **FM-1 Director device (Max for Live, small).** A device on a MIDI track that reads the conductor messages and does the mapping, stores the per-section filter table, and shows section, bar and band values in Live. Best for repeatability: drop it in any set and the mapping is already there.

What Live needs (template spec):

- One audio input per player from a multi-channel USB audio interface. Six players means eight inputs or more.
- One audio track per player, input set to that interface channel, Auto Filter in bandpass mode at the top, gentle limiter at the bottom.
- Each track output set to its own interface output channel, so each player monitors their own band. Plus a main mix to the PA.
- A dry bus for the house mix, so the band is a performance effect and not the only sound.
- Scenes named after the sections: Intro, Build, Drop, Break, Outro. Each scene sets clip playback and mutes per track.
- Audio clips for stabs, drones or textures per section if wanted. Empty slots are fine.
- Live running on a laptop with a low buffer (64 to 128 samples) and the interface as clock source for audio only. MIDI clock comes from the conductor.

Done when: the conductor changes section and the scene changes in Live; one knob per player moves that player's band; solo and mute work from the conductor; Live stays in tempo for 20 minutes.

### v0.5 Polish and release

- Screen themes, dim, battery percent, optional sleep.
- Factory reset and restore.
- Firmware update over USB with the same installer tools as midimonitor_fm1.
- Diagnostic page: MIDI messages per second, WiFi round trip, clock offset.
- Crash log in flash and a way to read it.
- Release builds signed by the same shared workflow.
- Published web installer page and a short user manual.

## Network protocol sketch

UDP over the shared WiFi, port fixed for the jam. Conductor broadcasts, nodes listen. Node to conductor messages are unicast.

| Message | From | Content |
| --- | --- | --- |
| HELLO | node | node ID, firmware version, name |
| ASSIGN | conductor | node number 1 to 8, channel, role band |
| STATE | conductor, 4 per second | tempo, beat phase, key, scale, mode, section index, bar, beat, energy, solo node, mute mask |
| CUE | conductor | node number, text or preset id |
| VOTE | conductor | question id, open or closed, tally |
| VOTE_REPLY | node | question id, yes or no |
| PING | conductor | timestamp for round trip |
| PONG | node | echoed timestamp |

Keep STATE small enough for one UDP packet, under 200 bytes. Sequence numbers drop old packets. Nodes apply the newest only.

Clock rule: a node never follows raw incoming clock time. It sets tempo and beat phase from STATE, runs its own hardware timer, and applies phase corrections of at most 2 ms per second. That keeps clock output stable even on a busy WiFi.

## Scale engine details

- Notes are filtered by pitch class against the current key and scale. Middle C is C4 or C3, a setting.
- Drop mode: out-of-scale notes are blocked. Note-off for a blocked note is also blocked.
- Snap mode: the note moves to the nearest scale note. Ties go down. A note that is already in scale stays.
- The filter runs on note-on and note-off, and fixes held notes when the key or scale changes: held out-of-scale notes get a new note-off and a new note-on at the new pitch, or are released.
- Channels and clock, CC and pitch bend pass through untouched.
- Per-output: a rule can be scale, bypass, or fixed chord interval above the root.

## Screens and controls

- PRESETS: page cycle HOME, ROUTES, NETWORK, CUES, GLO.
- ALGO: what the main area shows on HOME: clock, key and scale, section, energy.
- K1 to K4: context controls, for example tempo, key, scale, section jump on the conductor; route filter on a node.
- SELECT: move within the page or scroll the cue card list.
- PLAY: Start or Stop the clock and timeline.
- EDIT: enter the selected rule.
- OCT- and OCT+: answer NO and YES on questions and confirms.
- On a node, the screen always shows: node number, key, scale, section, bar and beat, energy, and a big note when a cue card arrives.

## Safety and failure modes

| Failure | Behaviour |
| --- | --- |
| WiFi drops | Node keeps last tempo, key, scale, section; clock keeps running; screen shows OFFLINE |
| Conductor dies or sleeps | Fallback node prompts to take the lead; nodes keep playing meanwhile |
| USB synth unplugged | Notes released on that output; re-detected on replug |
| Scale changes while notes held | Held notes corrected or released cleanly, never stuck |
| Low battery | Warning on screen at 30 min, auto save of state |
| Live laptop drops | Conductor's notes and clock keep running; Live is only the audio and filter side |
| Bad flash chip | Refuse to write saves when ID mismatches, show a warning |
| Power loss during save | Double-buffered settings, last good copy loads |

## Test plan

- Host simulator and scripted tests for the scale engine, router, clock phase correction and protocol encode and decode. Same approach as bsp/tests and midimonitor's app tests.
- Two-unit bench: conductor and node, check sync over a full 30 minutes, measure clock jitter on a scope or MIDI monitor.
- Pull-the-plug tests: WiFi, USB, conductor power. Check no stuck notes on the synth.
- Live test: conductor to Live, 20 minute run, scene changes, filter sweep on all 8 channels, low buffer audio with no dropouts.
- Field test: 3 players, then 6 players, in the real room with the real WiFi.

## Rough order of work

1. v0.1 Solo (router, scale, clock, UI). The biggest build, it is the base for everything.
2. v0.2 Room (WiFi, discovery, state, local clock correction, fallback).
3. v0.4 Ableton control on top of v0.2, because it shares the same state and session code. Can come before v0.3 if the Live jam is the first goal.
4. v0.3 Group rules (sections, bands, energy, solo, mute, cues, votes, patch scatter).
5. v0.5 Polish, docs, release.

## Hard limits to state in the manual

- No audio input, so no audio filtering on the FM-1.
- One MIDI input jack, input only, TRS-A.
- One USB-MIDI device in host mode; two with a custom build of the driver; no USB audio.
- USB host and USB device are exclusive.
- The FM-1 does not power USB gear; the hub must be powered.
- Ableton Live is not controlled over WiFi directly. The conductor drives it over USB or Bluetooth MIDI on the laptop.

## Open decisions

- Who builds it: you and Adam, or a paid developer from the FM-1 firmware scene.
- Which jam happens first: a Live jam using v0.2 and v0.4, or the full room rules first.
- Which audio interface the Live laptop uses, and how many inputs it has.
- Whether the conductor FM-1 hosts a WiFi hotspot itself or the room uses a small travel router.
