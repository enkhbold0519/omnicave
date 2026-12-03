# OmniCave

**Wine cellar management with AI sommeliers, designed for transparent display doors.**

> 26-2 Hanyang University Software Engineering Project

<img src="documents/images/hero-light.png" alt="OmniCave" width="100%">

<p align="center">
  <a href="https://github.com/enkhbold0519/omnicave/actions/workflows/ci.yml"><img src="https://github.com/enkhbold0519/omnicave/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
</p>

<sub>Option A</sub>

<p align="center">
  <a href="documents/wine_cellar.pdf"><img src="https://img.shields.io/badge/Paper-PDF-555555?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Paper PDF"></a>
  <a href="documents/wine_cellar.tex"><img src="https://img.shields.io/badge/Paper-LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="Paper LaTeX source"></a>
  <a href="https://youtu.be/ECNKfblYHmk"><img src="https://img.shields.io/badge/Demo_video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Demo video"></a>
  <a href="https://omnicave.vercel.app"><img src="https://img.shields.io/badge/Live_demo-omnicave.vercel.app-B08D57?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
  <br>
  <a href="https://github.com/enkhbold0519/omnicave/wiki/Project-Overview-KO"><img src="https://img.shields.io/badge/Blog-Project_%28KO%29-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Blog: Project (KO)"></a>
  <a href="https://github.com/enkhbold0519/omnicave/wiki/AI-Part-KO"><img src="https://img.shields.io/badge/Blog-AI_%28KO%29-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Blog: AI (KO)"></a>
  <a href="https://github.com/enkhbold0519/omnicave/wiki/AI-Part-EN"><img src="https://img.shields.io/badge/Blog-AI_%28EN%29-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Blog: AI (EN)"></a>
  <img src="https://img.shields.io/badge/Slides-coming_soon-lightgrey?style=for-the-badge&logo=googleslides&logoColor=white" alt="Slides: coming soon">
</p>

<sub>Option B</sub>

<p align="center">
  <b>Paper</b> <a href="documents/wine_cellar.pdf">PDF</a> · <a href="documents/wine_cellar.tex">LaTeX</a>
  &nbsp;|&nbsp; <b><a href="https://youtu.be/ECNKfblYHmk">Demo video</a></b>
  &nbsp;|&nbsp; <b><a href="https://omnicave.vercel.app">Live demo</a></b>
  &nbsp;|&nbsp; <b>Blog</b> <a href="https://github.com/enkhbold0519/omnicave/wiki/Project-Overview-KO">Project (KO)</a> · <a href="https://github.com/enkhbold0519/omnicave/wiki/AI-Part-KO">AI (KO)</a> · <a href="https://github.com/enkhbold0519/omnicave/wiki/AI-Part-EN">AI (EN)</a>
  &nbsp;|&nbsp; <b>Slides</b> <i>coming soon</i>
</p>

<sub>Option C</sub>

| Paper | Demo video | Live demo | Blog | Slides |
|:---:|:---:|:---:|:---:|:---:|
| [PDF](documents/wine_cellar.pdf) · [LaTeX](documents/wine_cellar.tex) | [YouTube](https://youtu.be/ECNKfblYHmk) | [omnicave.vercel.app](https://omnicave.vercel.app) | [Project (KO)](https://github.com/enkhbold0519/omnicave/wiki/Project-Overview-KO) · [AI (KO)](https://github.com/enkhbold0519/omnicave/wiki/AI-Part-KO) · [AI (EN)](https://github.com/enkhbold0519/omnicave/wiki/AI-Part-EN) | *coming soon* |

## Overview

Premium wine cellars today are passive appliances: they hold temperature and humidity, but the owner still tracks
every bottle by hand, in a notebook or a separate app that never matches what is physically inside. OmniCave turns
the cellar into an actively managed collection. The glass door becomes a transparent OLED display that shows exactly
what is stored and where, and the cellar keeps its own inventory up to date.

OmniCave is built for collectors in their 40s to 60s who own large, valuable collections. Today they handle cold
bottles while typing into a small phone screen, and every bottle they move has to be entered by hand, so the records
drift from what is really on the racks and many give up on tracking altogether.

The system rests on four ideas:

- **The cellar knows its contents.** Each bottle's label is read once when it goes in, the system suggests a free
  spot, and every position is tracked in centimetres, including bottles stacked freely without fixed slots.
  Successive cellar scans are turned into new, moved, removed and hidden bottles.
- **AI sommeliers in the cloud.** Four fictional AI sommeliers, each judging wine like a different kind of critic,
  debate a wine live on the door. They share one base language model with a separate LoRA adapter per sommelier,
  served in the cloud, so the cellar's own computer stays small, cool and cheap.
- **Advice that comes to you.** The cellar tells the owner when each bottle is ready to drink, writes a daily news
  briefing tied to their bottles and suggests wines for a meal. The AI states facts only from evidence retrieved
  for that wine: drinking and briefing notes are checked against it before they are shown, and the sommeliers were
  trained only on answers that passed the same kind of check.
- **One account, every screen.** The door display, the Android app and the iOS app share one cloud backend and stay
  in sync live, across several cellars under one account.

## Links

| Resource | Link |
|---|---|
| Paper | [PDF](documents/wine_cellar.pdf) · [LaTeX source](documents/wine_cellar.tex) |
| Presentation slides | *coming soon* |
| Blog | [Project (KO)](https://github.com/enkhbold0519/omnicave/wiki/Project-Overview-KO) · [AI (KO)](https://github.com/enkhbold0519/omnicave/wiki/AI-Part-KO) · [AI (EN)](https://github.com/enkhbold0519/omnicave/wiki/AI-Part-EN) |
| Demo video | [YouTube](https://youtu.be/ECNKfblYHmk) |
| Live demo | [omnicave.vercel.app](https://omnicave.vercel.app) |

## Demo Video

[![Watch the OmniCave demo video](documents/images/demo-video.jpg)](https://youtu.be/ECNKfblYHmk)

A two-minute tour of OmniCave (click to watch on YouTube). All footage is recorded from the running apps: the door
display, live sync with the Android app, and the AI sommeliers answering on the deployed LoRA models.

<sub>Music: "Fashion Calm Technology" by Infraction ([source](https://youtu.be/Fga-yAFZBns)).</sub>

## Key Features

- **AI sommelier debate:** four fictional sommeliers (Victor, Livia, Marcus and Jordan), each a LoRA adapter on one
  shared Qwen2.5-7B model served by vLLM, debate a bottle with evidence retrieved for that wine, streamed word by word. On
  unseen wines they stay in character in 98–100% of answers, against 0–28% for the base model.
- **Label recognition:** photograph a bottle; Amazon Rekognition reads the text, the same Qwen model turns it into
  wine fields (fixing OCR slips, never inventing a vintage), the backend matches it to a wine and suggests a free spot,
  and the owner confirms. Wines outside the catalog keep the fields the model read.
- **Drinking windows:** wines without a known window get one from an aging table built from review data covering
  13,561 wines, 2,841 with both window endpoints (status match 87.5%, against 69.2% for a fixed rule).
- **Bottles mapped in centimetres:** free stacking with gravity, a to-scale door view and a 3D view. Scan
  reconciliation turns successive scans into new, moved, removed and hidden bottles.
- **Climate monitoring:** temperature and humidity per zone, with history and alerts, from the paired appliance
  (simulated readings when no appliance is connected).
- **Daily briefing and collection value:** wine news ranked against the owner's bottles, with a short AI note that
  links today's stories to those bottles and cites each one, plus bottles ready to drink and market value over time.
  Prices come from WineAPI.io where available, otherwise a labelled estimate.
- **One account, every screen:** the door display, the Android app and the iOS app stay in sync live over WebSocket,
  across several cellars, with offline caching.
- **Privacy by design:** 19+ age check, PIPA consents, and data export and account deletion.

## Architecture

<img src="documents/images/architecture-light.png" alt="OmniCave architecture" width="100%">

## Try OmniCave

1. Open the live demo linked above, create an account, and sign in. The app creates a sample cellar with bottles.
2. Open **Inventory**, search for a wine, and select it. In its details, choose **Find** to highlight the bottle. Switch between **Door** and **3D** to see its position.
3. Open **Sommelier** to start a tasting, or **Briefing** to see news and drinking windows for the cellar.

The prototype uses simulated in-cellar scans and climate readings. AI features use fallback responses when the GPU service is unavailable.

For a local browser demo, start the [backend](backend/README.md) with its default mock providers, then start the [door display](webos/README.md).
See the [Android setup](mobile/Kotlin/README.md) and [iOS setup](mobile/ios/how-to-run-ios-app.md) for native clients.

## Tech Stack

| Layer | Technologies |
|---|---|
| Door display | React 19, TypeScript, Vite, webOS; |
| Mobile | Kotlin, Jetpack Compose (Android); SwiftUI (iOS) |
| Backend | Python 3.12, FastAPI, WebSocket (live sync)|
| Database | PostgreSQL 17 on Amazon RDS; SQLite for development |
| AI sommeliers | Qwen2.5-7B-Instruct with one LoRA adapter per sommelier, served by vLLM on RunPod, behind our RAG gateway |
| Vision and data | Amazon Rekognition (label text), WineAPI.io (market prices) |
| Infrastructure | Amazon EC2, Docker Compose, Caddy (HTTPS), GitHub Actions (CI) |

## Testing

The [GitHub Actions workflow](.github/workflows/ci.yml) runs six jobs on pull requests, pushes to `main` or `tests-ci`,
and manual dispatch. The backend suite exercises the shared API routes over HTTP using the development server and a
temporary database, once on SQLite and once on PostgreSQL 17. The backend tests cover 84% of the backend's code lines.

| Component | Tests | What they cover | Runs in |
|---|---|---|---|
| Backend (pytest) | 66 | accounts, consents, inventory, geometry, scan reconciliation, label reading, devices, climate, AI, live sync, drinking windows, briefing, prices | CI (SQLite and PostgreSQL) |
| Door display (Vitest) | 18 | sommelier score badges, offline cache and write queue, logout clean-up, screen saver | CI, before every build |
| Android (JUnit) | 11 | JSON models | CI, after compiling the app |
| iOS (XCTest) | 30 | JSON models, offline mode, API client; one UI journey | CI on macOS (29); the UI journey on a Mac with the iOS Simulator |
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
├── documents/                 # paper, requirements coverage, diagrams
└── .github/workflows/         # CI
```

## Team

| Name | Organization | Email |
|---|---|---|
| Naomi K. Fossaberg | Department of Computer Science, IT University of Copenhagen | nafo@itu.dk |
| Enkhbold Myagmarjav | Department of Information Systems, Hanyang University | enkheeboldu@hanyang.ac.kr |
| Chiang Jun Han | Department of Electrical and Electronic Engineering, Nanyang Technological University | jchiang009@e.ntu.edu.sg |
| Sungbin Bae | Department of Mathematics, Hanyang University | charliepro@hanyang.ac.kr |
