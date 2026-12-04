# RetroScope

RetroScope is an STM32F407G-DISC1 oscilloscope prototype built in C with STM32 HAL and STM32CubeIDE. The project began as HAL fundamentals practice and now lives under `projects/RetroScope`.

## Hardware and current configuration

- ST7796S 480 × 320 SPI display; SPI1 nominally 24 MHz.
- ADC1 channel 0 on PA0, triggered by TIM2 at nominally 10 kHz.
- DMA2 Stream0, channel 0, circular acquisition: 1,604 samples, two 802-sample halves.
- TIM3 CH1 on PB4 supplies a nominal 200 Hz, 50% duty-cycle test signal.
- Test connection: PB4 through a 1 kΩ resistor to PA0 on the same board.
- Display wiring: PA4 CS, PA5 SCK, PA7 MOSI, PB0 reset, PB1 data/command.
- Run/Stop pushbutton: PE7 to GND, generated label `RUN_STOP_BTN`.
- Mode pushbutton: PE8 to GND, generated label `MODE_BTN`.
- SELECT pushbutton: PE9 to GND, generated label `SELECT_BTN`.
- Decrease (−) pushbutton: PE10 to GND, generated label `DECREASE_BTN`.
- Increase (+) pushbutton: PE11 to GND, generated label `INCREASE_BTN`.
- All five buttons are normally open inputs with internal pull-ups: released = high, pressed = low. They share board GND; no external pull-up is required for this setup. Use contacts that connect only when pressed, and disconnect power before changing wiring.

## Architecture

DMA callbacks validate the source half, copy it into an available software capture buffer, and publish it. The main loop processes that protected capture before releasing it. Occupied-buffer drops and rejected unsafe captures have separate counters.

Selectable rising- or falling-edge triggering selects a 401-sample snapshot. The adjustable trigger center is constrained to 64–4031 ADC counts, leaving room for hysteresis thresholds 64 counts below and above it. Auto mode uses the beginning of the capture when no qualifying edge fits the complete display window. Normal mode publishes only triggered snapshots. Single mode publishes one triggered snapshot per accepted arm request and protects it until its frame finishes. Frequency detection uses hysteresis at raw ADC counts 1984 and 2112 across the 802-sample capture. Voltage extrema, Vpp, average voltage, and total RMS voltage use the 401-sample snapshot and an assumed, uncalibrated 3.3 V reference.

The renderer draws at most one 10-pixel-wide strip per main-loop pass so acquisition can be serviced between strips. Each changed strip covers the vertical bounds of both the previous and current waveform, preserving clean erasure. The final strip includes the rightmost endpoint. Pixel transfers use a static 1,024-byte staging buffer, sending up to 512 RGB565 pixels per blocking HAL SPI call; display drawing remains sequential in the main loop. Frequency, duty-cycle, pulse-width, Vpp, average-voltage, and RMS text update between frames and only redraw when the rounded result changes. Frequency, duty cycle, and pulse widths are saved with the accepted snapshot and copied with the waveform selected for display; live ADC diagnostics may therefore differ from the held LCD readings. Single forces a measurement-label update after its frame completes, before automatically stopping.

`RequestedTimebaseUs` selects 4000 or 2000 microseconds per division through the TIME controls or debugger. Unsupported values apply the 4 ms/div fallback. The 2 ms/div view repeats samples horizontally; acquisition remains at 10 kHz. Voltage measurements still cover the full snapshot, including samples outside the zoomed view.

## Pre-trigger window and position marker

Triggered snapshots contain 100 samples before the accepted trigger, the trigger sample at snapshot index 100, and 300 samples afterward. At the nominal 10 kHz sample rate, the pre-trigger interval is 10 ms. `ADC_PRETRIGGER_SAMPLES` is fixed at 100 in `main.c`; it is not a runtime control.

The search accepts trigger indices 100–501 within each 802-sample software capture. The snapshot starts at `trigger index - 100`, giving start indices 0–401; copying 401 samples ends no later than capture index 801. Earlier detected edges are discarded and hysteresis must rearm before another edge is accepted. Auto without a qualifying trigger still copies from capture index 0. Normal and Single retain their existing triggered-publication rules.

This history comes entirely from the current DMA-half capture. Samples are not stitched across capture boundaries, and this implementation does not guarantee capture of every transient. The accepted trigger is the sample that completes the hysteresis crossing, not an interpolated crossing of the displayed trigger-center voltage.

A cyan downward arrow above the grid marks the accepted trigger's position in the displayed snapshot:

- At 4 ms/div, it sits 100 pixels from the grid's left edge, one-quarter across.
- At 2 ms/div, horizontal sample repetition places it 200 pixels from the left edge, at the center. The pre-trigger interval remains 10 ms.
- A displayed Auto/FREE frame hides the arrow. The separate left-side trigger-level arrow remains visible.
- STOP, Normal/WAIT, and armed Single waiting retain the arrow belonging to the held frame. A pending timebase request moves it only when a new frame applies that request.

`AdcAcceptedTriggerIndex` and `AdcSnapshotStartIndex` record the latest eligible edge found by processing and its calculated window start. Their difference is 100. They are live acquisition diagnostics, not a validity flag or metadata guaranteed to match the held display: they can update while stopped or while Single is idle, and retain old values when no eligible edge is found. For a consistent pair, halt execution outside the two assignments; debugger halts can disturb acquisition, so restart before evaluating uninterrupted-run error counters.

## Duty-cycle measurement

Duty cycle is calculated in the main loop from complete rising–falling–rising sequences within the protected 802-sample capture. Detection uses the same fixed ADC hysteresis thresholds as frequency measurement: 1984 for low and 2112 for high. These thresholds are independent of the adjustable waveform trigger level and edge.

For each complete period, the calculation accumulates the sample distance from rising to falling and from rising to the next rising edge. The result is `100 × total high samples / total period samples`. Partial periods at either end of the capture are excluded. The measurement covers the full capture, not just the 401-sample displayed snapshot or the zoomed portion of it.

The `DUTY` label below the time scale shows whole percentages. A capture without a complete measurable period produces `-- %`; a cleared numeric diagnostic is not a valid 0% measurement. Duty cycle is stored with the accepted waveform snapshot and copied when that snapshot is selected for display. STOP and Normal/WAIT retain the displayed reading. Single refreshes it after rendering the captured frame and before automatic STOP. Labels update between frames with the existing measurement refresh schedule and redraw only when validity or the rounded value changes.

Debugger diagnostics:

- `AdcDutyCyclePercent`: latest calculated percentage, reset to zero when no complete period is available.
- `AdcDutyCycleValid`: 1 for a valid result, otherwise 0.
- `AdcDutyCyclePeriodCount`: number of complete periods included.

At nominal 10 kHz sampling and 200 Hz PWM, each period spans 50 samples. One sample corresponds to two percentage points of duty cycle; 25% and 75% inputs were observed as 26% and 76%. Averaging complete periods does not guarantee finer resolution when sampling and PWM share a clock. There is no edge interpolation or independent timing calibration. Constant-high input, very narrow pulses, noisy signals, and duty accuracy across other frequencies have not yet been hardware-validated.

## Pulse-width measurement

Average high and low pulse widths reuse the complete-period totals from duty-cycle processing; no additional capture scan is required. High width is `total high samples / period count × microseconds per sample`. Low width uses `total period samples - total high samples` before the same division and conversion. At nominal 10 kHz, each sample interval is 100 microseconds. Detection uses the fixed frequency/duty-cycle hysteresis thresholds, independent of the selected waveform trigger.

`AdcHighPulseWidthUs`, `AdcLowPulseWidthUs`, and `AdcPulseWidthValid` expose the latest capture measurements. Without a complete period, both numeric diagnostics reset to zero and validity clears; these are not valid zero-width pulses. The calculation averages complete periods across the 802-sample capture, excluding partial periods at its boundaries.

The `HIGH` and `LOW` labels show rounded whole microseconds using `US` in the existing font. Whole-microsecond formatting does not imply one-microsecond measurement resolution. Display values must be positive and fit the five-digit fields; unavailable values show `-- US`. Widths are saved with the published snapshot and copied with the selected display waveform. STOP, Normal/WAIT, and completed Single captures therefore retain the corresponding readings while live acquisition diagnostics can change.

## Average-voltage measurement

`AdcAverageVolts` is the arithmetic mean of all 401 samples in `AdcDisplayBuffer`, converted using the assumed 3.3 V reference. A 32-bit accumulator safely holds the maximum sum of 1,642,095 ADC counts. Floating-point division preserves the fractional mean before conversion to volts.

Unlike the live duty-cycle and pulse-width diagnostics, this diagnostic updates when a new display snapshot is selected. It stays with the held waveform during STOP and Normal/WAIT. Single updates the average label before automatic Stop. The `AVG` label shows two decimal places; before a snapshot exists or if the value is outside the expected voltage range, it shows `-- V`. Constant-low input is a valid average and can display `0.00 V`.

The average includes the entire 401-sample window, including pre-trigger history and samples outside the horizontally zoomed view. It is not restricted to complete periods. A capture containing a flat section followed by PWM can therefore have a lower average than the steady-state PWM signal. Window alignment, ADC noise, and sampling resolution also affect the result. This is an estimated voltage, not a calibrated DC-accuracy specification.

## Total RMS voltage measurement

`AdcRmsVolts` measures total root-mean-square voltage, including the DC component, across all 401 samples in the selected display snapshot. The calculation is `sqrt(mean(sample squared)) × volts per ADC count`, using the assumed 3.3 V reference. It does not subtract the mean and is not an AC-only RMS measurement.

Squared samples are accumulated in a `uint64_t`: the maximum sum for 401 full-scale 12-bit samples is 6,724,379,025, which exceeds a 32-bit unsigned integer. The multiplication is explicitly widened before accumulation. The mean square is converted to floating point and evaluated with `sqrtf()`; the existing build links the math library. Processing remains in the main loop and reuses the voltage-measurement scan.

Like AVG, RMS updates when a new display snapshot is selected, so the diagnostic and LCD reading follow the held waveform during STOP and Normal/WAIT. Single refreshes the label before automatic Stop. The `RMS` label beside AVG shows two decimal places, with `-- V` before a snapshot is available or for an out-of-range value. Constant-low input remains a valid numeric measurement; small ADC noise can produce a nonzero RMS even when the rounded average is zero.

The whole snapshot contributes, including pre-trigger history and samples outside the 2 ms/div zoomed view. Flat sections in a transient capture can lower RMS relative to a steady-state pulse train. For ideal 0–3.3 V PWM, total RMS is `3.3 × sqrt(duty fraction)`: approximately 1.65, 2.33, and 2.86 V at 25%, 50%, and 75%. Actual readings depend on sampled duty, window alignment, noise, and reference accuracy. Two decimal places are a display format, not an accuracy specification. Validation does not establish calibrated true-RMS performance across arbitrary waveforms, frequencies, or crest factors.

## Information-panel layout

The header aligns the product title, trigger direction, Run/Stop indicator, and trigger-mode group along the top, leaving space beneath the title for the selection label. The capture status appears beneath the trigger mode.

The bottom panel groups measurements into four rows with shared column alignment:

| Row | Left | Center | Right |
|---|---|---|---|
| Scales | CH1 | V/DIV | MS/DIV |
| Signal | FREQ | — | DUTY |
| Pulse widths | HIGH | — | LOW |
| Voltage | VPP | AVG | RMS |

CH1 remains green. Measurement labels are white, with values and units in cyan; the larger scale readouts remain white. Frequency and Vpp now use the same compact font as the other measurements. Shared row and column constants keep initial labels, dynamic values, and clearing rectangles aligned. The waveform grid dimensions and measurement calculations are unchanged.

## Display controls

Five physical buttons control Run/Stop, Single arming/cancellation, trigger mode, timebase, vertical scale, trigger level, and trigger edge. Debugger expressions remain available for diagnostics and controlled tests.

### Physical buttons

| Button | Context | Action on one press |
|---|---|---|
| PE7 Run/Stop | Auto or Normal | Toggle display Run/Stop. |
| PE7 Run/Stop | Single idle | Arm one capture; accepted arming resumes the display. |
| PE7 Run/Stop | Single armed, captured, or rendering | Request Stop and cancel the unfinished Single operation; an active frame still finishes. |
| PE8 Mode | Any mode | Cycle AUTO → NORM → SNGL → AUTO, preserving the requested Run/Stop state. |
| PE9 SELECT | Running or stopped | Cycle TIME → VOLTS → LEVEL → EDGE → TIME. |
| PE10 Decrease (−) | Selected setting | Apply the decrease action listed below. |
| PE11 Increase (+) | Selected setting | Apply the increase action listed below. |

Selecting Single does not arm it. Press Run/Stop separately to arm. Changing modes clears any pending arm request, and leaving Single cancels an unfinished Single operation. After a Single capture automatically stops, use Mode to select Auto or Normal, then Run/Stop to resume continuous display updates.

The mode label updates between frames even while stopped; the waveform and measurement labels remain held. If both debounced press events arrive in the same main-loop pass, Mode takes priority and the Run/Stop event is consumed without action. This is a same-pass rule, not a general simultaneous-button or chord detector.

### Shared setting adjustment

The header's `SEL:` indicator identifies the setting controlled by −/+. TIME is selected at startup. Selection changes do not alter the setting values.

| Selection | Decrease (−) | Increase (+) |
|---|---|---|
| TIME | Set 2 ms/div. | Set 4 ms/div. |
| VOLTS | Set full range, approximately 0.66 V/div. | Set 1.00 V/div. |
| LEVEL | Subtract up to 128 ADC counts, stopping at 64. | Add up to 128 ADC counts, stopping at 4031. |
| EDGE | Select rising-edge triggering. | Select falling-edge triggering. |

Repeated TIME, VOLTS, or EDGE actions at the selected endpoint leave the value unchanged. LEVEL steps correspond to approximately 0.103 V with the assumed 3.3 V reference. Values written through the debugger are constrained to 64–4031 before a button step is applied; a partial final step lands exactly on the limit without wrapping. At the upper limit, the high hysteresis threshold reaches 4095, and triggering can become unstable if samples do not reliably reach full scale.

If SELECT and an adjustment event arrive in the same main-loop pass, the selection advances and the adjustment is ignored. If both adjustment events arrive in the same pass, neither is applied. These rules do not guarantee suppression of physical button combinations whose debounced events arrive in different passes.

While stopped, SELECT remains responsive and −/+ update requested settings, but the waveform, scale labels, trigger direction/voltage, and marker continue describing the held frame. Changes become visible when a new frame is displayed. In Single mode, rearm to apply pending changes to the next capture. In Normal mode, a new qualifying capture is required. The `PEND` indicator identifies requested settings that differ from those used for the held frame.

### Pending-settings indicator

`PEND` appears beside `SEL:` when any effective requested timebase, vertical scale, trigger edge, or trigger-center level differs from the corresponding setting recorded for the displayed frame. It applies to all four settings, not only the currently selected one. Changing SELECT alone does not create a pending change. Run/Stop and trigger mode are not part of this comparison.

The comparison uses the same fallback and limiting rules as acquisition and rendering: unsupported timebases use 4 ms/div, unsupported vertical scales use full range, unsupported edges use rising, and trigger centers are constrained to 64–4031 ADC counts. A raw debugger value that resolves to the displayed setting does not create a false pending indication.

- Before the first display frame, PEND remains blank because no frame settings are available for comparison.
- While stopped or waiting in Normal mode, a changed setting can remain pending while the waveform and its labels stay held.
- Restoring all effective requests to the held frame's settings clears PEND without requiring another capture.
- After a new frame applies the requests, PEND clears at the next between-frame update. Single capture refreshes the waveform and measurements before automatically stopping; the indicator then reflects that completed capture.

Display settings are recorded when a frame starts, and the indicator updates only between frames. It does not mark a partially rendered frame as complete or indicate that a trigger has been found; trigger status is shown separately.

### Input implementation

- [`Core/Src/gpio.c`](Core/Src/gpio.c): CubeMX-generated PE7–PE11 input and pull-up configuration.
- [`Core/Src/retroscope_input.c`](Core/Src/retroscope_input.c) and [`Core/Inc/retroscope_input.h`](Core/Inc/retroscope_input.h): main-loop polling through one shared debounce helper, with a separate `RetroScope_ButtonState` instance for each button.
- [`Core/Src/main.c`](Core/Src/main.c): maps press events to Run/Stop, Single, mode selection, setting selection, and bounded adjustments.

Each input accepts a transition after its sampled reading has remained unchanged for at least 30 ms. Both press and release are debounced. Only an accepted low transition generates a press event; holding a button does not repeat, and releasing does not generate an action. The first poll adopts the current state without an event, so a button held through startup must be released and pressed again to act. No button interrupt or blocking debounce delay is used. Response time also depends on main-loop polling and completion of an active frame; 30 ms is not a guaranteed end-to-end latency.

### Debugger settings

Debugger controls remain available for inspection and controlled testing alongside the physical controls.

| Setting | Supported values | Behavior |
|---|---|---|
| `RequestedRun` | `0`, nonzero | Stop or run display updates; acquisition continues. |
| `RequestedTriggerMode` | `0`, `1`, `2` | Auto, Normal, Single; unsupported values (for example `3`) use Auto. |
| `RequestedSingleArm` | Write `1` | Request a Single capture; main clears the request when handled. |
| `RequestedTimebaseUs` | `4000`, `2000` | 4 or 2 ms/div; other values use 4 ms/div. |
| `RequestedVerticalScale` | `0`, `1` | Full ADC range (about 0.66 V/div) or 1 V/div; other values use full range. |
| `RequestedTriggerEdge` | `0`, `1` | Rising or falling; other values use rising. |
| `RequestedTriggerLevel` | ADC counts; default `2048` | Acquisition constrains the effective center to 64–4031 without rewriting the request; LEVEL button actions normalize and update the request. |

The header shows the effective trigger direction and estimated center voltage. A cyan arrow outside the grid marks that center using the current vertical scale. The actual detection thresholds are offset from the center by the hysteresis amount.

The mode label shows `AUTO`, `NORM`, or `SNGL`. `TRIG` means a qualifying edge was found for the displayed snapshot; `FREE` means Auto used the fallback window. `WAIT` indicates that Normal or armed Single is waiting for a qualifying capture while the previous waveform remains visible. Green `RUN` and red `STOP` describe display updates, not whether the ADC/DMA is running. These indicators do not establish calibration or signal quality. Frequency detection keeps its independent, fixed thresholds when the waveform trigger level changes.

### Run/Stop and Normal mode

Setting `RequestedRun = 0` lets an active frame finish and holds the display. Acquisition and processing continue. Setting it back to `1` resumes display updates. In Normal mode, no new snapshot is published without a qualifying trigger, so the previous waveform and its selected measurements remain available while `WAIT` is shown.

A final triggered capture can contain pulses followed by a flat tail when PWM is disabled partway through acquisition. Because processing continues during Stop, that capture may remain pending and appear on resume. A stationary pulse-and-tail trace under `NORM / WAIT` is consistent with holding this final capture; it is not evidence of Auto fallback. Its frequency describes detected edges in the saved 802-sample capture, not the present constant-low input.

### Single capture

1. Select `SNGL` with Mode, or set `RequestedTriggerMode = 2`.
2. Press Run/Stop while Single is idle, or write `RequestedSingleArm = 1`. At a frame boundary, an accepted request skips older pending display snapshots, arms Single, and sets `RequestedRun = 1`.
3. With no qualifying trigger, the previous waveform remains visible under `SNGL / WAIT`.
4. One qualifying capture is published and protected from subsequent Single captures. Its frame is drawn and its measurement labels are refreshed, then `RequestedRun` becomes `0` and the header shows `STOP`.
5. Press Run/Stop again, or write `RequestedSingleArm = 1`, to rearm. Setting Run alone does not arm Single.

The internal sequence is IDLE → ARMED → CAPTURED → RENDERING → IDLE. An arm request is accepted only if Single is idle when the request is handled. Requests are handled between frames; a write during rendering may remain pending until that frame finishes. Rapid or repeated arm writes have not yet been validated on hardware.

Setting `RequestedRun = 0` or leaving Single mode cancels an unfinished Single operation. Pending undisplayed snapshots are skipped; an already active frame still finishes. After automatic Stop, selecting another mode does not itself resume the display: set `RequestedRun = 1` as needed.

## Open and build

Choose a separate CubeIDE workspace, such as `/Users/pedrol.valle-cruz/STM32CubeIDE/workspace_2.1.0`; do not select the project folder as the workspace. Import this directory into STM32CubeIDE as an existing project, leaving “Copy projects into workspace” unchecked. Keep the project name `RetroScope`. The Debug launch uses the project-relative executable `Debug/RetroScope.elf`.

The project has been re-imported into the existing CubeIDE workspace after relocation. If importing into another workspace, select this directory rather than the old `fundamentals/hal/RetroScope` path. Build the Debug configuration before launching. CubeIDE regenerates its build files using the new project location.

## Validation and limits

Hardware checks before relocation confirmed 100 Hz and 200 Hz measurements, constant-low invalid frequency, live PWM-to-constant-to-PWM label recovery, estimated voltage conversion, hysteresis operation with the clean test signal, and 4/2/4 ms/div switching and invalid-setting fallback. Incremental rendering eliminated the previously observed capture drops during uninterrupted 200 Hz tests. A deliberate debugger pause exercised capture rejection and recovery.

The earlier 20-pixel-strip renderer measured approximately 117 ms for the 200 Hz test waveform. Narrower strips and larger SPI transfer batches reduced the observed 4 ms/div frame time to approximately 53 ms; the measurement conditions and limits are recorded below. This is not a calibrated instrument: sampling and the test PWM share a clock source, full-scale ADC readings may be saturated, and absolute accuracy and operating limits are not characterized. The board input has no oscilloscope-grade protection or attenuation; the current setup is for controlled board-level experiments.

### Hardware checks after relocation

The following checks passed with the on-board PWM test connection and clean IDE builds:

- Full-range / 1 V/div switching and unsupported vertical-scale fallback.
- Rising / falling / rising trigger selection, plus unsupported edge value `2` falling back to rising.
- Adjustable trigger centers 1024, 2048, and 3072; labels 0.83, 1.65, and 2.48 V.
- Boundary requests 0 and 4095; effective labels 0.05 and 3.25 V. At the upper limit the waveform drifted; reliable endpoint triggering is not claimed.
- Marker movement, clean erasure, and alignment under both vertical scales.
- With trigger center 2048, live TIM3 CCR1 switching 2500 → 0 → 2500 produced square wave → low line → square wave, frequency 200 Hz → unavailable → 200 Hz, and status TRIG → FREE → TRIG.
- Zero unsafe-capture and occupied-buffer drop counts during uninterrupted normal runs.

### Run/Stop and trigger-mode checks (2026-11-22 checkpoint)

Hardware testing confirmed the following behaviors:

| Check | Observed result |
|---|---|
| Run/Stop with PWM changed while stopped | Display and labels held; resuming updated them; RUN/STOP text switched cleanly. |
| Normal, PWM 2500 → 0 → 2500 in TIM3 CCR1 | TRIG → WAIT → TRIG; held waveform and measurements recovered when PWM returned. |
| Normal with Stop and resume after PWM removal | Final pulse-and-flat-tail capture remained stationary under WAIT; restoring PWM resumed full square-wave updates. |
| Single with PWM present | One capture and its measurements displayed, then automatic STOP. |
| Single armed with CCR1 = 0 | WAIT persisted; restoring CCR1 = 2500 produced a capture and automatic STOP. |
| Cancel armed Single with Run = 0 | Display stayed stopped after PWM returned; explicit rearm captured successfully. |
| Leave Single while waiting | Auto resumed fallback display without an unintended automatic stop. |
| Unsupported mode value 3 | AUTO/TRIG → AUTO/FREE → AUTO/TRIG as PWM was removed and restored. |

Builds completed cleanly, and capture-drop/unsafe-capture counts remained zero during the uninterrupted test runs. Validation consists of manual hardware checks; an exhaustive automated state-transition test suite has not been implemented.

### Physical-button checks (2026-11-22 checkpoint)

The following hardware checks passed after clean builds:

| Check | Observed result |
|---|---|
| PE7 and PE8 raw input readings | Released → pressed → released gave 1 → 0 → 1 independently. |
| Run/Stop presses and two-second hold | One action per press; no repeated toggle while held and no action on release. |
| Run/Stop in Single | Arm, cancel a wait, rearm, capture, and automatic Stop behaved as intended. |
| Mode while stopped | NORM → SNGL → AUTO labels changed while STOP and the frozen waveform were preserved. |
| Mode held for two seconds | One mode change; no repeat while held or on release. |
| Physical Single selection | Selecting SNGL did not automatically capture and stop; Run/Stop armed each capture. |
| Mode change while Single waited with PWM low | Returned to AUTO/FREE and continued RUN; restoring PWM returned AUTO/TRIG. |
| Each button held through reset, tested separately | No startup action or release action; the next press performed its normal action. |

Capture-drop and unsafe-capture counts remained zero during uninterrupted Run/Stop testing. Same-pass button-event priority, rapid button chords, minimum press duration, and cancellation at every possible point during rendering have not been separately characterized.

### Shared-control checks (2026-11-23–24 checkpoint)

Hardware testing confirmed the following after clean builds:

| Check | Observed result |
|---|---|
| PE9, PE10, and PE11 raw inputs | Each changed 1 → 0 → 1 independently; existing Run/Stop and Mode controls continued working. |
| Shared debounce refactor | Run/Stop, Mode, hold behavior, independent-button operation, and Single capture retained their previous behavior. |
| SELECT | TIME → VOLTS → LEVEL → EDGE → TIME; one advance per held press; selection remained responsive while stopped with no leftover characters. |
| TIME −/+ | 2/4 ms/div views and labels matched; repeated endpoint presses did not wrap; requests made during Stop applied on resume. |
| VOLTS −/+ | Full-range/1 V/div views, scale labels, and marker positions updated together; stopped views remained held until resume. |
| LEVEL steps and hold | 2048 → 2176 → 2304 and return; one step per press; labels and marker followed the effective level. |
| LEVEL bounds | A decrease from 100 reached 64; an increase from 4000 reached 4031; repeated outward presses stayed at the limits. At 3.25 V the waveform drifted, consistent with the previously observed endpoint limitation. |
| EDGE −/+ | Rising/falling alignment and labels matched; repeated presses preserved the chosen edge; pending changes applied on resume. |
| Single with pending trigger adjustments | Held waveform and labels remained unchanged while stopped; rearming applied the requested falling edge or increased level to the next completed capture. |

The requested Auto-mode adjustment checks confirmed approximately 200 Hz, unchanged input amplitude, and zero capture-drop/unsafe-capture counts during uninterrupted runs. Full-range restoration and trigger-center restoration were included in the tests. Startup-held checks for the original PE7/PE8 buttons are documented above; equivalent startup tests for PE9–PE11 and same-pass adjustment-event conflicts have not been separately validated on hardware.

### Pending-settings checks (2026-11-27 checkpoint)

Hardware testing confirmed the following after a clean build:

| Check | Observed result |
|---|---|
| Auto, initial displayed frame | PEND remained blank when effective requests matched the displayed settings. |
| Stopped TIME adjustment | Requesting 2 ms/div while holding a 4 ms/div frame showed PEND without changing the held scale label. |
| Undo while stopped | Returning the request to 4 ms/div cleared PEND without resuming. |
| Apply on resume | Resuming with a 2 ms/div request updated the waveform and scale label, then cleared PEND. |
| Selection-only change | Changing SELECT while stopped did not show PEND. |
| Normal waiting | A LEVEL increase showed PEND while the old voltage label and marker stayed held; restoring PWM allowed a triggered frame to apply the change and clear PEND. |
| Single capture | An opposite-edge request showed PEND on the stopped capture; rearming applied the new edge and cleared PEND after the capture completed. |
| Equivalent fallback requests | With a held 4 ms/div rising-edge frame, raw requests of 3000 us and edge value 2 left PEND blank because their effective values matched the frame. |

Indicator placement and clean erasure were checked on the display. Vertical-scale fallback equivalence, trigger-limit equivalence, and multiple simultaneous pending settings are supported by the comparison logic but have not been separately hardware-validated for PEND.

### Rendering performance checks (2026-11-27 checkpoint)

Hardware measurements used the on-board nominal 200 Hz PWM signal at 50% duty cycle (`TIM3 CCR1 = 2500`), a trigger center of 2048, rising-edge Auto triggering, and full-range vertical scaling. Each configuration ran for approximately 30 seconds before the physical Run/Stop button held the display. The debugger remained running, allowing the active frame to finish before its counters were recorded.

| Strip width | SPI staging buffer | Timebase | Pixels sent | Strips drawn | Frame time | Timed SPI transfers | Reported FPS |
|---|---|---|---:|---:|---:|---:|---:|
| 20 pixels | 128 bytes | 4 ms/div | 64,620 | 20 | 116.74 ms | 87.11 ms | 8.55 |
| 20 pixels | 512 bytes | 4 ms/div | 64,600 | 20 | 99.80 ms | 71.68 ms | 10.10 |
| 20 pixels | 1,024 bytes | 4 ms/div | 64,539 | 20 | 96.88 ms | 68.77 ms | 10.10 |
| 10 pixels | 1,024 bytes | 4 ms/div | 33,120 | 37 | 53.46 ms | 36.41 ms | 12.50 |
| 10 pixels | 1,024 bytes | 2 ms/div | 15,150 | 32 | 25.66 ms | 16.71 ms | 12.50 |

The retained configuration uses 10-pixel strips and the 1,024-byte buffer. Compared with the initial 4 ms/div observation, frame time decreased by approximately 54%. Narrower strips reduced the area sent around square-wave transitions without suppressing sample changes. Larger transfer batches reduced HAL call overhead, with a smaller additional benefit from 512 to 1,024 bytes.

Builds completed without warnings or errors. Hardware testing confirmed unchanged waveforms after the buffer changes and clean rendering at both timebases after narrowing the strips, with no missing segments or leftover pixels. Occupied-buffer drop and unsafe-capture counts remained zero in the recorded runs. These are individual completed-frame observations, not statistical averages or worst-case bounds; redraw work varies with the signal and noise. The broader trigger-mode and vertical-scale tests above predate this renderer optimization and were not repeated as part of this checkpoint.

Measurement interpretation:

- `PixelsDrawn` resets at frame start and accumulates waveform-strip pixel areas sent during that frame. Each RGB565 pixel uses two bytes; this counter excludes text updates and display commands.
- `StripsDrawn` counts changed strips actually drawn, with up to 40 strips in the current 400-pixel grid. More strips can still mean fewer pixels sent.
- `FrameTimeMs` covers the timed frame interval, including main-loop work between rendering steps. `SpiTransferMs` accumulates time inside the pixel-buffer `HAL_SPI_Transmit` calls, including polling overhead and interrupt time; it is not a pure wire-time measurement and excludes buffer preparation and address commands.
- `ActualFPS` uses frame-start intervals, so it need not equal the reciprocal of the last recorded frame duration. At 10 kHz, an 802-sample capture arrives every 80.2 ms, giving approximately 12.47 fresh captures per second. The observed 12.5 FPS is consistent with that cadence and tick resolution; shorter rendering alone does not increase the acquisition rate.
- While running, strip and pixel counters change during a frame. For a completed-frame comparison, use physical Stop, wait for rendering to finish, and leave the debugger running. A debugger halt can disturb acquisition timing.

### Pre-trigger and position-marker checks (2026-11-28 checkpoint)

Before the pre-trigger change, regression testing confirmed Normal hold/recovery, Single wait/capture/automatic Stop, and full-range/1 V/div transitions with clean rendering and zero capture-drop/unsafe-capture counts.

The following checks passed after adding the fixed pre-trigger window and marker, with the nominal 200 Hz, 50% PWM test signal, trigger center 2048, and clean builds:

| Check | Observed result |
|---|---|
| Rising-edge indices, debugger halted | Trigger index 145 and window start 45; offset 100 samples, window 45–445. |
| Falling-edge indices, debugger halted | Trigger index 126 and window start 26; offset 100 samples, window 26–426. |
| Both timebases | Stationary, clean waveform at 4 and 2 ms/div. |
| Auto, PWM removed and restored | FREE and low line with unavailable frequency, followed by TRIG and square-wave recovery. |
| Normal, PWM removed and restored | WAIT held the last capture; restoring PWM resumed triggered updates. |
| Single armed with PWM low | WAIT held the prior capture; PWM restoration produced one frame, refreshed measurements, and automatic STOP. |
| Marker timebase changes | Arrow moved quarter-width → center → quarter-width during 4/2/4 ms/div changes without leftover pixels. |
| Auto marker visibility | Arrow disappeared cleanly with FREE and returned with TRIG; the trigger-level arrow remained. |
| Normal marker hold | Arrow stayed with the held trace under WAIT; triggered rendering recovered cleanly. |
| Stopped timebase request | A 2 ms/div request showed PEND while the held 4 ms/div label and quarter-width arrow remained; resume applied 2 ms/div, moved the arrow to center, and cleared PEND. |
| Single marker hold | The new waveform captured and froze with its centered arrow at 2 ms/div; automatic STOP and held display were confirmed. |

Builds completed without warnings or errors, and capture-drop/unsafe-capture counts remained zero during the uninterrupted checks. Diagnostic index observations used deliberate debugger halts, followed by restarts before subsequent uninterrupted testing. The repeated 200 Hz waveform can look unchanged after adding 10 ms of history because that interval spans two complete periods; index observations verified the selected offset directly.

Exact boundary indices 100 and 501, isolated transients near DMA-half boundaries, and arbitrary pre-trigger offsets have not been separately hardware-validated. The earlier rendering timing table predates this feature; no new timing benchmark is claimed here.

### Duty-cycle checks (2026-11-29 checkpoint)

Hardware testing used the on-board PWM connection with `TIM3 ARR = 4999`. Builds completed without warnings or errors.

| Check | Observed result |
|---|---|
| CCR1 = 2500, nominal 50% | Diagnostic 50%, valid 1, 15 complete periods. |
| CCR1 = 1250, nominal 25% | Diagnostic 26%, valid 1, 15 complete periods. |
| CCR1 = 3750, nominal 75% | Diagnostic 76%, valid 1, 15 complete periods. |
| CCR1 = 0, constant low | Percentage, validity, and period count all cleared to zero. |
| Restore CCR1 = 2500 | Valid measurement recovered to approximately 50%. |
| LCD live changes in Auto | Duty label followed nominal 25% → 75% → unavailable → 50%, with clean erasure and no leftover pixels. |
| STOP, then change 50% to nominal 25% | Waveform and LCD reading stayed held while live diagnostics updated; resume applied the new waveform and reading. |
| Normal, remove and restore PWM | WAIT held the last triggered trace and duty reading; restoring 50% PWM resumed TRIG with approximately 50%. |
| Single armed with PWM low | WAIT retained the previous frame and reading; restoring nominal 75% PWM captured once, updated duty, and automatically stopped. |
| Input changed after Single stopped | Returning PWM to 50% updated live diagnostics while the LCD retained the captured approximately 75% reading and waveform. |

Capture-drop and unsafe-capture counters remained zero during the uninterrupted checks. Label placement and transitions were visually confirmed. Validation is limited to these manual tests; no new rendering benchmark, exhaustive boundary test suite, or absolute duty-cycle accuracy claim is implied.

### Pulse-width checks (2026-11-30 checkpoint)

Hardware testing used nominal 200 Hz PWM with `TIM3 ARR = 4999`. Builds completed without warnings or errors.

| Check | Observed result |
|---|---|
| CCR1 = 2500, nominal 50% | High/low diagnostics 2500/2500 microseconds; validity 1. |
| CCR1 = 1250, nominal 25% | High/low diagnostics 1300/3700 microseconds, consistent with 26% sampled duty. |
| CCR1 = 3750, nominal 75% | High/low diagnostics 3800/1200 microseconds, consistent with 76% sampled duty. |
| Constant low, then restore 50% | Both widths and validity cleared; valid 2500/2500 readings recovered. |
| LCD live changes | HIGH/LOW followed nominal 25%, 75%, unavailable, and 50% states without leftover digits. |
| STOP with changed PWM | LCD held 2500/2500 while live diagnostics changed; resume updated waveform and widths together. |
| Normal waiting and recovery | WAIT held the last capture's widths; restoring 50% PWM resumed triggered display with 2500/2500. |
| Single capture and subsequent input change | One nominal 75% capture updated widths before automatic STOP; changing input to 50% afterward left the LCD capture and widths held. |

The measured high/low sums were 5000 microseconds in the steady-state diagnostic checks. Capture-drop and unsafe-capture counts remained zero during uninterrupted testing. These tests do not establish independent timing accuracy, performance at other frequencies, or detection of very narrow pulses. Constant-high input has not been separately validated.

### Average-voltage checks (2026-12-01 checkpoint)

Hardware testing used the same nominal 200 Hz PWM setup. Builds completed without warnings or errors.

| Check | Observed result |
|---|---|
| CCR1 = 2500, nominal 50% | Average approximately 1.65 V. |
| CCR1 = 1250, nominal 25% | Average approximately 0.86 V. |
| CCR1 = 3750, nominal 75% | Diagnostic approximately 2.49 V, briefly 2.50 V; LCD reading 2.50 V during the display check. |
| CCR1 = 0 | Diagnostic approximately 0.004–0.005 V; LCD displayed valid 0.00 V. |
| Restore CCR1 = 2500 | Average recovered to approximately 1.65 V. |
| STOP with input changed to nominal 25% | LCD held 1.65 V during STOP and changed to 0.86 V on resume. |
| Normal waiting and recovery | Last triggered waveform and average remained held under WAIT; restoring PWM recovered the triggered reading. |
| Single with PWM restored while armed | Capture included a flat section before the pulse train; AVG was 1.88 V, reflecting the full saved window. |
| Rearm Single with steady nominal 75% PWM | Full pulse train and average near 2.50 V captured, then automatic STOP; subsequent 50% input did not change the held waveform or average. |

Capture-drop and unsafe-capture counts remained zero during the uninterrupted checks. The AVG label operated correctly, but the information panel was visually crowded at this checkpoint; the subsequent panel cleanup is recorded below. Absolute voltage accuracy, other signal shapes, and exhaustive snapshot-boundary conditions have not been characterized. No new rendering benchmark is claimed for these measurement additions.

### Total RMS checks (2026-12-02 checkpoint)

Hardware testing used nominal 200 Hz PWM with `TIM3 ARR = 4999` and the existing on-board test connection. Builds completed without warnings or errors.

| Check | Observed result |
|---|---|
| CCR1 = 2500, nominal 50% | RMS approximately 2.33 V alongside average approximately 1.65 V. |
| CCR1 = 1250, nominal 25% | RMS 1.68 V, consistent with the previously observed sampled duty near 26%. |
| CCR1 = 3750, nominal 75% | RMS 2.86 V. |
| CCR1 = 0, constant low | Diagnostic RMS approximately 0.006 V; LCD retained a near-zero numeric reading rather than unavailable status. |
| Restore CCR1 = 2500 | RMS recovered to approximately 2.33 V. |
| LCD live changes | Values followed nominal 25%, 75%, constant low, and 50% without leftover characters or overlap. |
| STOP with input changed to nominal 25% | Waveform and RMS stayed held near 2.33 V; resume updated the reading to approximately 1.68 V. |
| Normal waiting and recovery | WAIT held the final triggered trace and its RMS; restoring 50% PWM resumed TRIG with RMS near 2.33 V. |
| Single armed with PWM low | WAIT held the prior frame; restoring nominal 75% PWM produced one capture and updated RMS before automatic STOP. Changing PWM afterward left the capture and reading held. |
| Single rearmed with steady nominal 75% PWM | Full pulse train and RMS near 2.86 V captured, followed by automatic STOP; restoring 50% input did not change the held reading. |

Capture-drop and unsafe-capture counters remained zero during the uninterrupted checks. The PWM-start Single test allowed a flat pre-trigger section, so no fixed steady-state RMS value was required for that transient capture. Constant-high input, independent reference measurements, other waveform types, and exhaustive numeric boundary tests have not been separately validated. No updated rendering timing benchmark is claimed for the RMS addition.

These checks preserve normal operation; they do not characterize noise rejection, absolute accuracy, all signal shapes, or all sampling conditions.

### Panel-layout checks (2026-12-03 checkpoint)

Hardware testing confirmed the revised panel layout and raised header labels. The firmware build completed without warnings or errors.

| Check | Observed result |
|---|---|
| Bottom-panel layout | VPP, AVG, and RMS formed one bottom row, aligned beneath CH1 and the two scale columns; the displayed measurements were legible and separated. |
| Header alignment | Trigger direction, RUN, and the mode/status group aligned with the raised product title, retaining space for the selection label. |
| RUN/STOP, trigger-mode, and RISE/FALL transitions | Labels changed cleanly without leftover pixels. |
| Acquisition diagnostics | Capture-drop and unsafe-capture counters remained zero during the checks. |

This checkpoint validates the observed layout and label transitions. Earlier measurement and held-frame tests remain documented in their respective checkpoints; no new rendering timing benchmark or exhaustive text-boundary test is claimed for this layout change.

### Display regression and timing observations (2026-12-04 checkpoint)

Hardware testing exercised the revised panel with the existing nominal 200 Hz PWM test signal (`TIM3 ARR = 4999`). Tests began with `CCR1 = 2500`, Auto/Run, and the normal display scales. Debugger execution continued during register changes and counter checks.

| Check | Observed result |
|---|---|
| Timebase: 4 → 2 → 4 ms/div | Pulses widened at 2 ms/div and returned to their original width at 4 ms/div. Frequency remained near 200 Hz; redraws were clean. |
| Voltage scale: 0.66 → 1.00 → 0.66 V/div | Waveform height decreased at 1 V/div and recovered at 0.66 V/div. Vpp, AVG, and RMS remained approximately 3.30, 1.65, and 2.33 V. |
| Auto with CCR1 = 0, then 2500 | Constant-low input produced a near-zero trace and AUTO/FREE. Frequency, duty, and pulse-width fields became unavailable; voltage fields remained near-zero numeric readings. Restoring PWM recovered AUTO/TRIG and the normal readings cleanly. |
| STOP, change CCR1 from 2500 to 1250, then resume | Waveform and measurements remained held during STOP. Resume displayed narrower pulses, approximately 26% sampled duty, and updated voltage readings. |
| Normal with CCR1 = 0, then 2500 | NORM/WAIT held the final triggered capture and its readings; restoring PWM resumed NORM/TRIG and the regular waveform. |
| Single armed with CCR1 = 0, then 2500 | The display waited with the previous trace, captured once when PWM returned, updated the measurements, and automatically stopped. A subsequent change to CCR1 = 1250 left the capture and readings frozen. |

Capture-drop and unsafe-capture counters remained zero throughout the uninterrupted checks. A final triggered capture or PWM-start Single capture can contain pulses and a flat section; a complete steady-state pulse train is not required for those transient tests.

After restoring nominal 50% PWM, live timing samples were collected in Auto/Run at 0.66 V/div, allowing approximately 10 seconds of uninterrupted operation at each timebase:

| Diagnostic | 4 ms/div | 2 ms/div |
|---|---:|---:|
| FrameTimeMs | 45.12 ms | 23.90 ms |
| SpiTransferMs | 29.96 ms | 15.39 ms |
| ActualFPS | 12.50 | 12.35 |
| PixelsDrawn | 29,060 | 14,820 |
| StripsDrawn | 35 | 27 |
| AdcDroppedCaptureCount | 0 | 0 |
| AdcUnsafeCaptureCount | 0 | 0 |

Both samples showed 50% duty, high/low widths of 2500 microseconds, AVG near 1.65 V, and RMS near 2.33 V. The 2 ms/div observation involved less pixel-transfer work and a shorter frame time. The observed display rate remained near the nominal capture cadence: 802 samples at 10 kHz provide a fresh capture every 80.2 ms, or approximately 12.47 captures per second.

Live Expressions can refresh at different moments, so each column is an observed collection of values, not a synchronized frame record, average, or worst-case benchmark. SPI timing retains the instrumentation scope described in the earlier rendering checks. These observations do not establish a performance improvement caused by the panel cleanup, exhaustive text-boundary coverage, or completion of all firmware and hardware validation.

## Roadmap

Completed first-version milestones: display Run/Stop, Normal triggering, explicitly armed Single capture, and five physical buttons covering Run/Stop/Single control, mode selection, timebase, vertical scale, trigger level, and trigger edge.

Completed display feedback: a pending-settings indicator with validation across Stop, Normal waiting, Single capture, and equivalent timebase/edge fallback requests.

Completed rendering checkpoint: per-frame pixel instrumentation, larger SPI transfer batches, and narrower dirty strips, with clean hardware results at 4 and 2 ms/div. Further performance work requires separate measurements for other workloads.

Completed pre-trigger checkpoint: fixed 100-sample history and a trigger-position marker validated across both timebases, Auto fallback, held frames, pending settings, and Single capture.

Completed duty-cycle checkpoint: complete-period measurement, snapshot-associated display values, and validation of live updates, invalid-input recovery, STOP, Normal/WAIT, and Single capture.

Completed measurement checkpoints: average high/low pulse widths and snapshot average voltage, with live updates, constant-low recovery, STOP, Normal/WAIT, and Single capture validated.

Completed total RMS checkpoint: safe squared-sample accumulation, snapshot-associated diagnostic and label, and validation of live changes, constant-low recovery, STOP, Normal/WAIT, and Single capture.

Completed panel-layout checkpoint: grouped voltage measurements, aligned scale columns, compact measurement text, and raised header labels with clean transitions and zero capture-error counters.

Completed post-layout validation checkpoint: both display scales, unavailable-reading recovery, STOP, Normal/WAIT, and Single hold behavior passed; live rendering observations at both timebases retained zero capture-error counters.

Next: plan input protection and voltage-calibration requirements, retaining the existing controlled test setup until the input hardware is designed and validated.

Later milestones: further rendering performance characterization, calibration and input hardware, power-system evaluation, PCB design, enclosure integration, and integrated validation. USB/battery operation and physical power control remain proposed requirements pending feasibility and power measurements.

The measurement-panel spacing, alignment, font sizes, and grouping have been refined; any further visual polish remains optional before V1.0. The approved RetroWorks boot splash remains deferred until core functionality is complete, tested, and validated.

Project documentation will include focused architecture, sequence, and state diagrams as useful. These are planned; they are not implemented features.

[Back to projects](../README.md)
