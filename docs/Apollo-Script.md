# Apollo Script

Apollo 1.0.0 · Windows x64

## Test a draft

Choose an audio file, test signal, live microphone, temporary mic sample, Byte or saved recording. Play runs a copy. Original and Draft choose what you hear in headphones. Raw and Processed control the graph. Freeze stops the graph. It does not pause playback. A live application route stays on while you test. Apply or Add changes the target shown in the toolbar.

Open File → New Script window to keep another editor beside this one. Each window keeps its own tabs. Reopen additional windows in order to recover their sessions. One live microphone test and one private headphone preview can run at a time. Selecting a different tab keeps that tab’s last valid preview and draft separate. Save draft preserves incomplete work. Save revision stores a checked library version. Compare in version history lets you choose the other saved version.

Ctrl+F searches the current tab. Ctrl+H adds replacement controls. Use .* for regular expressions, parentheses for groups and $1 for the first group. Replace all is a single undo. Escape returns to the code. Choose two spaces, four spaces or a tab under View → Indentation. Tab indents a selection. Shift+Tab removes one level.

Problems lists issues across this window. F8 and Shift+F8 move through them. Use Full check if the list says Partial. A failed build has no trial time. Its earlier valid preview can still play.

## Editable examples

The [28 example files](../examples) match the editor examples of the same names. You can also open these four effects directly in Apollo Script.

- Voice Decay progressively damages a signal using stored state. Restart the preview to hear the initial state.
- Signal Hijack responds to loud passages. Lower trigger to catch quieter speech. releaseMs controls the return to the original signal.
- Animatronic combines a narrow speaker, moving sidebands and a short echo. Use motor for the spacing and metal for the blend.
- Frequency Inversion calls `mirror(x)`. At 48 kHz it maps frequency f to 8,000 − f Hz over the 0–8 kHz voice band. For example, 750 Hz becomes 7,250 Hz. Frequencies near the edges fade and higher bands are rejected. The filter adds 96 frames, or 2 ms. Transients can ring. The operation changes timbre and discards information.

## Open and edit

Open Sound → Voice effects → Add effect → Write effect. For a Byte, open its Effects tab and choose Add effect → Write effect. Select an existing custom tile and choose Edit script to revise one instance. The editor opens in a separate window. The main window and its audio stay available.

## Try an effect

1. Choose a Byte, a recording, a local audio file or a generator. You can also drop an audio file onto the graph. Test imports stay outside the Byte library. For live microphone testing, start the microphone in Apollo first.
2. Select Play. Turn on Loop and drag its start and end handles in the waveform. Click or drag in the graph to seek. Continuous preserves state between loops, while Reset on loop starts a new voice on each pass. The reset arrow clears state. Freeze holds the picture while audio continues. Stop returns to the start of the region.
3. Compare Raw and Processed. Raw enters the script. Processed leaves the last successful build. Switch Overlay to Split or Spectrum. Magnification changes the waveform display only. Hear raw and Hear draft change headphone playback. Match level follows input loudness for listening. It leaves the meters and comparison unchanged.
4. Edit the example below or open Examples. Drag Drive in Effect. Double-check the bottom bar for the build you are hearing. When a draft fails, open Problems and select the issue. Playback keeps its previous valid program until the error is fixed.
5. Save a local revision. Add effect inserts it on the displayed microphone or Byte. Apply updates an existing layer. Check the destination before applying. Adjusting Preview, opening another example and saving a revision leave the live chain alone.

```text
name Soft drive
icon 3
description "Drive the input and trim the output."
param drive 1 8 2 step 0.1 help "Gain before saturation"
param level 0 1 0.65
out=tanh(x*drive)*level
```

At low levels this raises gain. Larger values approach ±1 before the final trim. Each layer also has Mix. Set it to 0% for the original input or 100% for the complete effect. Use as defaults writes the Effect values into the draft.

**Listening and recording.** Headphone audition requires a separate selected headphone destination. Generators, loaded samples and private processing have no connection to the application feed. Recording a development sample copies up to eight minutes, about 88 MiB, of the microphone into memory. The existing microphone route continues while you record. Anyone already listening to the live microphone can hear you speak. Stop makes the captured sample available for looping. Save the original separately in Recordings if you want to keep it. Replacing or closing the test source releases it.

## Language

A program runs once per mono sample. Use UTF-8 text. Names and descriptions can include Unicode. Use letters, digits and underscores in identifiers and start with a letter or underscore. Capitalization matters. Separate statements with newlines. Use # for comments. The last statement assigns out. Spaces around an assignment are optional.

| Symbol | Meaning |
| --- | --- |
| x | Incoming audio sample, normally between −1 and 1 |
| out | Final expression, blended with x according to Mix |
| z | Previous value written with state, initially zero |
| sample | Zero-based sample count since reset |
| time | Seconds since reset |
| sampleRate | Samples per second. Apollo works at 48,000 |
| pi, true, false | π, 1 and 0 |

Use let or var to declare a local value and const for a read-only binding. Use +, -, *, /, %, <, >, <=, >=, ==, !=, and, or and not. A conditional expression uses condition ? whenTrue : whenFalse. A block starts with if and can contain else. End it with end. Protect division with a conditional when the denominator can reach zero.

```text
module shape
fn drive(a,gain)=tanh(a*gain)
endmodule
stage Input
let wet=x
repeat 2 as i
    wet=shape.drive(wet,1.2)
end
stage Level
if wet<0
    wet=wet*0.8
end
out=wet
```

Functions return one expression. Arguments are local to the call. Define a function before use. A module adds a prefix to its functions. The repeat index starts at zero. The compiler expands the count and the calls before playback. A stage labels a section.

### State and time

```text
buffer history 2400
let delayed=history[sample]
history[sample]=x+delayed*0.3
out=mix(x,delayed,0.35)
```

buffer and array reserve zeroed circular storage. Integer indices wrap at the declared length. At 48 kHz, 2,400 samples span 50 ms. memory prior=0 initializes a named value on the first sample. A later assignment updates it immediately. state writes the value of z for the next sample. Each function call site and effect instance owns its own state.

Compatible values stay with the parameter identifier and type. Playing edits retain compatible named memory. Changing the layout of that memory can trigger a reset. A paused edit rebuilds from source. Seeking uses bounded checkpoints and replay. Partial history marks incomplete reconstruction or earlier loop passes that cannot be reproduced. Use sampleRate to calculate durations.

### Controls

```text
name Tone
param cutoff 20 18000 1200 log unit "Hz" label "Cutoff" group "Tone" order 1
param mode 0 2 0 enum "Low|High|Dry" group "Tone" order 2
param invert 0 1 0 toggle advanced
param stride 1 12 1 int advanced
mixDefault 80
let y=mode==0?lowpass(x,cutoff):(mode==1?highpass(x,cutoff):x)
out=hold(y,stride)*(invert?-1:1)
```

The first four fields after param give the identifier, minimum, maximum and default. Add step for increments, unit for a suffix, label for a display name and help for hover text. Use log for positive ranges. int, toggle and enum create discrete controls. Count enum choices from zero. Use group for a heading and order to sort. Mark occasional controls advanced. Use mixDefault for the initial Mix percentage. The file and execution budgets bound the number of controls.

## Editing and recovery

| Keys | Action |
| --- | --- |
| Ctrl+N, Ctrl+O | New tab, open local file |
| Ctrl+S, Ctrl+Shift+S | Save draft, save a separate effect |
| Ctrl+Z, Ctrl+Y or Ctrl+Shift+Z | Undo, redo |
| Ctrl+F, Ctrl+H, Ctrl+G, F3 | Find, replace, go to line, next match |
| Ctrl+Space, Tab, Shift+Tab | Suggest, accept or indent, unindent |
| Ctrl+/, Ctrl+D, Alt+Up or Down | Toggle comments, duplicate, move lines |
| Ctrl+K, Ctrl+Tab | Fold a block, next tab |
| Ctrl+Enter, F1, Ctrl+click | Validate now, reference, jump to declaration |
| Ctrl+wheel, Ctrl+0 | Adjust size, reset size |
| F6, Escape | Move between code and controls, dismiss temporary UI |

Edit contains formatting. View controls wrapping, zoom and layout. Search Reference by name or concept. Try “distortion”. The expand arrow opens the complete help page below the graph. Examples opens each draft in a separate tab. Insert snippet replaces the current selection.

## Saved effects and safe recovery

Open Add effect → Custom on a microphone or Byte. Edit opens a Library only tab. File → Save revision commits the checked version. Ctrl+S preserves even broken drafts. Save as makes a separate identity. Change the name or description under the inspector menu. Select the icon to change it. Only Add puts a copy in the selected destination.

Open Manage files & versions to compare, duplicate, import, export, restore an earlier revision as new or move one revision to Trash. Removing the latest revision promotes the next valid copy. Removing the final revision removes the listing. The tag after the revision distinguishes matching names. Legacy independent files keep their own identities. Known uses match embedded source content, so identical copies can share a use. Profiles, presets, microphone layers and Bytes keep their embedded code. Review it before sharing.

Undo reverses a move. Open Trash also works after restart. Restore preserves matching names without overwriting files. Delete permanently and Empty Trash require confirmation. External exports stay outside these operations. Dirty tabs are detached from removed files. Save as creates a new identity.

## Problems and replay

Use F8 and Shift+F8 to move through issues. Open Performance for a checked draft’s trial, state size and estimated transform delay. An invalid draft has no timing. A previous good version can continue playing. Open the Watch inspector for read-only values. Snapshots capture the most recent values. A buffer watch shows its first element.

Click a line number or press F9 to set a breakpoint. F5 replays up to a block against the loaded source or a 440 Hz test signal. F10 steps one sample. Replay pauses before executing the marked line. Step a block to sample hot lines, including instrumentation overhead. Enter an expression such as age + 1 and choose Evaluate. For a replay-only state experiment enter age 0.5 and choose Set memory, then step. Restart discards replay state. Live audio continues throughout.

On Apply, Apollo checks the profile or Byte, the layer and the source you started from. Compatible changes merge. If the source or same value changed, compare the versions and either reload, add separately, save a copy, replace after review or cancel.

Modified tabs get a local draft checkpoint about 650 ms after an edit and on close. A crash can lose the last changes before that checkpoint. Reopen Write effect to recover. Review the target before applying. If the original layer was replaced or removed, reopen the current layer. Workspace geometry and editor settings live in script-workspace.ini.

## Execution and limits

A background task validates source after a 185 ms typing pause, compiles a bounded instruction stream and runs a short generated-signal trial. For a valid draft, a separate preview worker receives the prepared source and the current playback state. It computes the traces, level estimates and private headphone stream. The draft never writes to the application mixer. The status bar reports time to process a 10 ms block and script lookahead. It excludes headphone and device latency. The preview fades into changed audio over 240 samples.

Compilation budgets one thirty-second of available memory, bounded between 1 and 512 MiB. Source parsing reserves room for expansion. The source allowance is one twelfth of the budget, while the editor can open up to one quarter. A single expression uses at most 512 stack values and 32 levels. Function calls take at most 14 arguments. The chain still needs to fit the settings container. Loops are bounded and recursion is rejected. A script can operate on audio and its own numeric memory. It cannot call the OS, access files, start processes, load native code or open network connections. Imported source uses the same compiler. New live chains undergo a cost check. The 90th percentile of ten timed blocks above 7.5 ms per 10 ms block fails. Three consecutive blocks at or above 9 ms trigger suspension of a costly script after sampling layer times. An explicit revision or parameter edit retries it. Invalid arithmetic bypasses a failing instance. Output protection stays active.

The bin and spectral functions analyze a single sliding 128-sample Fourier bin, with 375 Hz spacing at 48 kHz. Use a fixed frequency for a stable measurement. delay accepts 1 through 96,000 samples of delay and clamps feedback to ±0.99. See Reference for the full signatures, examples and units.

Use fft256, fft512, fft1024, fft2048 or fft4096 with a signal and two frequency bounds in Hz. Each call passes the chosen band and delays the signal by one rectangular block. At 48 kHz the 1024-sample window adds about 21.33 ms. Abrupt block edges may be audible.

```text
out = fft1024(x, 120, 4000)
```

Byte effects before the first live Freeze stage render on a worker. Stop a pending render with Cancel render in the footer. A changed chain invalidates the pending output. The original stays in place. Audio and tails share the existing 128 MiB cache. The live portion of a chain still needs to meet the audio deadline.

## Closing tabs

Clean tabs close immediately. For changes, save a checked revision or save an invalid draft. Discard removes the edit and Cancel keeps the window open. Closing an editor does not apply its draft to live audio.

## Built-in functions

### `mirror(x)`

Reflect the lower sixth of the sample rate. Delay is 96 samples. At 48 kHz, 750 Hz maps to 7250 Hz and back. The analytic filter rejects frequencies outside 0 to 8 kHz. Expect rolloff near the edges and a little ringing.

`mirror(x)`

### `fft256(x,fromHz,toHz)`

Keep bins in a frequency band. 256 frames of latency. One rectangular block at a time. Use 0 to sampleRate / 2 for a delayed copy. Cost grows with log2 of the window. Hard boundaries may click.

`fft256(x, 120, 4000)`

### `fft512(x,fromHz,toHz)`

Keep bins in a frequency band. 512 frames of latency. One rectangular block at a time. Use 0 to sampleRate / 2 for a delayed copy. Cost grows with log2 of the window. Hard boundaries may click.

`fft512(x, 120, 4000)`

### `fft1024(x,fromHz,toHz)`

Keep bins in a frequency band. 1024 frames of latency. One rectangular block at a time. Use 0 to sampleRate / 2 for a delayed copy. Cost grows with log2 of the window. Hard boundaries may click.

`fft1024(x, 120, 4000)`

### `fft2048(x,fromHz,toHz)`

Keep bins in a frequency band. 2048 frames of latency. One rectangular block at a time. Use 0 to sampleRate / 2 for a delayed copy. Cost grows with log2 of the window. Hard boundaries may click.

`fft2048(x, 120, 4000)`

### `fft4096(x,fromHz,toHz)`

Keep bins in a frequency band. 4096 frames of latency. One rectangular block at a time. Use 0 to sampleRate / 2 for a delayed copy. Cost grows with log2 of the window. Hard boundaries may click.

`fft4096(x, 120, 4000)`

### `abs(x)`

Magnitude without the sign. Turn both halves positive.

`abs(x)`

### `tanh(x)`

Smoothly limit a value to the range −1 to 1. Round off louder peaks.

`tanh(x * 3)`

### `sin(radians)`

Sine of an angle, between −1 and 1. Fold peaks back toward zero.

`sin(x * 4)`

### `cos(radians)`

Cosine of an angle, between −1 and 1. Modulate the signal with a cosine.

`x * cos(time * 8)`

### `clip(x)`

Hard limit to −1 through 1. Cut off peaks above full scale.

`clip(x * 2)`

### `min(a,b)`

Return the smaller value. Limit positive peaks only.

`min(x, 0.3)`

### `max(a,b)`

Return the larger value. Limit negative peaks only.

`max(x, -0.3)`

### `clamp(x,low,high)`

Limit a number to the specified interval. Set a lower clipping threshold.

`clamp(x, -0.4, 0.4)`

### `sqrt(x)`

Square root of a nonnegative value. Expand low magnitudes.

`sqrt(abs(x))`

### `exp(x)`

Raise e to a power. Fade out over time.

`x * exp(-time)`

### `log(positive)`

Natural logarithm of a positive value. Compress a positive magnitude.

`log(1 + abs(x))`

### `pow(base,power)`

Raise the base to the requested power. Reduce small values more than large ones.

`pow(x, 3)`

### `floor(x)`

Round down to an integer. Quantize to eighths.

`floor(x * 8) / 8`

### `round(x)`

Round to the nearest integer. Reduce amplitude resolution.

`round(x * 16) / 16`

### `mix(a,b,amount)`

Interpolate from a to b. Use 0 to 1 for a blend. Combine dry and driven audio equally.

`mix(x, tanh(x * 3), 0.5)`

### `db(decibels)`

Convert gain in dB to a linear multiplier. Reduce level by about half.

`x * db(-6)`

### `toDb(amplitude)`

Return magnitude in dB with a −120 dB floor. Scale the decibel reading to a small signal.

`toDb(x) / 120`

### `osc(hz)`

Free-running sine oscillator from −1 to 1. Generate a quiet A tone.

`osc(440) * 0.1`

### `saw(hz)`

Bipolar ramp oscillator. High frequencies can alias. Generate a low sawtooth.

`saw(100) * 0.1`

### `noise()`

Repeatable uniform noise from −1 to 1. Produce low-level white noise.

`noise() * 0.02`

### `random(low,high)`

Return a pseudo-random value in the range. Vary gain each sample.

`x * random(0.8, 1)`

### `smooth(x,ms)`

One-pole smoothing with a time constant in ms. Soften sharp changes.

`smooth(x, 0.1)`

### `coeff(hz)`

Return a one-pole smoothing coefficient for a cutoff. Use the filter coefficient as a gain.

`x * coeff(2000)`

### `lowpass(x,hz)`

Return the low frequencies of a one-pole filter. Reduce treble above 1.5 kHz.

`lowpass(x, 1500)`

### `highpass(x,hz)`

Subtract a one-pole low pass from the input. Reduce low rumble.

`highpass(x, 180)`

### `resonant(x,hz,q)`

Two-pole low pass. Q from 0.2 to 12 sets resonance. Emphasize the filter cutoff.

`resonant(x, 1200, 2)`

### `envelope(x,attack,release)`

Follow absolute level with separate rise and fall times. Measure peaks with a slower release.

`envelope(x, 5, 80)`

### `rms(x,ms)`

Square root of smoothed squared level. Measure short-term loudness.

`rms(x, 30)`

### `hold(x,samples)`

Take one sample and hold it for a fixed number of samples. Reduce the effective sample rate by five.

`hold(x, 5)`

### `delay(x,ms,feedback)`

Read a fractional delay tap and feed part of it back. Repeat the signal every 220 ms.

`delay(x, 220, 0.35)`

### `bin(x,hz)`

Magnitude of the nearest 128-point DFT bin. The window holds 128 samples. Measure energy near 750 Hz at 48 kHz.

`bin(x, 750)`

### `spectral(x,hz,gain)`

Rescale one sliding DFT bin and reconstruct its contribution. Subtract the 1.5 kHz bin at 48 kHz.

`spectral(x, 1500, 0)`
