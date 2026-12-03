# Décor changelog

## v0.3

- New support for `EventSource` (server-sent events) on local networks, which is
  particularly interesting for talking to home devices.
- Cleanly restore widget zoom state after dismissing the decor while an art
  widget is zoomed.
- Ask user permission for starting a shortcut from a widget. Permission can be
  granted for a single shortcut, or for the widget to start any shortcut.
- WCK: Allow use of real shortcuts during development. Asks for permission,
  which resets when the session ends.
- WCK: Don't allow the error console at the top of the window, where it bugs
  out, just the bottom.

## v0.2

- Widget flip is done along the visible center.
- Widget front placement is restored after flipping back from the back.

## v0.1 Initial release

Build 80 was the initial release of Décor.
