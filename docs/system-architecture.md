# System Architecture

## Architecture principle

Use the ESP32 for deterministic local motion sequencing and safety. Use a separate Python service for image inference. The rover must not depend on a cloud response to maintain a safe electrical state.

## Logical data flow

```text
Operator / Dashboard
        |
        | permitted commands, status
        v
 MQTT Broker / API
        |
        +--------------------------+
        |                          |
        v                          v
 ESP32 Motion Controller       Python AI Service
        |                          ^
        |                          |
        v                          |
 Relay interface              Plant image
        |                          |
        v                          |
 Original RC remote                 |
        |                          |
        v                          |
 RC receiver + motor drive          |
                                   |
 ESP32-CAM / OV2640 ----------------+
        |
        +---- image capture at each inspection stop

ESP32 local safety logic ---> movement enable / pump interlock
ESP32 actuator outputs -----> pump driver and servo (planned)
```

## Subsystems

### 1. Motion and safety controller

The ESP32 sequences the four inspection positions, commands the relay interface, and enforces stop conditions. The initial prototype may use calibrated timed movement for a controlled indoor demonstration. Wheel encoders or physical position markers can be considered if repeatability is insufficient.

### 2. RC remote relay interface

Relay contacts are intended to electrically simulate button presses on the existing remote. Before connecting an ESP32, inspect the relay module input voltage/current, trigger polarity, contact isolation, remote button topology, and battery voltage. Confirm which relay corresponds to each direction. Do not assume the four channels' order.

### 3. Vision subsystem

The ESP32-CAM captures an image when the rover is stationary. A Python API receives the image and runs a compact YOLO detector. A response should include at least:
- inspection/plant identifier;
- detected class;
- confidence score;
- bounding box;
- inference status and timestamp.

The model and dataset must be documented once selected and tested. Detection output is advisory; it should not directly trigger an unsafe actuator action.

### 4. Messaging and dashboard

MQTT topics should distinguish commands from telemetry. Proposed topic naming:
- `predator-rover/command/motion`
- `predator-rover/command/inspection`
- `predator-rover/telemetry/status`
- `predator-rover/telemetry/detection`
- `predator-rover/telemetry/safety`

Define and document payload schemas before integration. Reject malformed or stale commands.

### 5. Intervention subsystem

A low-voltage pump driver and servo/nozzle may be added after motion and vision are stable. The pump must default OFF, remain disabled while moving, and require an explicit safe command. Use water or a harmless test liquid for the prototype.

## Failure handling

- Wi-Fi/MQTT/API loss: stop safely; pump OFF.
- AI timeout or invalid response: log the failure; do not spray.
- Emergency stop: immediately inhibit movement and pump locally.
- Conflicting direction commands: reject and remain stopped.
- Low battery or controller reset: outputs should return to a safe state.

## Security

Keep broker/API credentials out of source control. Use a local configuration file or environment variables, and commit only a sanitized example configuration.
