# Verification & Test Plan

Tests are run in order; a test is only started once all previous ones have passed.
**Propellers stay off for every bench test.**

| ID | Test | Procedure | Pass criterion | Result | Date |
|---|---|---|---|---|---|
| T1 | Visual inspection | Check solder joints, wire routing, screws, stack orientation | No cold joints, no exposed conductors, no loose parts | | |
| T2 | Short circuit | Multimeter continuity between battery + and − at XT60 | No continuity (open circuit) | | |
| T3 | First power-up | Power through a smoke stopper / current-limited supply | No smoke, no excessive current, FC boots | | |
| T4 | Rail voltages | Measure 5 V and VTX supply rails | Within component specs | | |
| T5 | Receiver | Bind ELRS; check channel movement in Receiver tab | All sticks/switches map correctly, centre = 1500 µs | | |
| T6 | Motor order & direction | Motors tab, spin each motor individually | Order and direction match the Betaflight diagram | | |
| T7 | Modes | Arm, Angle/Acro, Beeper switches | Each switch activates the intended mode | | |
| T8 | Failsafe | Arm (props off), switch off transmitter | Motors stop within the configured delay | | |
| T9 | Video & OSD | Power on, view in goggles | Clear image, OSD values correct, VTX channel/power set | | |
| T10 | Hover test (4S) | Open field, Angle mode, 30–60 s hover | Stable hover, no oscillation; motors only warm after landing | | |
| T11 | Acro flight | Progressive manoeuvres, Blackbox enabled | Controlled flight, no desyncs | | |
| T12 | Tuning | Analyse Blackbox logs, adjust PID / filters | Reduced noise and overshoot vs. baseline log | | |
