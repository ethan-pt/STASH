# STASH

**Smart Tracking and Automated Spray Hub**  

STASH is a work-in-progress IoT system that allows my cats to dispense spray catnip by pressing a physical button while the system tracks usage, enforces permissions, and lays the groundwork for cat-specific identification via computer vision.

At its core, STASH connects embedded hardware to a backend API over a local network, with plans to expand into computer vision and persistent data storage.

It’s a serious technical project built around a very unserious idea.

---

## Why This Project Exists

I built STASH to:

- Learn embedded systems programming from scratch
- Learn FastAPI and hone my backend API design skills
- Design a multi-component system that can evolve over time
- Gain hands-on experience with hardware, networking, and system integration

Before starting this project, I had no prior experience with C++ or FastAPI. Everything here was learned incrementally while building a working system.

---

## High-Level Architecture (Current)

```
    [ Physical Button ]
            |
            v
        [ ESP32 ]
            |
            |  HTTP POST (API key authenticated)
            v
    [ FastAPI Server ]
            |
            v
   [ Decision Response ]
            |
            v
[ Servo-Controlled Spray ]
```

- The ESP32 handles hardware I/O and network communication
- The FastAPI server handles authorization, request validation, and decision-making
- All communication occurs over a local network

---

## Repositories

This project is split into two functional repositories:

### [ESP32 Firmware:](https://github.com/ethan-pt/sprayer-assembly)

**Controls hardware and communicates with the backend**  

Responsibilities:

- Connect to WiFi with automatic reconnection
- Detect button presses
- Authenticate with the backend using an API key
- Request permission before dispensing
- Drive two servo motors to actuate a spray mechanism

### [FastAPI Backend:](https://github.com/ethan-pt/catnip-dispenser-api)

**Handles requests, authorization, and future logic**  

Responsibilities:

- Authenticate devices via API key
- Validate dispense requests
- Track button press events (currently in memory)
- Respond with permission decisions

---

## ESP32 Firmware Details

### Hardware

- Microcontroller: ESP32-S3 DevKit
- Input: Physical button (pull-up configuration)
- Output: Two SG90 servos
- Libraries:
  - ESP32Servo
  - ArduinoJson
  - WiFi / HTTPClient

### Behavior

1. ESP32 connects to WiFi (with retries and reboot on failure)
2. Button press is detected
3. ESP32 sends an authenticated POST request to the API
4. If permission is granted:
    - Both servos cycle through a spray motion
5. Button is debounced by waiting for release

The ESP32 **never decides on its own** whether to spray — it always asks the server first.

---

## API Design (Current)

### Authentication

- API key passed via `X-API-Key` header
- Key is stored in environment variables on the server
- Designed for local-network use only

### Endpoints

`POST /api/v1/dispense/request`

Request body:

```json
{
  "device_id": "esp32-001"
}
```

Response:

```json
{
  "allowed": true,
  "device_id": "esp32-001"
}
```

Purpose:

- Authorize a dispense request
- Increment internal counters
- Log request metadata

`GET /api/v1/stats`

Returns:

- Total button press count
- Last 10 recorded presses (device ID + timestamp)

Currently backed by **in-memory state** only.

---

## What Exists vs What’s Planned

### Implemented

- End-to-end ESP32 → FastAPI communication
- API key authentication
- JSON request/response handling
- Servo actuation based on server response
- Basic request tracking

### Planned

- Dockerize the FastAPI server
- Add PostgreSQL for persistent storage
- Track usage per cat instead of per device
- Add rate limiting / overuse protection
- Introduce a computer vision pipeline for cat identification
- Move image capture off a laptop webcam
- Migrate hardware to Raspberry Pi Zero 2 + camera module
- Swap SG90s for single MG90

The system is intentionally structured so these additions don’t require major rewrites.

---

## Computer Vision (Planned)

Future versions of STASH will identify **which cat pressed the button** using a custom-trained Convolutional Neural Network (CNN) for computer vision.

Planned characteristics:

- Tailored specifically to my cats
- Combines facial and coat recognition features
- Uses transfer learning to reduce training time
- Optimized for reliability, not general-purpose use

Exact tooling (OpenCV, TensorFlow, etc.) is still under evaluation.

---

## Engineering Challenges & Lessons Learned

- Learned C++ well enough to write non-trivial embedded firmware
- Learned FastAPI from scratch
- Designed a hardware system that depends on backend decisions
- Implemented safe failure behavior (retries, reboots, denial by default)
- Learned how quickly “simple” IoT projects become distributed systems

This project emphasized **iteration, integration, and system thinking** over polish.

---

## Project Status

**Work in Progress**  
This repository documents the project as it grows.

---

## Final Notes

STASH is intentionally a little ridiculous, but the engineering is not.

It’s a hands-on exploration of IoT systems, backend services, and hardware-software integration, built with room to grow and improve.
