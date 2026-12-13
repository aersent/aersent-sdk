# Aersent SDK

**Connect your code to a real drone**

Flight control, live video, and telemetry for experiments beyond the screen

[aersent.com](https://aersent.com/) · English · [简体中文](README.zh-CN.md)

[![An Aersent drone flying indoors toward a doorway](assets/flight-preview.gif)](assets/research-flight.mp4)

**[Watch the flight reel ↗](assets/research-flight.mp4)** · 11 seconds · Two indoor flights filmed from the ground

Shown with Aersent’s internal navigation model and Station application. **The model is not currently open source and is not included in this SDK.** This repository focuses on the interfaces for controlling the aircraft and accessing its video and telemetry.

The preview shows one continuous shot at normal speed. The full reel combines two separate recordings.

## Python API preview

**In development** · The examples show the proposed API. The Python package is not yet available.

Connect to the drone, read its battery voltage, and get the latest camera frame. Replace the example IP address with your drone’s address.

```python
from aersent import Drone

with Drone(host="192.168.1.42") as drone:
    state = drone.telemetry.latest()
    print(f"Battery: {state.battery_v:.2f} V")
    frame = drone.video.latest_frame()
```

Once the drone is airborne and your program has control, send the forward speed, vertical speed, and yaw rate together in one command on each control update.

```python
drone.control.velocity(
    forward=forward_speed,
    vertical=vertical_speed,
    yaw_rate=yaw_rate,
)
```

Your application supplies all three values on each call. To request HOLD, call `drone.control.hold()` separately.

## What the SDK is being built to expose

The scope below builds on the aircraft’s existing control and streaming interfaces. These are planned SDK capabilities, not released Python APIs.

| Area | Interface scope | What you can build with it |
| --- | --- | --- |
| Connection | Device information, control sessions, and connection state | A script that connects to a specific aircraft |
| Flight operations | Arm, disarm, take off, land, emergency stop, and flight status | Explicit flight procedures with execution feedback |
| Motion control | Forward speed, vertical speed, and yaw rate in one command, plus a separate HOLD action | Keyboard control, interactive experiments, or policy outputs |
| Telemetry | Attitude, estimated position and velocity, height, battery, and flight state | Live experiment monitoring and analysis |
| Video | Latest decoded frames and the original H.264 stream | Computer vision inputs, viewing, and recording |
| Experiment records | Video, telemetry, commands, and acknowledgements | Traceable records of observations and actions |

The first client is planned for Python, with video support as an optional dependency. Supported operating systems, firmware versions, and units will be documented alongside the first tested release.

## Bring your own policy

Your policy can be a small script, an interactive controller, or a vision model. The SDK’s role is to carry observations and commands between that application and the aircraft.

```mermaid
flowchart LR
    A["Your application or model"] -->|"Commands"| B["Aersent SDK · planned client"]
    B -->|"Video and telemetry"| A
    B -->|"Flight commands"| C["Aersent aircraft"]
    C -->|"Video and flight feedback"| B
```

The SDK is designed to work without Aersent’s internal model or a model-service account. Language understanding, object recognition, tracking, and navigation policy belong to the application you connect.

The demonstration model, its weights, training code, and datasets are outside this repository’s scope. Access to a hosted version of that model is not included or promised by this SDK.

## Control with explicit meaning

A useful control interface should make it clear what was requested and what the aircraft actually reported.

- **Commands and outcomes are separate** — an accepted takeoff command does not mean the aircraft has reached a target height
- **Zero velocity and HOLD are distinct** — HOLD uses the aircraft’s existing braking and position-hold behavior
- **Feedback keeps its provenance** — data carries its available source timing and validity information; a forwarding acknowledgement is not proof of completed movement
- **Connection behavior is documented** — control ownership, cancellation, disconnection, and reconnection follow the supported firmware’s semantics

The current aircraft interface has a single control-session owner and a single basic-telemetry subscriber. The initial SDK workflow will connect directly to the aircraft; concurrent use with an independent Station controller is not part of the initial scope.

## Planned examples

| Start with | Then explore |
| --- | --- |
| Connect and read flight state | Monitor telemetry during an experiment |
| Display the live camera feed | Feed the latest frame to your own model |
| Take off and land | Follow flight state changes in telemetry |
| Send velocity commands | Compare commanded and reported velocities, then explore how zero velocity differs from HOLD |
| Record video and flight feedback | Inspect the observations, commands, and acknowledgements |

Runnable examples and the quick start will be added with the implementation. Each release will identify the hardware and firmware used for verification, with simulation, ground checks, and flight testing reported separately.

## Follow the project

[Development updates](https://github.com/aersent/aersent-sdk) · [Questions and integration requests](https://github.com/aersent/aersent-sdk/issues)

Working on a particular experiment? Describe the observations and control inputs your application needs in an issue.
