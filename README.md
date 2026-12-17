# Automated Writing Machine

Two-axis pen plotter coordinating stepper motion with a servo pen lift.

**Technical study** · Arduino, steppers, servo

## Scope and contribution

Early mechatronics project for physically plotting pen strokes on paper.

## System architecture

```text
Writing instructions → synchronized X/Y step pulses → planar carriage motion
Stroke state → servo arm → pen up / down
```

## How it was built and checked

1. Synchronize stepper axes during strokes and raise the pen before travel moves.
2. Set pen pressure and mechanical alignment before checking sample output.
3. Check repeatability after direction changes to expose backlash or friction.

## Results and limitations

Demonstrated an open-loop writing mechanism; no documented encoder control, homing routine, or positioning tolerance.

## Contents

| Path | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Engineering details and validation boundary |
| [`media/README.md`](media/README.md) | Project-specific evidence index |

**Source status:** This is a project write-up. The original implementation has not been verified for public release, so this repository does not provide flashable firmware or runnable source.
