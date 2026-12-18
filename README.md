# ESP32-CAM Event Alert Module

An ESP32-CAM module that responds to a hardware-controller event, captures a still image, and sends a notification through a messaging service.

**Full build guide:** wiring, parts list, firmware notes and bench photos are in the [complete ESP32-CAM Event Alert Module guide on SMB Robotics](https://smbrobotic.com/robotics-build-guides/esp32-cam-event-alert-module/).

**Stage** · Firmware prototype

## System overview

```mermaid
flowchart TD
    n0["Controller event"] --> n1["ESP32-CAM event handler"]
    n1["ESP32-CAM event handler"] --> n2["Still image capture"]
    n2["Still image capture"] --> n3["Messaging notification"]
```

## Project notes

- The camera board receives its event over serial from a separate controller.
- The firmware prepares a short text alert and a still image.

## Components

| Component | Use | Verified model or detail |
| --- | --- | --- |
| AI-Thinker ESP32-CAM | UART event and snapshot controller | AI-Thinker pin map declared in sketch |
| Camera module | JPEG still capture | Sensor model not stated in sketch |
| External UART event controller | Trigger source | Separate controller, exact board not established by this sketch |

## Pin assignments

| Board | Signal | Pin | Notes |
| --- | --- | --- | --- |
| AI-Thinker ESP32-CAM | Controller event UART RX | GPIO13 | Camera-board UART receive. No transmit pin is assigned. |
| AI-Thinker ESP32-CAM | Camera data D0–D7 | GPIO5, GPIO18, GPIO19, GPIO21, GPIO36, GPIO39, GPIO34, GPIO35 | Internal camera map in data-bit order |
| AI-Thinker ESP32-CAM | Camera XCLK | GPIO0 | Internal camera clock |
| AI-Thinker ESP32-CAM | Camera PCLK | GPIO22 | Internal pixel clock |
| AI-Thinker ESP32-CAM | Camera VSYNC | GPIO25 | Internal frame sync |
| AI-Thinker ESP32-CAM | Camera HREF | GPIO23 | Internal line reference |
| AI-Thinker ESP32-CAM | Camera SCCB data | GPIO26 | Internal camera control data |
| AI-Thinker ESP32-CAM | Camera SCCB clock | GPIO27 | Internal camera control clock |
| AI-Thinker ESP32-CAM | Camera power down | GPIO32 | Internal camera power-down signal |
| AI-Thinker ESP32-CAM | Camera reset | Unassigned | The firmware specifies -1. |

## Setup and verification

1. Use a controlled bench setup and point the camera at a test card or other non-personal subject.
2. Send a dummy event from a compatible controller and check that one image is captured.
3. Verify notification output with a private sandbox destination or an offline mock.

## Configuration notes

- Camera signals listed as internal pins describe the existing AI-Thinker board map. They are not additional external wiring instructions.
- The public documentation omits messaging credentials, accounts, and delivery endpoints.

## Release notes

- The public sketch records a JPEG frame locally on a UART test event and reports its byte count. Messaging, network credentials, and the old insecure transport are omitted.

## Source files

- [source/firmware/esp32cam_event_alert/esp32cam_event_alert.ino](source/firmware/esp32cam_event_alert/esp32cam_event_alert.ino)

## Built by SMB Robotics

This project was built and tested by [SMB Robotics](https://smbrobotic.com/), an engineering team in Pakistan. Browse more open builds in our [ESP32 project ideas we have actually built](https://smbrobotic.com/esp32-project-ideas/). Need a custom version? See our [custom robotics services](https://smbrobotic.com/custom-robotics-services/) and [custom PCB design services](https://smbrobotic.com/custom-pcb-design-services/).
