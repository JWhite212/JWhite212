<div align="center">

# Jamie White

### Software & Solutions Engineer · Contact centre and voice AI · Full-stack · Native macOS

*I build software that stays maintainable after the first release: contact centre solutions by day, and well-tested web, desktop and embedded projects outside of it.*

[![Portfolio](https://img.shields.io/badge/Portfolio-1A1A1A?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio.jamiewhite.site/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jamie--white/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Jamiecs@live.co.uk)

</div>

---

## About

I'm a Software & Solutions Engineer at **QVCCS**, where I design and deliver contact centre solutions on **Genesys Cloud CX**: Architect call flows, data actions, voice AI agents, and the backend integrations that connect them to client systems.

Outside client work I build and ship my own products, usually in a stack I want to understand properly. The ones below share a shape: a real user-facing product, a test suite I trust, and architecture decisions I can still justify.

I hold an **MSc in Advanced Computer Science (Distinction)** and a **BSc (Hons) in Computer Science** from the **University of Kent**.

> Open to conversations about software engineering roles where I can take more ownership of production systems.

---

## Featured projects

### [SignalLadder](https://github.com/JWhite212/SignalLadder) · native macOS, Swift

**Hear the one alert that matters.** A menu-bar app for people on call. It reads notification banners through the Accessibility API, checks each against your rules, and sounds or speaks only for the ones that match. Unacknowledged alerts escalate through a ladder of tiers, ending in a Shortcut that can reach your phone.

- Shipped as a **signed and notarised release (v1.3.0)**, installable with Homebrew
- Self-checking capture: the app sends itself a test banner on a timer and reports when it can no longer read
- Makes no network connection of its own; privacy model documented
- Over 3,500 tests, with CI on every change

`Swift 6` `SwiftUI` `AppKit` `Accessibility API` `AVFoundation`

[Repository](https://github.com/JWhite212/SignalLadder) · [Latest release](https://github.com/JWhite212/SignalLadder/releases/latest)

---

### [MedTracker](https://github.com/JWhite212/medication-tracker) · full-stack web, SvelteKit

**Fast dose logging with honest adherence analytics.** A server-first SvelteKit 5 app on Postgres with one-tap logging, live time-since counters, refill forecasting, reminders by push and email, and a clinician-ready PDF export.

- Timezone-correct throughout: one wall-clock resolver handles DST gaps and overlaps, tested against the awkward zones (Lord Howe, Chatham, Godthab)
- Concurrency-safe stock and dose writes with explicit lock ordering, tested against a real Postgres engine (PGlite)
- Security work treated as part of delivery: 2FA, rate-limit policy table, audited preference writes, re-authentication on destructive actions
- Several thousand unit and database tests, plus Playwright journeys with accessibility checks

`SvelteKit 5` `TypeScript` `PostgreSQL` `Drizzle ORM` `Vitest` `Playwright` `Vercel`

[Repository](https://github.com/JWhite212/medication-tracker) · [Live demo](https://medication-tracker.jamiewhite.site/) · [Case study](https://github.com/JWhite212/medication-tracker/blob/main/docs/case-study.md)

---

### [Context Recall](https://github.com/JWhite212/context-recall) · local-first desktop AI, Python and Tauri

**A meeting assistant that never leaves your Mac.** Detects Teams calls, captures system and microphone audio on separate streams, transcribes on-device with MLX Whisper, and produces structured notes with decisions and action items through Ollama or Claude.

- Python daemon with an embedded FastAPI server, wrapped in a Tauri 2 and React desktop app with live streaming transcript
- Speaker diarisation and voice recognition, full-text and semantic search (SQLite FTS5 and sqlite-vec)
- Post-meeting rules engine, custom LLM insights, Obsidian and Notion export
- Developer ID signing and notarisation pipeline; around 1,400 Python tests

`Python` `FastAPI` `MLX Whisper` `Tauri 2` `React` `TypeScript` `SQLite`

[Repository](https://github.com/JWhite212/context-recall)

---

### Snackless · mobile, Flutter

**A 30-day audio coaching programme, in beta on TestFlight and Google Play.** Day-gated content, resumable background playback and offline-first daily tracking behind a subscription boundary. Feature-first architecture with a pure-Dart domain layer and BLoC state.

`Flutter` `Dart` `BLoC` `Dio` `Hive` `Firebase`

[Case study](https://portfolio.jamiewhite.site/projects/snackless)

---

### More

| Project | What it is |
| --- | --- |
| [Portfolio-Website](https://github.com/JWhite212/Portfolio-Website) | Next.js 16 portfolio with long-form case studies for every project above. [Live site](https://portfolio.jamiewhite.site/) |
| [Automatic IoT Plant Watering System](https://github.com/JWhite212/Automatic-IOT-Plant-Watering-System) | ESP32 firmware with on-device ML classification and a PID loop holding soil moisture in a target band |

---

## Toolbox

**At work:** Genesys Cloud CX (Architect, data actions, routing), voice AI (ElevenLabs, Azure Speech, Deepgram), n8n, REST integrations, SIP telephony

**Languages:** TypeScript, Python, Swift, Dart, C++, SQL

**Web and mobile:** SvelteKit, Next.js, React, Flutter, Tailwind CSS, Tauri

**Data and platform:** PostgreSQL, SQLite, Drizzle ORM, Firebase, Vercel, GitHub Actions

**Embedded:** ESP32, PlatformIO, MQTT

---

## Currently

- Shipping **SignalLadder** releases: sturdier crash recovery for sounds and rules
- Tightening **MedTracker**'s analytics windows and dashboard customisation
- Building voice AI agents and Genesys Cloud integrations for contact centre clients

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JWhite212/JWhite212/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JWhite212/JWhite212/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/JWhite212/JWhite212/output/github-contribution-grid-snake.svg" />
</picture>

</div>
