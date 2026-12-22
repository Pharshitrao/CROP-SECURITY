# KrishiRaksha — Crop Security & Field Monitor

A multi-page IoT crop-protection web dashboard built for an **ESP32 field node** synced through **Firebase Realtime Database**, featuring a live perimeter radar, browser alarm synthesizer, deterrent controls, alert analytics, and a built-in Demo Simulator.

## Pages

- **`index.html` — Live Field Monitor**: Real-time hero alert status, PIR motion, ultrasonic distance, acoustic noise level, node heartbeat, 45-sample telemetry trend chart, deterrent control deck (`buzzer`, `strobe`, `ultrasonic`, browser siren), mini radar snapshot, and recent alerts.
- **`radar.html` — Interactive Field Radar**: High-DPI HTML5 canvas sweep radar (`400 cm` range), adjustable proximity & acoustic thresholds, sector status cards, and manual deterrent pad.
- **`alerts.html` — Alert History & Analytics**: 24-hour intrusion activity histogram, distance breakdown chart, filterable/searchable alert log, and CSV export.
- **`settings.html` — Firebase & ESP32 Setup**: In-browser Firebase RTDB URL manager, config snippet parser, live connection tester, alarm tone/theme preferences, and ESP32 RTDB schema reference.

## Firebase Realtime Database Setup

The default database URL in `js/krishi-core.js` is configured to:

```text
https://motorsensor-cea5f-default-rtdb.firebaseio.com
```

You can also change or test the database URL anytime from **`settings.html`** without editing code.

### Expected RTDB Paths

```json
{
  "status": {
    "alarm": false,
    "link": true,
    "active": true,
    "pir": false,
    "distance": 145,
    "sound": 340
  },
  "control": {
    "armed": true,
    "buzzer": false,
    "strobe": false,
    "ultrasonic": false
  },
  "events": {
    "-NxyzPushId": {
      "ts": 1766250000000,
      "distance": 74,
      "sound": 1380,
      "pir": true
    }
  }
}
```

## Running Locally

Start the zero-dependency Node server in this directory:

```bash
node server.js
```

Then open `http://localhost:8080/index.html` in your browser.
