<div align="center">
  <img src="assets/icon.png" alt="AirScope App Icon" width="96" height="96" />
  <h1>AirScope</h1>
  <p><strong>Real-Time Flight Tracker &amp; Aviation Weather Platform</strong></p>

  <p>
    <a href="https://github.com/HarryHoa/AirplaneScope/releases/latest">
      <img src="https://img.shields.io/badge/Download-Android%20APK-111111?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
    </a>
    <img src="https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 10" />
    <img src="https://img.shields.io/badge/React%20Native%20(Expo)-000020?style=for-the-badge&logo=expo&logoColor=white" alt="React Native Expo" />
    <img src="https://img.shields.io/badge/TiDB%20Cloud-E30C34?style=for-the-badge&logo=mysql&logoColor=white" alt="TiDB Cloud" />
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  </p>
</div>

---

## Overview

**AirScope** is a full-stack real-time flight tracking and aviation weather application built with **.NET 10**, **SignalR**, **TiDB Cloud**, and **React Native (Expo)**.

This repository hosts **public Android releases**, product documentation, and system architecture notes. The application connects to a live production backend deployed via Docker and Caddy HTTPS on DigitalOcean.

> **Note on Source Code:** The backend and mobile source repositories are currently private. Full code walkthroughs or repository access can be provided upon request during interviews.

---

## Screenshots

<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/01-live-map.jpg" width="230" alt="Live Radar Map" /><br/>
      <sub><strong>Live Radar Map</strong><br/>Real-time ADS-B traffic &amp; airline badges</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/02-flight-status.jpg" width="230" alt="Flight Status & Airport Weather" /><br/>
      <sub><strong>Flight Status &amp; Weather</strong><br/>Live ETA, terminals &amp; airport conditions</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/03-flight-journey.jpg" width="230" alt="Flight Journey & Replay" /><br/>
      <sub><strong>Flight Journey &amp; Replay</strong><br/>Recorded FlightAware track &amp; replay</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/04-telemetry-chart.jpg" width="230" alt="Telemetry Chart" /><br/>
      <sub><strong>Recorded Telemetry</strong><br/>Altitude &amp; ground speed profile</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/05-aircraft-info.jpg" width="230" alt="Aircraft Details" /><br/>
      <sub><strong>Aircraft Info</strong><br/>Airframe photo &amp; route metadata</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/06-weather-scene.jpg" width="230" alt="Aviation Weather Scene" /><br/>
      <sub><strong>Aviation Weather</strong><br/>Airport forecast &amp; animated 3D scenes</sub>
    </td>
  </tr>
</table>

---

## Download (Android)

1. Go to the [**Latest Release**](https://github.com/HarryHoa/AirplaneScope/releases/latest) page.
2. Download `AirScope-v1.0.0.apk` under **Assets**.
3. Open the APK on your Android device (allow *"Install unknown apps"* if prompted).
4. Launch **AirScope** — live radar data and aviation weather load automatically with no sign-up required.

---

## Key Features

- **Live Radar Map:** Smooth interactive map powered by MapLibre with real-time aircraft positions, heading, altitude, ground speed, airline badges, and zoomed-out traffic density overview.
- **Real-Time Telemetry Streaming:** Stateful WebSocket updates via SignalR sending only changed or removed aircraft, with automatic REST fallback on unstable mobile connections.
- **Flight Details & Track Replay:** Route lookup, airport metadata from a built-in 7,708-airport catalog, and an interactive timeline scrubber with variable playback speeds (`10x`–`300x`).
- **Aviation Weather:** Live local forecasts (Open-Meteo) paired with aviation METAR weather reports and animated weather scenes.
- **Account Sync & Security:** Optional user accounts secured with short-lived JWTs, rotating refresh tokens, and per-endpoint rate limiting.

---

## System Architecture

```mermaid
flowchart LR
    Client["Mobile App<br/>React Native (Expo) + MapLibre"]

    subgraph Edge["Production VPS (DigitalOcean + Docker)"]
        Caddy["Caddy Reverse Proxy<br/>Auto-HTTPS / HTTP3"]
        API[".NET 10 Web API & SignalR Hub<br/>JWT Auth + Rate Limiter"]
        Grid["Spatial Grid Cache (4°×4°)<br/>120-Cell Cap + Quota Guard"]
        Queue["BoundedChannel Queue<br/>Async Write-Behind Worker"]
    end

    DB[("TiDB Cloud<br/>Flight History & Users")]

    subgraph Sources["External Data Sources"]
        ADSB["adsb.lol<br/>Live ADS-B Radar"]
        WX["Open-Meteo & METAR<br/>2.5s Timeout / 3h Stale Fallback"]
        FA["FlightAware AeroAPI<br/>Rate-Limited (60/min Cap)"]
    end

    Client <-->|"HTTPS REST / WSS SignalR"| Caddy
    Caddy <--> API
    API <--> Grid
    API -->|"Non-blocking Enqueue"| Queue
    Queue -->|"Batch Persist"| DB
    Grid -->|"Shared In-Flight Fetch"| ADSB
    API --> WX
    API --> FA
```

---

## Engineering Highlights

- **Spatial Caching & Quota Control:** Partitioned the map into `4°×4°` grid cells (`120`-cell memory cap, `1,200` req/day upstream budget) with shared in-flight request deduplication, serving zoomed-out density views straight from memory with `0` extra upstream calls.
- **Real-Time Delta Streaming:** Pushes live aircraft updates over SignalR WebSockets using stateful diffs (only changed or removed flights) instead of full snapshots, falling back seamlessly to REST polling when connections drop.
- **Async Write-Behind & Multi-Source Fallback:** Decouples live map reads from TiDB Cloud writes using a `BoundedChannel` background queue; combines free radar and weather feeds (`2.5s` timeout, `3h` stale-while-error fallback) with rate-limited FlightAware lookups (`60/min` global cap) and an embedded `7,708`-airport catalog.
- **Security & Automated Deployment:** Uses JWT authentication with refresh-token rotation, per-endpoint rate limiting, and automated Docker CI/CD via GitHub Actions with Caddy auto-HTTPS on DigitalOcean.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | .NET 10, ASP.NET Core Web API, SignalR, Entity Framework Core |
| **Database** | TiDB Cloud (MySQL-compatible) |
| **Mobile Client** | React Native, Expo, TypeScript, MapLibre, NativeWind, Reanimated |
| **Data Feeds** | adsb.lol (ADS-B), Open-Meteo, Aviation Weather (METAR), FlightAware AeroAPI |
| **Infrastructure** | Docker, Caddy (Auto-HTTPS), GitHub Actions (CI/CD + GHCR), DigitalOcean |

---

## Author

**Hoa Ho Quoc Dai** — Software Engineer  
GitHub: [@HarryHoa](https://github.com/HarryHoa) · Email: `harryhoa2403@gmail.com`
