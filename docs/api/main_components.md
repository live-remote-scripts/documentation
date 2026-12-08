# Remote Script API Main Components

A v3 Remote Script is built from four pieces that plug into each other:

| Piece                        | Responsibility                                                       |
|------------------------------|----------------------------------------------------------------------|
| `__init__.create_instance`   | Entry point Live calls to construct your script                      |
| `ElementsBase` subclass      | Declares the physical controls (encoders, buttons, pads, SysEx)      |
| `ControlSurfaceSpecification`| Static configuration — elements class, components, mappings, skin    |
| `ControlSurface` subclass    | Runtime object; owns components, listens to Live, talks to hardware  |

The rest of this page walks through each of them.

## `__init__`

If you are new to python, you might have recognized, that within each directory
in a python project, there is a `__init__.py` file. This file initializes
a [regular python package](https://docs.python.org/3/reference/import.html#regular-packages)
and everything within this file is executed when the package is imported.

The entrypoint for **every** Custom Remote Script is the `create_instance` function
within the `__init__` file. The function needs to return your custom implementation of
the `ControlSurface`. The function has one call argument `c_instance` which is
an opaque handle to the native (C++) side of Live. You never use it directly;
`ControlSurface` takes care of passing it through.

Live will call this function whenever you select the remote script in the
preferences or on application start if it has been selected previously.

```python
# __init__.py

from ableton.v3.control_surface import ControlSurface
from .bcr_2000 import CustomBCR2000


def create_instance(c_instance) -> ControlSurface:
    return CustomBCR2000(c_instance=c_instance)
```

Whenever the import of this file, or the call of the `create_instance` function
errors, your remote script **will not** be available in Live. Tail `Log.txt`
(see *Getting Started*) to see the traceback.

## `ElementsBase`

With the `ableton.v3.control_surface.ElementsBase` class you define the interface to your
hardware controls and make them accessible for your Remote Script. Therefore you need to
inherit from the `ElementsBase` and add the control elements you want within its `__init__` function.
You do this by calling the functions available on the `ElementsBase` instance.

Each `add_*` call stores the newly created element as an attribute on
`self`. The attribute name is derived from the `name` argument by
lowercasing it and replacing spaces with underscores — nothing more.
`add_button(13, "Shift Button")` and `add_button(13, "Shift_Button")`
both expose `self.shift_button`; `add_button(13, "Shift")` would expose
`self.shift`. Factory scripts follow the convention of naming controls
after their physical label plus the element type
(`"Play_Button"`, `"Volume_Fader"`, ...) so the derived attribute reads
naturally in `create_mappings_function`.

### Factory keyword arguments

Most `add_*` methods forward unknown keyword arguments to the underlying
element factory (`create_encoder`, `create_button`, ...). The arguments
below are the ones you will reach for most often. Every one of them is
optional unless marked otherwise.

| argument              | default                                   | description                                                                                      |
|-----------------------|-------------------------------------------|--------------------------------------------------------------------------------------------------|
| `identifier`          | *(required)*                              | MIDI data byte 1 — the CC number or note number the element reacts to                            |
| `name`                | *(required)*                              | Logical name; also becomes the attribute name on `Elements` (lowercased, spaces → underscores)   |
| `channel`             | `global_channel`                          | MIDI channel (0–15). Defaults to the `global_channel` passed to `ElementsBase.__init__`          |
| `msg_type`            | `MIDI_CC_TYPE`                            | One of the `MIDI_*_TYPE` constants — see *Valid MIDI message types* below                        |
| `map_mode`            | `MapMode.Absolute`                        | *Encoders only.* How incoming values are interpreted. See *Map modes*                            |
| `mapping_sensitivity` | `DEFAULT_CONTINUOUS_PARAMETER_SENSITIVITY` (`1.0`) | *Encoders only.* Multiplier applied to relative encoder deltas                          |
| `needs_takeover`      | `True`                                    | *Encoders only.* If `True`, an absolute encoder must pass through the current value before it takes control |
| `is_feedback_enabled` | `False` for encoders, `True` for buttons  | Whether Live sends MIDI back to the element (for motorised faders, LED rings, ...)               |
| `feedback_delay`      | `0`                                       | *Encoders only.* Milliseconds Live waits after sending feedback before sending again             |
| `is_momentary`        | `True`                                    | *Buttons only.* `True` for momentary, `False` for toggle                                         |
| `led_channel`         | `None` (uses `channel`)                   | *Buttons only.* MIDI channel used when sending feedback, if different from the input channel     |

### Functions

#### `add_encoder`

Create an `EncoderElement` on channel `channel` reacting to `identifier`.

```python
elements.add_encoder(81, "Encoder_1")
# accessible afterwards as elements.encoder_1
```

#### `add_button`

Create a `ButtonElement` on channel `channel` reacting to `identifier`.

```python
elements.add_button(65, "Play_Button", msg_type=MIDI_NOTE_TYPE)
# accessible afterwards as elements.play_button
```

#### `add_modifier_button`

Same as `add_button` but marks the element as a `PrioritizedResource`.
Modifier buttons are intended to be combined with other controls via
`add_modified_control` rather than mapped on their own.

```python
elements.add_modifier_button(74, "Shift_Button")
# accessible afterwards as elements.shift_button
```

#### `add_modified_control`

Combine a base element with a modifier into a *virtual* element that is
only active while the modifier is held. Internally this wraps the
elements in a `ComboElement`.

| argument      | default | description                                                                   |
|---------------|---------|-------------------------------------------------------------------------------|
| `control`     | –       | The base element (single element *or* a `ButtonMatrixElement`)                |
| `modifier`    | –       | A modifier button created with `add_modifier_button`                          |
| `name`        | auto    | Attribute name. If omitted, a name is derived from `control` and `modifier`   |
| `is_private`  | `True`  | If `True`, the element is hidden from Live's generic mapping / auto-naming    |

If `control` is a `ButtonMatrixElement`, the whole matrix is wrapped —
you get a shifted version of the entire grid, not a single combined button.

```python
elements.add_modified_control(
    control=elements.encoder_1,
    modifier=elements.shift_button,
    name="Encoder_1_Shifted",
)
# accessible afterwards as elements.encoder_1_shifted
```

If `name` is omitted, one is derived as
`"{control.name}_{With|with}_{modifier.name}"`. The preposition is
`With` if `control.name` contains any uppercase letter, otherwise
`with`. If the modifier's name ends in `button` (case-insensitive), its
last seven characters (`"_Button"`) are dropped. For example,
`Encoder_1` + `Shift_Button` → `Encoder_1_With_Shift`, exposed as
`elements.encoder_1_with_shift`.

#### `add_encoder_matrix`

Create a two-dimensional array of encoders in one call. Rows are
iterables of MIDI identifiers; the matrix is exposed as a
`ButtonMatrixElement` (encoders included) plus a flat `_raw` list of
its cells.

| argument        | default           | description                                                     |
|-----------------|-------------------|-----------------------------------------------------------------|
| `identifiers`   | –                 | Nested list; `identifiers[row][col]` is a MIDI number           |
| `base_name`     | –                 | Name of the matrix; also the base for the cells' `.name`        |
| `channels`      | `global_channel`  | Either one channel or a nested list parallel to `identifiers`   |
| `**k`           |                   | Forwarded to each `create_encoder` call                         |

```python
elements.add_encoder_matrix(
    [[81, 82, 83, 84, 85, 86, 87, 88]],
    "Encoders",
)
# → elements.encoders               (ButtonMatrixElement, 1×8)
# → elements.encoders_raw           (flat list of the 8 elements)
```

No attribute is created per cell. To map a single cell, use an indexed
reference into the raw list such as `"encoders_raw[0]"`.

Each cell still gets an element `.name` (shown in Live and in
`Log.txt`). For 1-D matrices (one row) it is `"{sub_name}_{col}"`, where
`sub_name` is `base_name` with a trailing `"s"` stripped (so
`"Encoders"` → `Encoder_0`). For 2-D matrices it is
`"{col}_{sub_name}_{row}"`. Both `add_encoder_matrix` and
`add_button_matrix` are thin wrappers over the generic
`add_matrix(identifiers, base_name, channels=None, element_factory=None,
name_factory=None, is_private=False, **k)`.

#### `add_button_matrix`

Identical to `add_encoder_matrix` but creates `ButtonElement`s. Use this
for pads, clip-launch grids, and button rows.

```python
elements.add_button_matrix(
    [[65, 66, 67, 68, 69, 70, 71, 72]],
    "Row_1_Buttons",
)
# → elements.row_1_buttons          (ButtonMatrixElement)
# → elements.row_1_buttons_raw      (flat list of the 8 ButtonElements)
```

The `ableton.v3.control_surface.create_matrix_identifiers(start, stop, width, flip_rows=False)`
helper is handy for chunking a contiguous range of MIDI numbers into
rows.

#### `add_submatrix`

Carve out a rectangular slice of an existing matrix and expose it under
a new name. Handy when you want to map part of a grid to one component
and another slice to a different one.

| argument      | default    | description                                                 |
|---------------|------------|-------------------------------------------------------------|
| `matrix`      | –          | The source `ButtonMatrixElement`                            |
| `name`        | –          | Attribute name of the resulting slice                       |
| `columns`     | full width | `(start, stop_exclusive)` column range                      |
| `rows`        | full height| `(start, stop_exclusive)` row range                         |

#### `add_sysex_element`

Create a `SysexElement` that reacts to a specific SysEx header and can
send SysEx back. Use this for identity requests or non-trivial display
protocols.

#### `add_sysex_display_line`

Create a paired `SysexElement` + `DisplayLineElement` representing a
single line of a hardware display that is addressed via SysEx. The
`DisplayLineElement` is what display renderers write text into; the
underlying SysEx sender is wrapped automatically. Takes the same
`identifier` / `name` / `send_message_generator` triple as
`add_sysex_element`, plus an optional `default_formatting`.

#### `add_element`

Escape hatch — hand an arbitrary factory and store the resulting element
under the given `name`.

### Valid MIDI message types

```python
from ableton.v3.control_surface import (
    MIDI_NOTE_TYPE,
    MIDI_CC_TYPE,
    MIDI_PB_TYPE,
    MIDI_SYSEX_TYPE,
)
# MIDI_INVALID_TYPE is only re-exported from ableton.v2.control_surface.
```

### Map modes

`map_mode` controls how incoming MIDI bytes are interpreted for encoders.
Pass a value from `ableton.v3.control_surface.MapMode`, which is a thin
wrapper over `Live.MidiMap.MapMode`:

| `MapMode.*`            | Underlying `Live.MidiMap.MapMode`     | When to use                                               |
|------------------------|---------------------------------------|-----------------------------------------------------------|
| `Absolute`             | `absolute`                            | 7-bit absolute encoders / faders (default)                |
| `Absolute14Bit`        | `absolute_14_bit`                     | 14-bit high-resolution absolute controllers               |
| `AccelSignedBit`       | `relative_signed_bit`                 | Relative encoders using a sign bit (with Live-side acceleration) |
| `AccelSignedBit2`      | `relative_signed_bit2`                | Variant used by some Akai hardware                        |
| `AccelBinaryOffset`    | `relative_binary_offset`              | Centered around 64; deltas are value − 64                 |
| `AccelTwoCompliment`   | `relative_two_compliment`             | Two's complement deltas                                   |
| `LinearSignedBit`      | `relative_smooth_signed_bit`          | Signed-bit without Live-side acceleration (linear)        |
| `LinearSignedBit2`     | `relative_smooth_signed_bit2`         | Linear version of SignedBit2                              |
| `LinearBinaryOffset`   | `relative_smooth_binary_offset`       | Linear version of BinaryOffset                            |
| `LinearTwoCompliment`  | `relative_smooth_two_compliment`      | Linear version of TwoCompliment                           |

The `Accel*` modes ask Live to apply its own acceleration curve on top of
the hardware's deltas; the `Linear*` (`relative_smooth_*`) modes pass
deltas through untouched.

If your encoder "jumps" or only moves in one direction, you almost
certainly have the wrong `map_mode`.

### Example

For our example we just want to access the first encoder row and the
first button row of the **BCR2000**.

```python
# elements.py

from ableton.v3.control_surface import MIDI_CC_TYPE, ElementsBase


class BCR2000Elements(ElementsBase):

    def __init__(self, *a, **k):
        super().__init__(*a, **k)
        self.add_encoder_matrix(
            [[81, 82, 83, 84, 85, 86, 87, 88]],
            "Encoders",
            msg_type=MIDI_CC_TYPE,
        )
        self.add_button_matrix(
            [[65, 66, 67, 68, 69, 70, 71, 72]],
            "Row_1_Buttons",
            msg_type=MIDI_CC_TYPE,
            is_momentary=True,
        )
```

## `ControlSurfaceSpecification`

The Specification is the base configuration of your Remote Control Script. To create
your own `Specification` you inherit from the `ableton.v3.control_surface.ControlSurfaceSpecification`
class and set the properties you want to configure.

`ControlSurfaceSpecification` is a `types.SimpleNamespace` subclass, so
you can also add any attribute your script wants to read later — it
doesn't have to be one of the built-in slots.

### Core properties

| property                   | type                                           | description                                                                                                                       |
|----------------------------|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `elements_type`            | `Type[ElementsBase]`                           | **Required.** Your `ElementsBase` subclass                                                                                        |
| `control_surface_skin`     | `Skin`                                         | Color palette used for LED feedback. Defaults to `default_skin`                                                                   |
| `create_mappings_function` | `Callable[[ControlSurface], Dict[str, dict]]`  | Function returning `{"ComponentName": {"control_name": "element_name", ...}}` — wires element attributes to component controls. Defaults to `lambda *x: {}` |
| `component_map`            | `Dict[str, Type[Component]]`                   | *Additional* named components (your own, or overrides of built-ins). Merged over the [built-in names](#built-in-component-names). Defaults to `{}` |

### Session ring

| property                                    | default | description                                                      |
|---------------------------------------------|---------|------------------------------------------------------------------|
| `num_tracks`                                | `8`     | Width of the session ring                                        |
| `num_scenes`                                | `1`     | Height of the session ring                                       |
| `include_returns`                           | `False` | Include return tracks in the ring                                |
| `include_master`                            | `False` | Include the master track                                         |
| `right_align_non_player_tracks`             | `False` | Pin return/master to the right edge                              |
| `snap_track_offset`                         | `False` | Snap the track offset to multiples of `num_tracks`               |
| `link_session_ring_to_track_selection`      | `False` | Scroll the ring to follow Live's selected track                  |
| `link_session_ring_to_scene_selection`      | `False` | Scroll the ring to follow Live's selected scene                  |
| `session_ring_component_type`               | `SessionRingComponent` | Override for custom ring behaviour                      |
| `target_track_component_type`               | `TargetTrackComponent` | Override                                                 |

### Device & parameter control

| property                           | default                                     | description                                           |
|------------------------------------|---------------------------------------------|-------------------------------------------------------|
| `device_provider_type`             | `DeviceProvider`                            | Override to customise which device gets controlled    |
| `parameter_bank_definitions`       | `BANK_DEFINITIONS`                          | Per-device bank layouts for parameter banking         |
| `parameter_bank_size`              | `DEFAULT_BANK_SIZE`                         | Number of parameters per bank                         |
| `continuous_parameter_sensitivity` | `DEFAULT_CONTINUOUS_PARAMETER_SENSITIVITY`  | Default sensitivity multiplier for continuous params  |
| `quantized_parameter_sensitivity`  | `DEFAULT_QUANTIZED_PARAMETER_SENSITIVITY`   | Default sensitivity multiplier for quantized params   |

### Auto-arm

| property                     | default              | description                                                 |
|------------------------------|----------------------|-------------------------------------------------------------|
| `include_auto_arming`        | `False`              | Enable implicit arming for MIDI-track selection             |
| `auto_arm_component_type`    | `AutoArmComponent`   | Override                                                    |

### Feedback & colors

| property                        | default                         | description                                      |
|---------------------------------|---------------------------------|--------------------------------------------------|
| `feedback_channels`             | `None`                          | Extra MIDI channels used for LED feedback        |
| `playing_feedback_velocity`     | `BasicColors.ON.midi_value`     | Velocity sent for playing-clip feedback          |
| `recording_feedback_velocity`   | `BasicColors.ON.midi_value`     | Velocity sent for recording-clip feedback        |
| `background_priority`           | `LOW_PRIORITY`                  | Priority of the implicit background component that takes ownership of controls no component is grabbing |

### Identification handshake

If your controller responds to the standard *device identity request*
SysEx, set one of the response properties below. Components are still
created at startup either way; what waits for a matching identity
response is the `hello_messages`, the state refresh to the hardware,
the session ring and auto-arm. Auto-arm (`include_auto_arming`) only
works when an identity response is configured.

| property                         | default                             | description                                           |
|----------------------------------|-------------------------------------|-------------------------------------------------------|
| `identity_response_id_bytes`     | `None`                              | Expected manufacturer/device bytes in the reply       |
| `custom_identity_response`       | `None`                              | Full custom response bytes, overrides the above       |
| `identity_request`               | `midi.SYSEX_IDENTITY_REQUEST_MESSAGE` | Bytes Live sends to probe the device                 |
| `identity_request_delay`         | `0.0`                               | Seconds to wait after the port opens before probing   |

### Lifecycle messages

| property                     | default | description                                                                   |
|------------------------------|---------|-------------------------------------------------------------------------------|
| `hello_messages`             | `None`  | SysEx bytes sent once on connect                                              |
| `goodbye_messages`           | `None`  | SysEx bytes sent on disconnect                                                |
| `send_goodbye_messages_last` | `True`  | Hold the goodbye SysEx until all other teardown messages have been sent out   |
| `recording_method_type`      | `BasicRecordingMethod` | Override to customise the behaviour of `session_record_button` and friends |

### Display

| property                | default                   | description                                                                     |
|-------------------------|---------------------------|---------------------------------------------------------------------------------|
| `display_specification` | `DisplaySpecification()`  | `DisplaySpecification` used to drive screens / LCDs / pixel displays. Replace with your own subclass; the default is a no-op |

### Example

```python
# specification.py

from typing import Dict
from ableton.v3.control_surface import (
    ControlSurface,
    ControlSurfaceSpecification,
)
from .elements import BCR2000Elements


def create_mappings(_: ControlSurface) -> Dict[str, dict]:
    return {
        "Device": {
            "parameter_controls": "encoders",
        },
    }


class BCR2000Specification(ControlSurfaceSpecification):
    elements_type = BCR2000Elements
    create_mappings_function = create_mappings
```

`"Device"` is a built-in name, so it needs no `component_map` entry.
Don't register `"Device": DeviceComponent` yourself: the built-in entry
is pre-configured with this specification's `parameter_bank_definitions`,
`parameter_bank_size` and sensitivity settings, and a bare
`DeviceComponent` would discard them.

## `ControlSurface`

The `ControlSurface` represents your controller at runtime. Live
instantiates it once when the script is selected and disposes of it when
the user switches to another script.

A minimal subclass only has to call `super().__init__` with the
specification *class* (not an instance — on an instance
`create_mappings_function` becomes a bound method and receives an extra
argument):

```python
# bcr_2000.py

import logging

from ableton.v3.control_surface import ControlSurface
from .specification import BCR2000Specification

logger = logging.getLogger(__name__)


class CustomBCR2000(ControlSurface):

    def __init__(self, c_instance):
        super().__init__(
            specification=BCR2000Specification,
            c_instance=c_instance,
        )
        logger.info("BCR2000 remote script loaded")

    def setup(self):
        # Called once from ControlSurface.__init__. The base implementation
        # creates the components named in create_mappings_function and
        # wires their layers, so call it first; after it returns,
        # self.component_map["..."] holds the configured components.
        super().setup()
```

Unlike the legacy `_Framework.ControlSurface`, the v3 base class does
**not** expose a `log_message` method — use Python's standard `logging`
module. Everything the loggers emit lands in Live's `Log.txt` (see
*Getting Started*).

### Methods worth knowing

| method                      | purpose                                                                                        |
|-----------------------------|------------------------------------------------------------------------------------------------|
| `setup()`                   | Builds the components and modes from `create_mappings_function`. Override to add extra setup after `super().setup()` |
| `disconnect()`              | Called when the script is unloaded. Override if you hold external resources; call `super()`    |
| `show_message(msg)`         | Flash a message in Live's status bar                                                           |
| `refresh_state()`           | Re-sends the current state to the hardware (e.g. after a port reconnection)                    |
| `port_settings_changed()`   | Called by Live when the user changes MIDI ports; usually you don't override this               |
| `on_identified(response)`   | Called after a successful identity-handshake. Override for post-handshake setup                |
| `can_lock_to_devices()`     | Return `True` if the script supports the blue hand / device lock                               |

### Properties

| property           | description                                                    |
|--------------------|----------------------------------------------------------------|
| `song`             | The current `Live.Song.Song`. Use this to reach the LOM        |
| `application`      | The `Live.Application.Application` singleton                   |
| `component_map`    | `ComponentMap` of every named component: the built-ins plus `specification.component_map`. Entries are created lazily on first access |
| `elements`         | Your `ElementsBase` instance                                   |
| `device_provider`  | The object tracking which device is currently controlled       |
| `specification`    | The specification passed to `__init__`                         |
| `_c_instance`      | Opaque handle to Live's native side. `_c_instance.log_message`, `_c_instance.send_midi` and similar are available but almost never needed directly |

## `Component`

A `Component` is a self-contained piece of behaviour — the transport,
the mixer, the session grid, a custom shift page. Components declare
*controls* (not elements) as class attributes; the mapping dictionary
returned from `create_mappings_function` wires element names from
`Elements` onto those control attributes.

### Built-in components

Live ships a catalogue of ready-made components under
`ableton.v3.control_surface.components`:

| Component                        | What it maps                                            |
|----------------------------------|---------------------------------------------------------|
| `TransportComponent`             | Play / stop / record / loop / metronome / capture MIDI  |
| `RecordingComponent`             | Session- / arrangement-record logic driven by `recording_method_type` |
| `MixerComponent`                 | Volumes, pans, sends, mutes, solos, arms (per track)    |
| `SessionComponent`               | Clip grid, scene launch, stop buttons                   |
| `SessionNavigationComponent`     | Horizontal / vertical scrolling of the session ring     |
| `SessionRingComponent`           | Low-level session ring; usually configured, not mapped  |
| `SessionOverviewComponent`       | Zoomed-out overview of the session grid                 |
| `DeviceComponent`                | Parameters of the currently targeted device             |
| `DeviceBankNavigationComponent`  | Bank switching for the targeted device                  |
| `DeviceParametersComponent`      | Lower-level parameter list for a device                 |
| `ActiveParameterComponent`       | Tracks whichever parameter was last touched             |
| `ViewControlComponent`           | Track / scene selection                                 |
| `ViewToggleComponent`            | Session ↔ Arrangement                                  |
| `UndoRedoComponent`              | Undo / redo buttons                                     |
| `DrumGroupComponent`             | 16-pad drum rack layout                                 |
| `DrumGroupScrollComponent`       | Scroll / jump the drum pad window                       |
| `SlicedSimplerComponent`         | Sliced Simpler pad layout                               |
| `AccentComponent`                | Full-velocity toggle                                    |
| `AutoArmComponent`               | Implicit arm follow-selection                           |
| `InstrumentFinderComponent`      | Keeps track of the currently selected drum / Simpler instrument on the target track. Imported from `ableton.v3.control_surface`, not `.components` |
| `ClipboardComponent`             | Copy / paste / duplicate for the selected clip          |
| `NoteEditorComponent`            | MIDI note editing surface                               |
| `StepSequenceComponent`          | Step-sequencer wrapper over `NoteEditorComponent`       |
| `LoopSelectorComponent`          | Select the visible loop region within a MIDI clip       |
| `PlayheadComponent`              | Draws the playing-clip position onto a button row       |
| `GridResolutionComponent`        | Changes the grid resolution of the step sequencer       |
| `Paginator` / `NoteEditorPaginator` | Pages `NoteEditorComponent` / `StepSequenceComponent` (helper objects, not `Component` subclasses) |
| `ClipActionsComponent`           | Quantise / delete / duplicate actions on a clip         |
| `ClipSlotComponent`              | Single clip-slot view used inside `SessionComponent`    |
| `SimpleDeviceNavigationComponent`| Next / previous device on the target track              |

The MIDI-editing cluster (`NoteEditor`, `StepSequence`, `LoopSelector`,
`Playhead`, `GridResolution`, `Paginator`) is what you reach for when
your controller has a clip / step-sequencing page.

### Built-in component names

`ControlSurface.component_map` comes pre-filled with these names, so
you can use them as keys in `create_mappings_function` without
registering anything:

```
Accent, Active_Parameter, Clip_Actions, Device, Device_Navigation,
Drum_Group, Mixer, Modifier_Background, Recording, Session,
Session_Navigation, Session_Overview, Sliced_Simpler,
Translating_Background, Transport, Undo_Redo, View_Based_Recording,
View_Control, View_Toggle
```

`Background` and `Target_Track` are added during `setup()`. Some
entries (`Device`, `Recording`, `View_Based_Recording`,
`Session_Navigation`) are pre-configured from the specification, so
override them in `specification.component_map` only when you really
need a different class. The components are created lazily, on first
access, with `is_enabled=False`; `setup()` enables the ones that appear
in the mappings unless the section contains `"enable": False`.

### Control names

See the decompiled source under `ableton/v3/control_surface/components/`
for the exact control names each one exposes. For example
`TransportComponent` exposes:

```
play_button, play_toggle_button, play_pause_button, stop_button
automation_arm_button, re_enable_automation_button, capture_midi_button
loop_button, metronome_button
punch_in_button, punch_out_button
tap_tempo_button, nudge_up_button, nudge_down_button
rewind_button, fastforward_button
prev_cue_button, next_cue_button, set_cue_button
record_quantize_button
tempo_coarse_encoder, tempo_fine_encoder
arrangement_position_encoder, loop_start_encoder
```

The record buttons are not on `TransportComponent` but on
`RecordingComponent` (built-in name `"Recording"`):

```
session_record_button, session_overdub_button
arrangement_record_button, arrangement_overdub_button
new_button
```

Any of them can be wired from `create_mappings_function`. To map single
cells of a matrix, use indexed references into the flat `_raw` list
that `add_button_matrix` creates:

```python
def create_mappings(_):
    return {
        "Transport": {
            "play_button": "row_1_buttons_raw[0]",
            "stop_button": "row_1_buttons_raw[1]",
        },
        "Recording": {
            "arrangement_record_button": "row_1_buttons_raw[2]",
        },
    }
```

### Writing your own component

Inherit from `Component`, declare controls, decorate handlers.

```python
# my_component.py

import logging

from ableton.v3.base import listens
from ableton.v3.control_surface import Component
from ableton.v3.control_surface.controls import ButtonControl

logger = logging.getLogger(__name__)


class MyShiftPageComponent(Component):
    shift_button = ButtonControl()

    def __init__(self, *a, **k):
        super().__init__(*a, **k)
        self.__on_tempo_changed.subject = self.song

    @shift_button.pressed
    def shift_button(self, _):
        logger.info("shift pressed")

    @listens("tempo")
    def __on_tempo_changed(self):
        logger.info("tempo is now %s", self.song.tempo)
```

Register the component by adding it to `component_map` and (optionally)
wiring its controls in `create_mappings_function`.

| method / property        | purpose                                                             |
|--------------------------|---------------------------------------------------------------------|
| `song`                   | Live song (dependency-injected via `@depends(song=None)`)           |
| `application`            | Live application                                                    |
| `parent` / `is_root`     | Parent component and whether this component sits at the root        |
| `layer`                  | The `Layer` currently grabbing the component's controls             |
| `set_enabled(bool)`      | Enable or disable the component; disables children recursively      |
| `is_enabled(explicit=False)` | Current enabled state                                           |
| `update()`               | Inherited from `ControlManager`. Override to refresh LED state when the component is enabled; the default re-sends all control states |
| `on_enabled_changed()`   | Override to react to enable/disable transitions; the default calls `update()` |
| `add_children(*comps)`   | Register sub-components so they inherit enable/disable state        |
| `register_slot(subject, listener, event_name)` | Attach an ad-hoc listener that is torn down with the component    |
| `disconnect()`           | Override for custom cleanup; always call `super().disconnect()`     |

`Component` does **not** inherit `log_message`; use Python's `logging`
module as shown above.

Available control types live in
`ableton.v3.control_surface.controls`:

| Control                              | Notes                                                                 |
|--------------------------------------|-----------------------------------------------------------------------|
| `ButtonControl`                      | Momentary button; `@button.pressed` / `@button.released` handlers     |
| `ToggleButtonControl`                | Toggling button; use `connect_property(obj, "attr")` for LOM booleans |
| `EncoderControl`                     | Raw encoder; `@encoder.value` handler receives the delta              |
| `MappedControl`                      | Binds the element directly to a `Live.DeviceParameter.DeviceParameter` |
| `MappedButtonControl`                | Button bound to a parameter (toggle / cycle)                          |
| `InputControl` / `SendValueInputControl` | Passthrough for elements that just need raw value-in / value-out  |
| `MappedSensitivitySettingControl`    | Encoder with per-parameter sensitivity tables                         |
| `PlayableControl`                    | Pads/keys that forward note input while idle                          |
| `SendValueControl`                   | Output-only control (LED strips, meters) with no input handling       |
| `control_list(control_type, control_count)` | Declare an indexed list of identical controls (grids, pages). Extra kwargs are forwarded to each control |
| `control_matrix(control_type, **k)`  | 2-D variant of `control_list`; its dimensions come from the matrix element it is mapped to |
