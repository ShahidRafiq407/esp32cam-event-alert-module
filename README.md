# ESP32-CAM Event Alert Module

An ESP32-CAM module that responds to a hardware-controller event, captures a still image, and sends a notification through a messaging service.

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
