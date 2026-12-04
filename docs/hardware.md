# Hardware Inventory and Verification

## Known / reported

| Item | Current information | Verification still needed |
|---|---|---|
| RC car and original remote | Car responds to forward, backward, left, and right remote controls | Identify receiver/drive electronics and power arrangement |
| Four-channel relay module | Four channels are connected across buttons on the remote | Module model, input voltage/current, trigger polarity, contact ratings, isolation |
| ESP32 controller | Planned motion controller | Confirm exact board and available GPIO pins |
| ESP32-CAM / OV2640 | Planned camera | Confirm board availability and power requirements |

## Planned components (not yet confirmed as available)

- ESP32 motion controller and regulated power supply
- ESP32-CAM with OV2640 camera
- Relay interface or optocoupler/transistor interface, selected after inspection
- Emergency-stop switch
- Battery monitoring / suitable voltage sensing
- Optional wheel encoder or position marker sensor
- Low-voltage DC pump and appropriate driver
- Servo and nozzle/tubing
- Wiring, connectors, mounting hardware, and a protected enclosure

## Electrical inspection checklist

Before wiring the ESP32:
1. Disconnect the car and remote batteries.
2. Photograph both sides of the relay module and note its model/labels.
3. Identify relay input pins, supply pins, and whether inputs are active-high or active-low.
4. Identify COM, NO, and NC contacts for each relay.
5. Measure or establish the voltage across each remote button contact in its idle and pressed states.
6. Determine whether the remote uses a shared ground, a matrix keypad, or another arrangement.
7. Map each relay channel to its actual remote function.
8. Verify that the relay contact arrangement safely reproduces a button press.
9. Only then choose the ESP32 interface and GPIO mapping.

Never connect an unknown relay coil or input directly to an ESP32 GPIO. ESP32 GPIOs are 3.3 V logic and cannot drive relay coils. Use a compatible relay input or a suitable driver/interface. Preserve the original remote electronics unless the design is deliberately changed and documented.

## Power design

Do not power motors, pump, servo, relay coils, and ESP32 from an unverified shared supply. Determine voltage/current requirements for each subsystem, provide suitable regulation and common reference where required, and avoid brownouts. Add protection appropriate to inductive loads and motor noise.
