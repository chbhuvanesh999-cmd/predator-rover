# Project Overview

## 1. Problem and motivation

Plant inspection across a row can be repetitive. Predator Rover explores a small mobile platform that can stop at individual plants, capture images, and report possible pest detections to an operator.

## 2. Project objective

Build and demonstrate a four-plant indoor prototype that:
- travels in a straight line between defined inspection positions;
- captures an image at each stop;
- sends images to an AI vision service for pest/object detection;
- reports detections and rover status to a dashboard; and
- demonstrates a controlled, water-based intervention only when safe.

## 3. Demonstration requirements

| Parameter | Target |
|---|---|
| Plant count | 4 |
| Plant spacing | 20 cm |
| Surface | Indoor flat floor |
| Motion sequence | Inspect, advance, inspect, advance, inspect, advance, inspect |
| Total inter-plant travel | 60 cm |
| Intervention fluid | Water / harmless test liquid |

The spacing is measured between adjacent plant inspection positions. The rover makes three forward movements of 20 cm each.

## 4. Operating sequence

1. Operator checks the rover, battery, relay wiring, and emergency stop.
2. Rover starts at Plant 1 and remains stationary for image capture.
3. Image is sent to the AI service; the result is displayed or logged.
4. Rover advances one calibrated 20 cm interval and stops at Plant 2.
5. Repeat for Plants 3 and 4.
6. Rover ends the run in a stopped, pump-disabled state.

## 5. Scope and limitations

This is a controlled prototype, not a field-ready pesticide application system. Indoor floor movement does not establish reliable outdoor navigation. Pest classification quality depends on the dataset, lighting, camera focus, and model validation. Movement distance must be calibrated and measured on the actual test surface.

## 6. Current status

The RC car has been reported to move forward, backward, left, and right using its original remote. Four relay channels have been connected across remote buttons. Relay channel mapping, electrical compatibility, ESP32 interface, and repeatable 20 cm movement remain to be inspected and validated. Other planned subsystems are not yet claimed as operational.
