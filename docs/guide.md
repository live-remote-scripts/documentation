<p class="lrs-eyebrow">Guide</p>

# Building Your First Remote Script

This page walks through a minimal but working Remote Script for the
Behringer BCR2000 end-to-end. The patterns here apply to any Class-Compliant
MIDI controller — swap the MIDI numbers and the file names.
{ .lrs-lead }

<div class="lrs-meta">
  <span>Behringer BCR2000</span>
  <span>ableton.v3</span>
  <span>4 files</span>
  <span>Live 12</span>
</div>

## <span class="lrs-step">01</span> Lay out the package { #1-lay-out-the-package }

Create a folder under Live's user Remote Scripts directory (see
[Getting Started](getting_started.md) for paths):

``` text title="BCR2000/"
BCR2000/
├── __init__.py
├── elements.py
├── specification.py
└── bcr_2000.py
```

!!! warning "Live fails silently"

    Restart Live after creating the folder. If anything goes wrong at
    import time, Live silently drops the script — tail `Log.txt` to see
    the traceback.

## <span class="lrs-step">02</span> Declare the hardware { #2-declare-the-hardware }

`elements.py` is the physical layer. One `add_*` call per set of
controls.

``` python title="elements.py" linenums="1"
from ableton.v3.control_surface import MIDI_CC_TYPE, ElementsBase


class BCR2000Elements(ElementsBase):
    def __init__(self, *a, **k):
        super().__init__(*a, **k)

        # Top row of 8 encoders
        self.add_encoder_matrix(
            [[81, 82, 83, 84, 85, 86, 87, 88]],
            "Encoders",
            msg_type=MIDI_CC_TYPE,
        )

        # Function row
        self.add_button_matrix(
            [[65, 66, 67, 68, 69, 70, 71, 72]],
            "Buttons",
            msg_type=MIDI_CC_TYPE,
        )

        # Discrete transport buttons — note the "_Button" suffix so
        # attribute names come out as play_button / stop_button / etc.
        self.add_button(73, "Play_Button", msg_type=MIDI_CC_TYPE)
        self.add_button(74, "Stop_Button", msg_type=MIDI_CC_TYPE)
        self.add_button(75, "Record_Button", msg_type=MIDI_CC_TYPE)
```

!!! note "Naming matters"

    The attribute name attached to `self` is just
    `name.lower().replace(' ', '_')`, so `"Play"` would become
    `self.play`, not `self.play_button`. The mapping dict below assumes the
    `_button` suffix.

## <span class="lrs-step">03</span> Describe the controller { #3-describe-the-controller }

`specification.py` says *what the controller is capable of* and
*how its elements map onto components*.

``` python title="specification.py" linenums="1"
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
        "Transport": {
            "play_button": "play_button",
            "stop_button": "stop_button",
        },
        "Recording": {
            "arrangement_record_button": "record_button",
        },
    }


class BCR2000Specification(ControlSurfaceSpecification):
    elements_type = BCR2000Elements
    create_mappings_function = create_mappings
```

The top-level keys (`"Device"`, `"Transport"`, `"Recording"`) name
components. These three are built in, so `component_map` stays empty —
see [Built-in component names](api/main_components.md#built-in-component-names).

Mapping keys on the left are *control* names declared on the component
class (see the component's source under
`ableton/v3/control_surface/components/`). Values on the right are
*element* attribute names on your `ElementsBase` subclass — the
snake_cased form of the `name` you passed to each `add_*` call. If a key
names a control that doesn't exist on the component, the script fails
to load with an `UnhandledElementError`.

## <span class="lrs-step">04</span> Wire the entry point { #4-wire-the-entry-point }

`bcr_2000.py` ties the specification to the running surface, and
`__init__.py` is what Live imports.

``` python title="bcr_2000.py" linenums="1"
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
        logger.info("BCR2000 loaded")
```

!!! note "Pass the class, not an instance"

    Pass the specification *class*, not an instance — that is what the
    factory scripts do. On an instance, Python binds
    `create_mappings_function` as a method, so `create_mappings` receives
    an extra argument and the script fails to load with a `TypeError`.

``` python title="__init__.py" linenums="1"
from .bcr_2000 import CustomBCR2000


def create_instance(c_instance):
    return CustomBCR2000(c_instance=c_instance)
```

## <span class="lrs-step">05</span> Select it in Live { #5-select-it-in-live }

In Live's preferences (**Link / Tempo / MIDI**), pick *BCR2000* as a
*Control Surface*. Choose your controller's MIDI input/output in the
*Input* and *Output* columns to the right. The script is live as soon
as both dropdowns are set.

!!! next "Check it worked"

    You should see the `BCR2000 loaded` line appear in `Log.txt`. Turning
    an encoder should now move the currently selected device's parameters.

## <span class="lrs-step">06</span> Add custom behaviour { #6-add-custom-behaviour }

To do something the stock components don't cover, write your own:

``` python title="tempo_nudge.py" linenums="1"
from ableton.v3.control_surface import Component
from ableton.v3.control_surface.controls import ButtonControl


class TempoNudgeComponent(Component):
    nudge_up_button = ButtonControl()
    nudge_down_button = ButtonControl()

    @nudge_up_button.pressed
    def nudge_up_button(self, _):
        self.song.tempo = min(999.0, self.song.tempo + 1.0)

    @nudge_down_button.pressed
    def nudge_down_button(self, _):
        self.song.tempo = max(20.0, self.song.tempo - 1.0)
```

Register it in `component_map` on your specification (built-in
components such as `"Device"` and `"Transport"` don't need an entry):

``` python title="specification.py" linenums="1"
def create_mappings(_):
    return {
        "TempoNudge": {
            "nudge_up_button": "buttons_raw[0]",
            "nudge_down_button": "buttons_raw[1]",
        },
        # ...
    }


class BCR2000Specification(ControlSurfaceSpecification):
    elements_type = BCR2000Elements
    create_mappings_function = create_mappings
    component_map = {
        "TempoNudge": TempoNudgeComponent,
    }
```

`add_button_matrix([[65, 66, ...]], "Buttons")` exposes only two
attributes: `buttons` (the whole `ButtonMatrixElement`) and
`buttons_raw` (a flat list of its cells). There is no per-cell attribute
like `button_0`; to map a single cell, index into the raw list as shown
above.

!!! next "Next up"

    See [Event Listeners](api/listeners.md) when you need to react to Live
    pushing changes back (tempo, selection, clip playback, ...).

## <span class="lrs-step">07</span> Debugging checklist { #debugging-checklist }

| Symptom | Cause and fix |
| --- | --- |
| Script missing from the dropdown | Import error. Check `Log.txt`. |
| Controls do nothing | MIDI numbers or `msg_type` wrong. Watch the input with a MIDI monitor and compare to your `add_*` calls. |
| Encoders jump or only move one way | Wrong `map_mode`. |
| Mapping key errors in `Log.txt` | The control name on the left-hand side of your mapping does not exist on the component. Open the component source and verify the attribute names. |
| Python changes not picked up | You must restart Live. |
