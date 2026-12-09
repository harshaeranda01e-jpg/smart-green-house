# Smart Green House API

Backend REST API for the **Smart Green House — 3D CAD Twin & ESP32 Hardware Studio** project.

## Endpoints
- `GET /api/health` — API status check
- `GET /api/status` — Full telemetry, controls, and ESP32 GPIO map
- `GET /api/telemetry` — Latest sensor readings (`temp`, `hum`, `soil`, `tank`, `solar`, `bat`, `fire`)
- `POST /api/telemetry` — Push new sensor data from ESP32 or simulator
- `GET /api/controls` — Current actuator & climate settings
- `POST /api/controls` — Update pump, mist, UV, fan, servo, or AI Auto-Pilot state
- `GET /api/history` — Recent telemetry readings

## Run Locally
```bash
npm install
npm start
```
