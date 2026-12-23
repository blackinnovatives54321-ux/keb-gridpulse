# KEB GridPulse — Smart Streetlight Fault Detection & Monitoring System

Full-stack IoT-enabled Smart Streetlight Fault Detection, Monitoring, and Maintenance Dispatch System built on the **KEB GridPulse** design system.

## Architecture & Tech Stack

- **Frontend (`frontend/`)**: React 18, TypeScript, Tailwind CSS (KEB GridPulse tokens), Recharts, Leaflet (OpenStreetMap), Socket.IO Client, React Router v6.
- **Backend (`backend/`)**: Node.js, Express.js, Mongoose (MongoDB with automatic embedded `mongodb-memory-server` fallback for local dev), Socket.IO, MQTT (`mqtt` + embedded `aedes` broker fallback), JWT + `bcryptjs`, `multer` (repair photo uploads), `pdfkit` (PDF reports).

## Project Structure

- `backend/src/config/db.js` — MongoDB connection with embedded fallback
- `backend/src/models/` — All 10 Mongoose collections (`Users`, `Streetlights`, `Controllers`, `SensorReadings`, `FaultAlerts`, `WorkOrders`, `MaintenanceHistory`, `ThresholdConfigurations`, `Notifications`, `SystemLogs`)
- `backend/src/services/faultDetectionService.js` — Configurable threshold engine, flickering window detector, deduplicated alerts, safety-gated auto-correction, and offline heartbeat monitor
- `backend/src/services/mqttService.js` — MQTT subscriber (`streetlights/+/sensor-data`, `streetlights/+/heartbeat`) + embedded Aedes broker fallback
- `backend/src/services/simulationService.js` — End-to-end IoT simulator publishing through MQTT
- `frontend/src/pages/` — All 11 KEB GridPulse screens wired to live REST + Socket.IO APIs

## Setup & Execution

1. **Environment Variables**
   Copy `.env.example` to `backend/.env` (already pre-configured for local development in `backend/.env`).

2. **Install Dependencies**
   ```bash
   npm run install:all
   ```

3. **Start the Backend (Port 5000)**
   ```bash
   npm run dev:backend
   ```
   On startup, the backend connects to MongoDB (or starts an embedded MongoDB instance if local `mongod` is not running), seeds initial KEB data if empty, connects to MQTT (or starts an embedded Aedes MQTT broker on port 1883), and starts the Socket.IO server.

4. **Start the Frontend (Port 5173)**
   ```bash
   npm run dev:frontend
   ```
   Open `http://localhost:5173` in your browser.

## Demo Credentials

Password for all seeded demo accounts: `GridPulse@2026`

- **KEB Engineer / Operator**: `r.deshmukh@keb-ops.gov.in`
- **System Admin**: `admin@keb-ops.gov.in`
- **Field Technician**: `k.nair@keb-ops.gov.in`

## MQTT Telemetry Payload

Topic: `streetlights/{streetlightId}/sensor-data`
```json
{
  "streetlightId": "SL-104",
  "controllerId": "CTRL-014",
  "voltage": 198.4,
  "current": 0.38,
  "lightOutput": 285,
  "protectionTripped": false,
  "timestamp": "2026-12-23T14:20:00.000Z"
}
```
