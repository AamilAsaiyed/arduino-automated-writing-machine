# Architecture and validation

## Signal flow

```text
Writing instructions → synchronized X/Y step pulses → planar carriage motion
Stroke state → servo arm → pen up / down
```

## Implementation notes

- Synchronize stepper axes during strokes and raise the pen before travel moves.
- Set pen pressure and mechanical alignment before checking sample output.
- Check repeatability after direction changes to expose backlash or friction.

## Evidence and constraints

Demonstrated an open-loop writing mechanism; no documented encoder control, homing routine, or positioning tolerance.

Exact wiring, firmware revisions and run commands should be documented against the original implementation before labeling the project reproducible. Do not assume values from similar builds.