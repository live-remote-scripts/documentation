# Getting Started

## What a Remote Script is

A Remote Script is a Python package that Live loads at startup when it is
selected as a *Control Surface* in **Preferences → Link / Tempo / MIDI**. It
receives MIDI from your controller, translates it into actions on the Live
object model (tracks, clips, devices...), and sends MIDI back to update
LEDs, encoder rings, or displays.

This guide uses the modern framework under `ableton.v3.control_surface`.
Older scripts and some factory scripts still use `ableton.v2`; when in
doubt, prefer v3 for new projects.

## Reading the decompiled bindings

Ableton does not publish an official SDK. The usual workflow is to read
the decompiled Python shipped with Live and copy the patterns it uses.

A maintained decompile is available at
[AbletonLive11_MIDIRemoteScripts](https://github.com/gluon/AbletonLive11_MIDIRemoteScripts).
Clone it somewhere and keep it open while you code — this documentation
assumes you can grep it when a signature is missing.

The same files ship inside the Live app bundle. On macOS they live in:

```
/Applications/Ableton Live 11 Suite.app/Contents/App-Resources/MIDI Remote Scripts/
```

The files there are compiled `.pyc`; the decompiled repo is easier to read.

## Where to put your script

Live scans a user-level *Remote Scripts* folder on startup. Create a
subdirectory per script — the directory name is what appears in the
*Control Surface* dropdown in Preferences.

| OS      | Path                                                       |
|---------|------------------------------------------------------------|
| macOS   | `~/Music/Ableton/User Library/Remote Scripts/`             |
| Windows | `%USERPROFILE%\Documents\Ableton\User Library\Remote Scripts\` |

Live is not officially supported on Linux; if you're running it under
Wine, the folder lives inside your Wine prefix next to the rest of the
*User Library*.

A minimal layout:

```
Remote Scripts/
└── BCR2000/
    ├── __init__.py
    ├── bcr_2000.py
    ├── elements.py
    └── specification.py
```

During development, symlinking your project folder into *Remote Scripts*
is usually more convenient than copying:

```bash
ln -s /path/to/your/repo/BCR2000 \
    "$HOME/Music/Ableton/User Library/Remote Scripts/BCR2000"
```

Restart Live after adding, renaming, or removing a script. Edits to
existing files are picked up on the next restart as well — Live does not
reload Python at runtime.

## Tailing the log

Live writes a rolling `Log.txt` that is your primary debugging channel —
there is no debugger. Anything your script sends through Python's
`logging` module, plus uncaught exceptions and tracebacks from Live's
Python host, ends up here.

| OS      | Path                                                           |
|---------|----------------------------------------------------------------|
| macOS   | `~/Library/Preferences/Ableton/Live 11.x.y/Preferences/Log.txt` |
| Windows | `%USERPROFILE%\AppData\Roaming\Ableton\Live 11.x.y\Preferences\Log.txt` |

```bash
tail -f "$HOME/Library/Preferences/Ableton/Live 11.3.21/Preferences/Log.txt"
```

The `11.x.y` part changes with every Live patch release; the directory
name matches the version string shown in *Live → About*.

Import errors, syntax errors, and uncaught exceptions in your script all
land here with a full traceback. If your script does not show up in the
*Control Surface* dropdown at all, this is the first place to check.

## Example project

The rest of this documentation builds a small script for the
[Behringer BCR2000](https://www.behringer.com/product.html?modelCode=0808-AAA)
— 32 encoders and 20 buttons over MIDI CC. It is simple enough to keep
the examples short but exercises the main pieces: `ElementsBase`,
`ControlSurfaceSpecification`, `ControlSurface`, and one `Component`.
