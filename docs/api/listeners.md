# Event Listeners

Most LOM objects emit change events — tempo changes, track selection,
clip playback, parameter edits. A Remote Script subscribes to those
events instead of polling. The decorators live in `ableton.v3.base`.

## `@listens`

Subscribe to a single named event on a single subject.

```python
from ableton.v3.base import listens
from ableton.v3.control_surface import Component


class TempoReporter(Component):

    def __init__(self, *a, **k):
        super().__init__(*a, **k)
        self.__on_tempo_changed.subject = self.song

    @listens("tempo")
    def __on_tempo_changed(self):
        self.log_message(f"tempo is now {self.song.tempo}")
```

A few rules of thumb:

- The decorator attaches a *slot* to the method. You activate it by
  setting `.subject` on the slot (usually in `__init__`).
- Set `.subject = None` to detach. Assigning a new subject detaches
  the old one automatically.
- Event names come from the `add_*_listener` / `remove_*_listener` API
  on LOM objects. If `Song` has `add_tempo_listener`, the event name is
  `"tempo"`.
- Double-underscore prefixed method names are mangled by Python, which
  prevents naming collisions when you have many listeners — this is
  the convention the official scripts follow. Note that inside the
  class body you refer to the slot as `self.__on_x_changed`, but after
  mangling the attribute is `self._ClassName__on_x_changed`; follow the
  pattern you see in `TransportComponent` and similar if you need to
  set the subject from outside the defining class.
- Most LOM events pass no arguments — the subject is implicit, so the
  handler reads the current value off `self.subject`/`self.song`.
  A few (`is_identified`, `@listenable_property` notifications, and
  anything declared with `__events__`) pass the new value as a single
  positional argument. When in doubt, check how the stock components
  call the matching `notify_*` method.

### Nested paths

`@listens` accepts dotted paths that follow references through the LOM:

```python
@listens("view.selected_track")
def __on_selected_track_changed(self):
    track = self.song.view.selected_track
    ...
```

The slot re-subscribes along the chain automatically when any
intermediate reference changes.

## `@listens_group`

Subscribe to the *same* event on many subjects at once. The handler is
invoked once per subject, with the subject as its argument.

```python
from ableton.v3.base import listens_group


class ArmWatcher(Component):

    def __init__(self, *a, **k):
        super().__init__(*a, **k)
        self.__on_arm_changed.replace_subjects(self.song.tracks)

    @listens_group("arm")
    def __on_arm_changed(self, track):
        self.log_message(f"{track.name}.arm = {track.arm}")
```

Use `replace_subjects([...])` to swap the whole set of subjects — for
example when the number of tracks changes.

## `@listenable_property`

Turn a property on one of *your* objects into something others can
subscribe to with `@listens`. Call `notify_<name>()` after the value
changes.

```python
from ableton.v3.base import listenable_property


class ShiftPage:

    def __init__(self):
        self._active = False

    @listenable_property
    def active(self):
        return self._active

    @active.setter
    def active(self, value):
        if value != self._active:
            self._active = value
            self.notify_active()
```

Any `@listens("active")` slot with its `.subject` set to a `ShiftPage`
instance will fire whenever `active` flips.

## Lifetime and cleanup

Slots created inside a `Component` are torn down automatically when the
component disconnects, so you usually don't manage them explicitly. If
you attach a slot to an object that outlives the component (which is
unusual), set its `.subject = None` from `disconnect()`.
