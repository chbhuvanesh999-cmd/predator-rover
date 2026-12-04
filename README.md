# Predator Rover

**IoT-enabled autonomous agricultural rover for plant-level pest detection and precision intervention.**

Predator Rover is a student prototype designed to travel along a short row of plants, capture plant images, identify possible pest presence using an AI vision service, and demonstrate a targeted water-based intervention.

> **Development status:** Initial project documentation. Hardware integration, movement calibration, camera capture, AI inference, and end-to-end testing are still in progress. No performance results are claimed yet.

## Prototype target

- Demonstration environment: indoor, flat floor
- Plant count: 4
- Plant-to-plant spacing: 20 cm
- Travel sequence: inspect Plant 1, advance 20 cm, inspect Plant 2, advance 20 cm, inspect Plant 3, advance 20 cm, inspect Plant 4
- Total planned forward travel between the first and last plant: 60 cm
- Existing platform: RC car controlled through its original remote electronics
- Current relay arrangement: four relay channels are connected across buttons on the RC remote. Electrical compatibility and channel mapping must be verified before ESP32 automation.

## System overview

1. **Motion controller (ESP32):** issues movement commands, sequences inspection stops, monitors safety conditions, and controls local actuators.
2. **RC drive system:** the existing RC receiver and motor electronics remain responsible for driving the car. Relay contacts are intended to simulate remote-button presses, subject to electrical inspection.
3. **Camera (ESP32-CAM / OV2640 planned):** captures plant images at inspection stops.
4. **AI service (planned):** a Python API hosts a compact YOLO object-detection model and returns detected class, confidence, and bounding-box information.
5. **Messaging and dashboard (planned):** MQTT carries telemetry, detections, and permitted commands; a dashboard presents rover status and inspection results.
6. **Intervention unit (planned):** a small pump and servo/nozzle arrangement demonstrates targeted water spraying. The prototype will use water or a harmless test liquid, not pesticide.

See [System Architecture](docs/system-architecture.md), [Movement Plan](docs/movement-plan.md), [Hardware](docs/hardware.md), and [Development Roadmap](docs/development-roadmap.md).

## Safety principles

- Keep emergency stop and actuator interlocks local to the rover.
- Stop the rover if communication is lost or a safety condition is triggered.
- Disable the pump by default; only permit a spray demonstration when the rover is stationary and the command is explicitly authorized.
- Never allow opposing movement commands to be active simultaneously.
- Verify relay-board input requirements and remote-button circuit voltage before connecting the ESP32.
- Disconnect power before changing wiring.
- Use water or a harmless test liquid for demonstrations.

## Repository structure

```text
predator-rover/
├── README.md
└── docs/
    ├── project-overview.md
    ├── system-architecture.md
    ├── movement-plan.md
    ├── hardware.md
    └── development-roadmap.md
```

## Development workflow

Work in small, testable phases. Record wiring, firmware versions, calibration values, test conditions, and observed results as they are verified. Do not document planned features as completed functionality.

## License

No license has been selected yet. Until a license is added, all rights are reserved by the repository owner.
