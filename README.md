# IoT Robot Vacuum Simulator

A simulated robot vacuum that is driven with a joystick, detects obstacles, maps an apartment and streams its telemetry over MQTT to InfluxDB. It runs entirely in software, so no physical hardware is needed.

## Features

- **Two joystick modes:** drive the robot, or rotate the camera and ultrasonic sensor.
- **Simulated environment:** room dimensions and obstacles come from a configuration file. Distance readings match the robot's position, its orientation and the sensor angle.
- **Obstacle warning:** the buzzer beeps faster as the robot approaches an obstacle.
- **Collision prevention:** below the critical distance the buzzer sounds continuously and movement toward the obstacle is blocked. Turning and reversing still work.
- **360° scan:** a console command rotates the sensor through a full circle and measures distance every 15°.
- **Simulated photos:** the first time an obstacle comes within the warning distance, the camera records a photo name, timestamp, robot position and angle.
- **Battery simulation:** the battery drains while moving, warns below 20% and stops the robot at 0% until it is returned to the charger.
- **Apartment map:** the robot's path and detected obstacles are stored and shown on an XY chart.

## Architecture

```mermaid
flowchart LR
    C[Console app] --> D[Device simulator]
    F[Config file] --> D
    D -->|Batched messages| M[MQTT broker]
    M --> S[Server app]
    S --> I[(InfluxDB)]
    I --> V[Dashboard]
```

Each sensor and actuator runs in its own thread. A separate thread publishes readings in batches, so MQTT communication does not block the simulation. Locked sections are kept short to avoid deadlocks.

## Components

| Component | Role |
|---|---|
| Joystick | Controls the robot and the camera |
| Ultrasonic sensor | Measures distance to the nearest obstacle |
| Camera | Records simulated photos |
| Motor | Rotates the camera and ultrasonic sensor |
| Buzzer | Signals obstacles and low battery |

## Tech stack

- **Device simulator:** Python
- **Messaging:** MQTT
- **Server:** Flask
- **Database:** InfluxDB
- **Visualization:** TODO

## Getting started

### Prerequisites

- Python 3
- An MQTT broker
- InfluxDB


## Configuration

The configuration files define:

- device and component names
- sensor reading intervals
- warning and critical distance thresholds
- MQTT settings
- console logging, on or off for each component
- room dimensions and obstacle layout

Keep passwords and InfluxDB tokens out of the repository.

## Console control

While the simulator is running, the console can be used to:

- control actuators and trigger sensor events manually
- switch between drive and camera mode
- start a 360° scan
- return the robot to the charger
- turn logs on or off for each component without stopping it or its data


## Data and visualization

Every MQTT message includes the device name, the component name and a tag marking the value as simulated. InfluxDB stores component readings, robot position, obstacle coordinates and events.

The dashboard shows:

- the apartment map with the robot's path and detected obstacles
- obstacle distance and battery level over time
- recorded photos and the number of detected obstacles
- a panel for each sensor and actuator type


## Authors
- Uroš Milinović SV 55/2023

- Nikola Savić SV 34/2023

