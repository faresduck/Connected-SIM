# Connected

**An AI support agent for operators.** Connected runs inside each operator's own app (STC, Mobily or Zain) and solves visitors' SIM problems by itself, in any language, 24/7, with a dashboard for group leaders. Built for visitors to Saudi Arabia: Umrah, Hajj, tourists, Expo 2030, World Cup 2034.

**How operators use it:** the agent ships as an SDK inside the operator's app, under the operator's brand, showing only that operator's plans. Group leaders use the Connected dashboard, sold to Umrah and Hajj companies through the operator. Cases reach the operator's support system already diagnosed, with an English summary. Revenue: a licence per active visitor SIM plus a share of group packages.

Connected is a working front-end prototype: one HTML file with live Claude AI (tool calling, voice in and out) and simulated telecom systems. The AI, the visitor and leader apps, and every screen work today. STC, Mobily and Zain systems, eSIM provisioning, payments and the backend are simulated with sample data, because they need operator partnerships.

- Live demo (live AI): https://claude.ai/artifact/XbfRJvC8HPG28CL4ZUyXMs
- Recording: `Connected-demo.mp4`
- Screenshots: `screenshots/`

## Run it

1. **Live AI:** open the live demo link in Claude. The AI log on the right says "Live AI is on".
2. **Offline:** open `demo/index.html` in Chrome, Edge or Safari. No install, no server, no build. AI answers are scripted; the log says "Offline demo".
3. Choose **Both** to see the visitor and leader phones side by side. Use **Inside the …** at the top to switch between the STC, Mobily and Zain app versions (names only, sample plans).
4. Press **Pitch mode** for the guided 8-step story, or click freely. **Restart demo** resets everything.

On a phone, the link opens the visitor app full screen; switch to **Group leader** at the top.

Things to try: the Assistant in any language ("my internet stopped"), **Try it at 3 AM**, **Leave Makkah**, the Family tab, Settings (dark mode, colour-blind modes, simple mode), **Change my plan**, and the **Operator console** tab on the right (what the operator's team sees: AI-solved share, calls avoided, revenue from AI actions, case queue).

## Files

| Path | What it is |
| --- | --- |
| `demo/index.html` | The full app: visitor phone, leader phone, AI log, pitch mode (~2,000 lines, no dependencies) |
| `brand/` | Logo (SVG, PNG) and app icon |
| `poster/` | Poster source (HTML) and PDF |
| `deck/Connected-presentation.pptx` | Pitch deck (Arabic, IBM Plex Sans Arabic) |
| `docs/IDEA.md` | Idea summary |
| `fonts/` | IBM Plex Sans Arabic + licence (SIL OFL) |
| `screenshots/` | 16 screenshots, 1400 × 900 |
| `Connected-demo.mp4` | Screen recording of pitch mode |

## Technology stack

| Layer | Prototype (built) | Production (planned) |
| --- | --- | --- |
| Languages | HTML5, CSS3, JavaScript (ES2022) | TypeScript, Python (ML) |
| Frontend | Vanilla JS, one state object `S` rendered to HTML | React Native or Flutter |
| Libraries | None; inline SVG for maps, charts, icons | Map SDK with offline tiles |
| AI | Claude via the claude.ai artifact runtime (tool calling, JSON) | Claude API (or ALLaM for Arabic) behind the backend |
| Voice | Artifact dictation + text to speech | Whisper-class STT + neural TTS |
| Database | None; in-memory state, settings in `localStorage` | PostgreSQL + Redis |
| Backend | None | Node.js or Python API, Firebase Cloud Messaging |
| Hosting | claude.ai artifact (static page) | Saudi cloud region (data residency) |
| External APIs | None called; telecom actions simulated | Operator BSS/billing, GSMA eSIM SM-DP+, CAMARA / Open Gateway, Absher, SMS/USSD |

## Architecture

```
Visitor app / Leader app  ──HTTPS──▶  Backend API  ──▶  Claude (assistant, plan picker, brief)
                                         │  │
                         PostgreSQL ◀────┘  └──▶  STC / Mobily / Zain APIs, eSIM SM-DP+,
                                                   Absher, CAMARA, SMS gateway, push
```

In the prototype the page calls Claude directly and runs the backend, database and operator parts as JavaScript in the browser. Each AI tool (for example `add_data_from_group`) is a local function today; in production the same tool name maps to a backend endpoint that calls the operator, so the AI layer does not change.

## AI

| AI part | Model | Output |
| --- | --- | --- |
| Support assistant | Claude with 12 tools | JSON `{reply, english}` |
| Smart plan picker (this operator's plans) | Claude (quick tier) | JSON `{plan_id, why, why_en, understood[]}` |
| Leader daily brief | Claude (quick tier) | 3 sentences |
| Data forecast | Rule-based (planned: time-series ML) | Hours until empty, top-up |
| Coverage alert | Rule-based on sample coverage | Alert + advice |
| Offline helper | Keyword rules on the phone (planned: on-device model) | SMS purchase, location, map, emergency numbers |

Tools: `check_line`, `add_data_from_group`, `buy_data`, `change_plan`, `reinstall_esim`, `transfer_esim`, `order_physical_sim`, `share_location`, `set_smart_topup`, `family_controls`, `update_settings`, `open_case`.

Flow: the app builds a prompt from live state (visitor, group, language, last 8 messages, family and settings, 3 AM mode) → Claude calls tools, each runs and returns a result → Claude answers in JSON → the app shows the reply and actions, logs each step, and can read it aloud. Without live AI every step falls back to scripted logic. Full prompts: search `liveAssistant`, `findPlan` and `Daily brief` in `demo/index.html`.

## Integrations

| Integration | Status |
| --- | --- |
| Claude AI, speech to text, text to speech | Working (live mode) |
| localStorage settings, phone dark mode / reduced motion / contrast | Working |
| Operator plans, prices, billing, top-ups, plan changes | Simulated (sample data) |
| eSIM install / reinstall / transfer | Simulated (planned: SM-DP+) |
| Identity and activation | Simulated (planned: Absher biometric, as CST allows for pilgrims) |
| Network location, SIM status | Simulated (planned: CAMARA / Open Gateway) |
| Coverage data | Simulated (planned: operator data, CST coverage maps) |
| Buy data by SMS, parental app blocking, push, payments, maps | Simulated |

## Feature status

| Feature | Status |
| --- | --- |
| Start screen: choose visitor or group leader | Works |
| Travel on your own, then join or create a group any time (own group gets a QR code) | Works |
| Works on real phones: full-screen app on small screens, desktop shows both phones | Works |
| Onboarding, QR join, leader approval / remove | Works (QR scan simulated) |
| Agent inside the operator app (STC / Mobily / Zain versions) | Works (operator names as text only; sample plans) |
| Smart plan picker with location and coverage | Works (sample coverage) |
| eSIM activation | Simulated |
| Change plan | Works (billing simulated) |
| Operator console (KPIs + case queue) | Works (sample data) |
| AI assistant, any language, voice, 24/7 mode | Works (account effects simulated) |
| Forecast + automatic top-up with undo | Works (rule-based) |
| Leader dashboard, AI brief, map with offline fallbacks, cases | Works (sample members) |
| Offline kit (map, help card, real emergency numbers 911 / 997 / 998 / 999 / 1966) | Works (SMS purchase simulated) |
| Coverage panel + leaving-city alert | Works (sample data) |
| Family sub-team: find child by phone number, child accepts or declines, parental controls | Works (blocking simulated) |
| Personal and accessibility settings | Works fully |
| Pitch mode | Works |
| Backend, accounts, database, real notifications | Not built |

## Data and security

Prototype: no real personal data. All people, numbers and places are invented. Only display settings are saved (localStorage). Chat and trip text are sent to Claude to generate replies and are not stored.

Production plan: SIM registration data verified through Absher by the operator (Connected keeps a reference only); usage and cases in an encrypted database in a Saudi region; location shared with the group leader only with consent and only during the trip; children's rules visible to the parent only after the child accepts, never message content; AI provider under a no-training agreement; TLS + encryption at rest, role-based access, audit log of every AI action; compliance with PDPL and CST rules.
