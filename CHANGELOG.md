# Apollo 1.0.0

19 December 2026. Windows 11 x64, driverless.

Process, monitor and record a microphone. Play Bytes, write effects in Apollo Script and choose audio timing and update preferences.

## Menus

- Click an open Script heading again to close it. Select another heading to switch. Apollo finishes drawing the menu before it becomes visible.

## Settings and sound

- Search Settings with Ctrl+F. Use the arrow keys to inspect themes, Enter to apply and Escape to return to the current choice. Follow Windows appearance with System.
- Apollo drops stale capture samples that predate Start when Windows provides a reliable timestamp. Stop clears the microphone queues and pending Script and graph data.
- Dropdowns follow the control while scrolling. Move diagonally from Profiles into the submenu or select another action directly.

## Windows notification area

Left-click the waveform to open Apollo. Middle-click to toggle microphone mute. Right-click to start or stop audio, monitor yourself, toggle processing or effects, switch profiles, open Settings or exit. The tooltip includes microphone, effect and recording status. A verified update appears here when eligible.

## Sound and recording

- Adjust the equalizer, dynamics and microphone effects while watching the input and processed signal. Compare a draft privately through headphones.
- Arrange effects in rows. Rename a layer, toggle it, drag it into place or remove it and use Undo. Use the arrow keys to select, Ctrl+Left or Ctrl+Right to move, Space to toggle and Shift+F10 for commands.
- Pitch Shift chooses its window automatically. Use semitones or a ratio, then set Mix. Balanced, Low latency, High quality and Custom change scheduling and device buffers. They use the same pitch algorithm.
- Apollo processes audio at 48 kHz. Each device uses its own shared format. A 44.1 kHz microphone can feed 48 kHz headphones or the reverse.
- Inspect queue depth, device padding, processing time and underruns in Settings. Windows and device delays vary.
- Choose input, headphones and an optional application output in Routing. Manage takes in Recordings.

## Bytes, keybinds and Script

- Organize soundboard clips by collection. Choose playback behavior and apply effects per Byte.
- Assign shortcuts by category, target and action. Toggle a chain, hold a control, freeze audio for a set duration or change an effect parameter over time.
- Open multiple Script windows, test edits in headphones and keep invalid drafts separate from live processing. Close a changed tab to save a revision, save a draft, discard or cancel.
- Choose an appearance, change motion or use instant movement. Application menus follow the theme.

## Installation and updates

- Install for the current Windows account or all users. Setup detects an existing installation. The application does not install a driver.
- Notify me is the default. Manual disables scheduled checks. Automatic is opt-in. Updating briefly interrupts audio and restarts Apollo.
- Release records use a separate update signature. Windows can show an unknown publisher warning for this build.

## Limits

A receiving application needs a compatible audio route. The setup package contains no virtual microphone. A stack of pitch shifts accumulates delay. The offline archive contains the same installer and documentation. It does not provide a separate portable installation.
