# ☀️ Solar Tracking System

**Using Arduino, LDR Sensors and a Servo Motor**

> Follow the Sun. Power the Future.

## Contents

- [Demo](#demo)
- [Abstract](#abstract)
- [Introduction](#introduction)
- [Objectives](#objectives)
- [Components](#components)
- [Block Diagram](#block-diagram)
- [Working Principle](#working-principle)
- [Types of Solar Trackers](#types-of-solar-trackers)
- [Advantages and Limitations](#advantages-and-limitations)
- [Applications](#applications)
- [Social Impact](#social-impact)
- [Conclusion](#conclusion)

## Demo

[![Solar tracker demo](demo.gif)](demo.mp4)

▶️ [Watch the full demo video](demo.mp4): hardware setup and light tracking test using a torch.

## Abstract

The Solar Tracking System automatically turns a solar panel towards the brighter direction of sunlight. It uses two LDR sensors, an Arduino Uno and an SG90 servo motor to improve sunlight alignment. A TP4056 module charges a 3.7 V rechargeable battery from the solar panel.

## Introduction

Fixed solar panels stay at one angle and cannot follow the sun through the day. This project uses Arduino to rotate the panel towards stronger sunlight automatically.

## Objectives

- Develop an automatic solar tracking system.
- Detect sunlight using LDR sensors.
- Control panel movement using Arduino.
- Improve the alignment of the panel with sunlight.

## Components

| Component | Purpose |
|---|---|
| Arduino Uno R3 | Reads sensor values and controls the system |
| 2 × LDR sensors | Detect light intensity from two directions |
| 10 kΩ resistors | Form voltage-divider circuits with the LDRs |
| SG90 servo motor | Rotates the solar panel |
| 5 V / 6 V solar panel | Converts sunlight into DC electricity |
| TP4056 module | Controls charging of the lithium cell |
| 3.7 V Li-ion battery | Stores electrical energy |

## Block Diagram

```mermaid
flowchart LR
    subgraph Control["Control System"]
        LDR["LDR 1 & 2<br>Sense sunlight"] --> ARD["Arduino<br>Compare readings"] --> SERVO["Servo Motor<br>Move panel"]
    end
    subgraph Storage["Energy Storage System"]
        PANEL["Solar Panel<br>Generate DC"] --> TP["TP4056<br>Control charging"] --> BAT["3.7 V Battery<br>Store energy"]
    end
    SERVO -. rotates .-> PANEL
```

## Working Principle

1. Two LDR sensors detect the light falling on opposite sides of the panel.
2. The Arduino compares their readings.
3. It sends a signal to the servo motor.
4. The servo turns the panel towards the brighter side.
5. The panel's DC output passes through the TP4056 module to charge the battery.

## Types of Solar Trackers

| Type | Movement | Notes |
|---|---|---|
| **Single-axis** (used here) | One direction, usually east to west | Simpler and lower cost |
| Dual-axis | East–west and up–down | More complex and costly |

## Advantages and Limitations

**Advantages**

- Automatically follows the brighter direction of sunlight.
- Can improve solar energy collection compared with a fixed panel.
- Uses commonly available components.
- Reduces the need for manual adjustment.

**Limitations**

- The servo motor consumes some power.
- Moving parts need maintenance.
- Tracking is less useful in weak or cloud-diffused sunlight.
- Costs more than a simple fixed mount.

## Applications

- Solar power plants
- Solar street lights
- Solar water-pumping systems
- Home solar systems
- Educational renewable-energy projects

## Social Impact

- **Homes:** Can help households collect more solar energy and rely less on grid electricity.
- **Farmers:** Solar-powered pumps can support irrigation where electricity access is limited.
- **Rural communities:** Solar systems can provide power where grid supply is limited.
- **Students:** Offers practical learning about sensors, Arduino and clean-energy technology.

## Conclusion

The Solar Tracking System uses LDR sensors, an Arduino and a servo motor to turn a solar panel towards stronger sunlight. It demonstrates a simple way to combine automation with renewable energy, and shows how the generated electricity can be stored in a rechargeable battery.

## Repository Files

| File | Description |
|---|---|
| `README.md` | Project overview |
| `Project_Report.pdf` | Final project report |
| `demo.mp4` | Demo video |
| `demo.gif` | Demo preview |
