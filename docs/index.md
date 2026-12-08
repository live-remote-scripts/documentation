# Welcome

Welcome to the unofficial live remote scripts docs. This is an attempt
to document what i have learned while writing my custom user remote script
for Ableton Live. This Documentation is intended to be written by the ableton
live community to make it easier for users to write their own custom remote scripts.

These pages target **Ableton Live 12**. The dropdown in the header
switches to the archived Live 11 version.

## Where to start

- **[Getting Started](getting_started.md)** — set up the folder layout,
  find the Log file, read the decompiled source.
- **[Build Your First Script](guide.md)** — an end-to-end walkthrough
  that produces a working script in four files.
- **[Main Components](api/main_components.md)** — reference for
  `ElementsBase`, `ControlSurfaceSpecification`, `ControlSurface`, and
  `Component`.
- **[Live Object Model](api/live_object_model.md)** — how to reach
  tracks, clips, devices and parameters from your script.
- **[Event Listeners](api/listeners.md)** — subscribing to changes
  pushed back from Live.

## Scope

These pages cover the `ableton.v3.control_surface` framework — the
current path for new scripts. The `ableton.v2` framework and
`pushbase` are intentionally out of scope; they are still used by
factory scripts, but new projects should target v3.

The `v3` framework was introduced during the Live 11 cycle and is the
basis of the Live 12 factory scripts: `create_mappings_function`,
`component_map`, a packaged `mode/` system, and a large set of
MIDI-editing components (`note_editor`, `step_sequence`,
`loop_selector`, `playhead`, ...).

Special thanks to [gabrielyshay](https://github.com/ggyshay) for his article on [how to make a control surface for Ableton](https://gabrielyshay.medium.com/how-to-make-a-control-surface-for-ableton-56360a0e7a2f)
which truly helped me out on getting started with writing my own custom script and therefore this documentation.