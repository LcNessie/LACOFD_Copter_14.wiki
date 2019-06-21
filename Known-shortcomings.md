# Known shortcomings

### Millisecond clock rollover
   Every 50-ish days, the millisecond clock will roll over.
   To prevent a program malfunction, all clocks are reset to 0 when this is detected.
   This will probably cause a visible glitch in the operation of the lights.
   50 days of continuous use is very unlikely for the intended purpose of this program,
   that's why a smooth rollover routine has not (yet) been implemented.

### Microseccond clock rollover
   Every 70-ish minutes, the microseccond clock will roll over.
   This will probably result in an unrealistic reading for the RC inputs.
   The control routine is designed to ignore unrealistic values, and do nothing.
   When the next pulse is read, the control routine should pick up where it has left.
   This could take about 20 milliseconds. No visible glitch should be observed.