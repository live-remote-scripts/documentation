# The Live Object Model

The Live Object Model (LOM) is the tree of Python objects that mirrors
Live's current Set — the song, its tracks, their clips, devices,
parameters and so on. It is exposed by the native `Live` module, which
is injected into the Python interpreter by the host and has no source in
the decompiled bindings. Everything in `ableton.v3` ultimately drives
the LOM.

Julien Bayle maintains an exhaustive LOM reference for Live 9–12 at
[midiremotescripts.structure-void.com](https://midiremotescripts.structure-void.com/)
(see the *LOM map* guide and the `Live.*` pages of the Live 12
reference). Use it as your field reference; this page only covers the
access patterns that are specific to Remote Scripts.

## Entry points

From a `ControlSurface` or a `Component`, two properties give you
everything else:

| property        | returns                            |
|-----------------|------------------------------------|
| `self.song`     | `Live.Song.Song` — the open Set    |
| `self.application` | `Live.Application.Application` — version info, views |

```python
song = self.song
song.tempo                    # float, read/write
song.is_playing               # bool
song.tracks                   # tuple of Live.Track.Track
song.scenes                   # tuple of Live.Scene.Scene
song.master_track             # Live.Track.Track
song.view.selected_track      # currently selected track
song.view.selected_scene      # currently selected scene
```

In Components, prefer `self.song` and `self.application` over reaching
for module-level globals. `self.song` is dependency-injected by the
control surface, which keeps components decoupled and testable.

## Reaching parts of the tree

```python
track = self.song.tracks[0]
track.name                    # str
track.mute = True             # writable
track.devices                 # tuple of Live.Device.Device
track.clip_slots              # tuple of Live.ClipSlot.ClipSlot

device = track.devices[0]
device.parameters             # tuple; parameters[0] is on/off
param = device.parameters[1]
param.value = param.default_value

clip_slot = track.clip_slots[0]
clip_slot.has_clip            # bool
clip_slot.fire()              # launch the clip
```

Most collections on LOM objects are tuples — you can index and iterate
but not mutate them. To add a track or a scene, use methods on
`song` (e.g. `song.create_midi_track(index)`,
`song.duplicate_scene(index)`).

## Common operations

```python
# Transport
self.song.start_playing()
self.song.stop_playing()
self.song.record_mode = True
self.song.tempo = 128.0

# Session navigation
self.song.view.selected_scene = self.song.scenes[1]

# Device control
device = self.song.view.selected_track.view.selected_device
if device is not None:
    device.parameters[1].value = 0.5
```

## Changes are events, not polling

The LOM does not change synchronously from your point of view — Live
runs on its own thread and pushes updates back through the listener
system. When you need to react to a tempo change, a track selection,
or a clip firing, you *subscribe* with `@listens` rather than polling
in a loop. See [Event Listeners](listeners.md) for the mechanics.
