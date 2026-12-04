# Movement Plan — Four-Plant Indoor Demonstration

## Fixed demonstration geometry

- Four plant positions in a straight row.
- Distance between adjacent positions: 20 cm.
- Floor: indoor and flat.
- Start at Plant 1.
- Three forward transitions are required: P1 to P2, P2 to P3, and P3 to P4.
- Total travel from P1 to P4: 60 cm.

## State sequence

```text
START
  |
  v
STOP AT P1 -> capture image -> record result
  |
  v
MOVE FORWARD 20 cm -> STOP
  |
  v
STOP AT P2 -> capture image -> record result
  |
  v
MOVE FORWARD 20 cm -> STOP
  |
  v
STOP AT P3 -> capture image -> record result
  |
  v
MOVE FORWARD 20 cm -> STOP
  |
  v
STOP AT P4 -> capture image -> record result
  |
  v
FINISH: movement disabled, pump OFF
```

## Calibration approach

### Stage A — manual baseline

1. Mark a straight 60 cm test lane on the floor.
2. Measure the rover's starting reference point.
3. Test the car at a low, repeatable speed.
4. Record the time required to travel 20 cm.
5. Repeat at least five times and record each measured distance and time.
6. Calculate a starting movement duration from the measured trials.
7. Verify three consecutive 20 cm moves, measuring the rover position after every stop.

Timed movement is only a first prototype method. Battery level, floor friction, wheel slip, and load can change the distance.

### Stage B — improve repeatability

If timed movement is not sufficiently repeatable, consider:
- wheel encoders and distance estimation;
- a physical marker at each plant position;
- a line/reflectance sensor with a defined track;
- another suitable local position reference.

An ultrasonic sensor alone does not guarantee accurate plant-to-plant positioning unless the target geometry is controlled.

## Control requirements

- Only one direction command may be active at a time.
- Direction relay activation must be a short, verified button-press pulse followed by release.
- Add a stop interval between direction changes.
- Stop after every 20 cm segment before capturing an image.
- Do not move while the pump is enabled.
- On communication loss, unexpected movement, or emergency stop, disable motion and pump.

## Test log template

| Trial | Battery condition | Command duration | Measured distance | Error from 20 cm | Notes |
|---|---|---:|---:|---:|---|
| 1 | To record | To record | To record | To calculate | |
| 2 | To record | To record | To record | To calculate | |
| 3 | To record | To record | To record | To calculate | |
| 4 | To record | To record | To record | To calculate | |
| 5 | To record | To record | To record | To calculate | |

Do not fill in calibration values until they have been measured on the actual rover.
