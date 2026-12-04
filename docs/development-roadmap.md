# Development Roadmap

The project is developed in gated phases. Do not begin the next integration phase until the current phase passes its tests.

## Phase 1 — inspect and document the RC/relay hardware
- Photograph relay board, remote PCB, and car electronics.
- Identify relay model, input logic, contact terminals, and remote button circuit.
- Map the four channels to the four remote actions.
- Produce a verified wiring diagram.

**Exit test:** each relay safely simulates only its intended remote button press.

## Phase 2 — ESP32 relay control
- Confirm exact ESP32 board and GPIO availability.
- Connect through a verified compatible interface.
- Implement short press/release pulses.
- Add mutually exclusive direction control and a stop state.

**Exit test:** each direction can be commanded individually, with no simultaneous opposing commands.

## Phase 3 — 20 cm movement calibration
- Mark a 60 cm straight test lane.
- Measure repeated 20 cm movement trials.
- Determine repeatability and error.
- Add encoder/marker feedback if time-based control is inadequate.

**Exit test:** rover completes three consecutive 20 cm segments and stops at each inspection point within a documented tolerance.

## Phase 4 — inspection sequence and camera
- Define Plant 1–4 state machine.
- Stop at each position.
- Capture and label one image per plant.
- Store capture status and timestamps.

**Exit test:** four images are captured at the four stationary inspection positions.

## Phase 5 — AI pest detection service
- Prepare and document an appropriate dataset.
- Select and train/validate a compact detector.
- Expose inference through a Python API.
- Return class, confidence, bounding box, and error status.

**Exit test:** test images receive valid, logged inference responses. Report measured metrics only after evaluation.

## Phase 6 — MQTT and dashboard
- Define topic and payload schemas.
- Publish rover state and detections.
- Add dashboard status, inspection history, and alerts.
- Keep secrets out of the repository.

**Exit test:** dashboard displays a complete four-plant inspection run.

## Phase 7 — controlled intervention
- Add pump driver and servo/nozzle after motion is stable.
- Use water or harmless test liquid.
- Add stationary-only interlock, explicit authorization, timeout, and emergency stop.

**Exit test:** pump remains OFF during movement and on communication/system failure.

## Phase 8 — end-to-end demonstration
- Run the complete four-plant sequence.
- Record videos, logs, calibration results, detection outcomes, and failures.
- Document limitations and future improvements.

**Exit test:** reproducible demonstration with evidence and a completed test report.

## Engineering records to maintain

For each test, record date, hardware revision, firmware commit, wiring changes, test conditions, expected result, actual result, pass/fail, and evidence. Never replace an untested planned value with a fabricated result.
