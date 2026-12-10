# OmniCave

**Wine cellar management with AI sommeliers, designed for transparent display doors.**

> 26-2 Hanyang University Software Engineering Project

<img src="documents/images/hero-light.png" alt="OmniCave" width="100%">

## Links

<table>
  <tr><th width="300">Resource</th><th width="1000">Link</th></tr>
  <tr><td>Paper</td><td><a href="documents/OmniCave.pdf">PDF</a> · <a href="documents/OmniCave.tex">LaTeX source</a></td></tr>
  <tr><td>Presentation slides (KO)</td><td><a href="documents/OmniCave_Presentation.pdf">PDF</a> · <a href="documents/OmniCave_Presentation.pptx">PowerPoint</a></td></tr>
  <tr><td>Blog</td><td><a href="https://github.com/enkhbold0519/omnicave/wiki/Project-Overview-KO">Project (KO)</a> · <a href="https://github.com/enkhbold0519/omnicave/wiki/AI-Part-KO">AI (KO)</a> · <a href="https://github.com/enkhbold0519/omnicave/wiki/AI-Part-EN">AI (EN)</a></td></tr>
  <tr><td>Demo video</td><td><a href="https://youtu.be/Z9uF0HY8D40">YouTube</a></td></tr>
  <tr><td>Live demo</td><td><a href="https://omnicave.vercel.app">omnicave.vercel.app</a></td></tr>
</table>

## Overview

Premium wine cellars today are passive appliances: they hold temperature and humidity, but the owner still tracks
every bottle by hand, in a notebook or a separate app that never matches what is physically inside. OmniCave turns
the cellar into an actively managed collection. The glass door becomes a transparent OLED display that shows exactly
what is stored and where, and the cellar keeps its own inventory up to date.

OmniCave is built for collectors in their 40s to 60s who own large, valuable collections. Today they handle cold
bottles while typing into a small phone screen, and every bottle they move has to be entered by hand, so the records
drift from what is really on the racks and many give up on tracking altogether.

The system rests on four ideas:

- **The cellar knows its contents:** labels are read once, and every bottle's position is tracked in centimeters.
- **AI sommeliers:** four fictional critics debate a wine on the door.
- **Advice that comes to you:** drinking windows, a daily briefing and meal pairing.
- **One account, every screen:** the door, Android and iOS stay in sync.

## Key Features

- **AI sommelier debate:** four fictional sommeliers (Victor, Livia, Marcus and Jordan), one LoRA adapter each on
  Qwen2.5-7B, debate a bottle using evidence retrieved for that wine. On unseen wines, 98–100% of their answers pass
  our checks, against 0–28% for the base model.
- **Ask the sommeliers:** pair a wine with a meal, ask what to open tonight, or ask your own question.
- **Label reading:** Amazon Rekognition reads the label, Qwen turns the text into wine fields, the backend suggests a
  free spot, and the owner confirms.
- **Drinking windows:** an aging table built from 13,561 reviewed wines (87.5% status match, against 69.2% for a fixed
  rule), explained in one line by the AI.
- **Daily briefing:** wine news ranked by the owner's producers, regions and grapes, with a short AI note that cites
  each story.
- **Free bottle mapping:** positions in centimeters with supported stacking, a to-scale door view and a 3D view. Each
  scan is reconciled into new, moved, hidden and removed bottles.
- **Climate monitoring:** temperature and humidity per zone, with history and alerts.
- **Collection value:** market value over time, from WineAPI.io where available, otherwise a labeled estimate.
- **Live sync:** the door, Android and iOS share one account and several cellars, updated live over WebSocket.
- **Privacy:** 19+ age check, PIPA consents, data export and account deletion.

## Demo Video

[![Watch the OmniCave demo video](documents/images/demo-video.jpg)](https://youtu.be/Z9uF0HY8D40)

A two-minute tour, recorded from the running apps: the door display, live sync with Android, and the AI sommeliers.

<sub>Music: "Fashion Calm Technology" by Infraction ([source](https://youtu.be/Fga-yAFZBns)).</sub>

## Architecture

<img src="documents/images/architecture-light.png" alt="OmniCave architecture" width="100%">

## Tech Stack

| Layer | Technologies |
|---|---|
| Door display | React 19, TypeScript, Vite, webOS |
| Mobile | Kotlin, Jetpack Compose (Android); SwiftUI (iOS) |
| Backend | Python 3.12, FastAPI, WebSocket (live sync) |
| Database | PostgreSQL 17 on Amazon RDS; SQLite for development |
| AI | Qwen2.5-7B-Instruct, four LoRA adapters, vLLM on RunPod, RAG gateway |
| External services | Amazon Rekognition (label text), WineAPI.io (market prices), RSS feeds (wine news) |
| Infrastructure | Amazon EC2, Docker Compose, Caddy (HTTPS), Vercel, GitHub Actions (CI) |

## Try OmniCave

1. Open the live demo linked above, create an account, and sign in. The app creates a sample cellar with bottles.
2. Open **Inventory**, search for a wine, and select it. In its details, choose **Find** to highlight the bottle. Switch between **Door** and **3D** to see its position.
3. Open **Sommelier** to start a tasting, or **Briefing** to see news and drinking windows for the cellar.

The prototype uses simulated in-cellar scans and climate readings. AI features use fallback responses when the GPU service is unavailable.

For a local browser demo, start the [backend](backend/README.md) with its default mock providers, then start the [door display](webos/README.md).
See the [Android setup](mobile/Kotlin/README.md) and [iOS setup](mobile/ios/how-to-run-ios-app.md) for native clients.

## Testing

Six [GitHub Actions jobs](.github/workflows/ci.yml) run on every pull request. The backend tests run on both SQLite
and PostgreSQL 17 and cover 84% of the backend code.

| Component | Tests | What they cover | Runs in |
|---|---|---|---|
| Backend (pytest) | 66 | accounts and consents, inventory and geometry, scan reconciliation, labels, devices, climate, AI, live sync, prices | CI (SQLite and PostgreSQL) |
| Door display (Vitest) | 19 | sommelier score badges, offline cache and write queue, logout clean-up, screen saver | CI, before every build |
| Android (JUnit) | 11 | JSON models | CI, after compiling the app |
| iOS (XCTest) | 30 | JSON models, offline mode, API client; one UI journey | CI on macOS (29); the UI journey runs on a Mac with the iOS Simulator |
| AI prompt check | 1 | the served debate prompt still equals the one the LoRAs were trained on | CI |

The tests found real defects: a database statement that worked only on SQLite, offline changes sent twice after
reconnecting, and a logged-out user's data left on the door. All three are fixed.

```bash
cd backend && python -m pytest                    # backend
cd webos/wine-cellar-display && npm test          # door display
cd mobile/Kotlin && bash ./gradlew :app:testDebugUnitTest  # Android
cd mobile/ios && swift test                       # iOS (macOS only)
```

## Repository

```
omnicave/
├── backend/                   # FastAPI cloud API shared by all clients
│   ├── app/                   #   routes, inventory, vision, AI sommeliers, accounts
│   └── tests/                 #   pytest suite (SQLite and PostgreSQL in CI)
├── webos/
│   ├── wine-cellar-display/   # door display (React, webOS, Vercel)
│   └── edge/                  # appliance simulator: pairing, sensors, scans
├── mobile/
│   ├── Kotlin/                # Android app
│   └── ios/                   # iOS app
├── AI-7B/                     # sommelier LoRA training, evaluation and RAG gateway
├── deploy/                    # AWS deployment (Docker Compose, Caddy)
├── documents/                 # paper, slides, diagrams
└── .github/workflows/         # CI
```

## Team

**Four Seasons**

| Name | Organization | Email |
|---|---|---|
| Naomi K. Fossaberg | Department of Computer Science, IT University of Copenhagen | nafo@itu.dk |
| Enkhbold Myagmarjav | Department of Information Systems, Hanyang University | enkheeboldu@hanyang.ac.kr |
| Chiang Jun Han | Department of Electrical and Electronic Engineering, Nanyang Technological University | jchiang009@e.ntu.edu.sg |
| Sungbin Bae | Department of Mathematics, Hanyang University | charliepro@hanyang.ac.kr |
