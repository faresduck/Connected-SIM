# Connected: Multilingual SIM Support for Visitors

Hackathon project, Track 2.3 (SIM support for visitors to Saudi Arabia).

## The idea
- Help for tourists and Umrah/Hajj pilgrims who use a Saudi SIM.
- **Group leader app:** the leader sees every member's SIM (connected, low data, needs help), gets alerts, and adds data in one tap for one person or the whole group.
- **Voice help on WhatsApp:** visitors send a voice note in their own language (Urdu, Hausa, Malay, Bengali, Turkish...). The AI transcribes it, checks the line (SIM active, phone supports eSIM, data balance), fixes it, and replies in the same language.
- **One tracking number:** every problem gets one case ID (e.g. CN-4821) showing who owns it right now: the app, the seller or the telecom provider.
- Works with STC, Mobily and Zain, and alongside apps visitors already use, like Nusuk.

## What's unique
- Built for groups, not single people (no existing group-leader view of a group's SIMs that we found).
- The group leader is the first helper: on site and speaks the language.
- Voice first, any language: for older or low-literacy pilgrims.
- One case number across companies.
- Built around Umrah/Hajj peaks and Vision 2030's visitor goals.
- Note: getting a SIM before landing already exists (Nusuk, official eSIM via Absher), so don't pitch that as new.

## Brand
- Name: Connected
- Logo: a math union symbol (∪), left half dark blue, right half light blue, with a split map pin inside. Source: `logo.svg`
- Colors: primary blue `#1747A6`, light blue `#5BC0F0`, ink `#0B1F3A`, background `#EEF2F8`, warning amber `#D08A1E`, error red `#B5462F`
- Fonts: Inter Display (headings), Inter (body)

## Files
- `Connected-poster.pdf`: A3 poster
- `connected.html`: poster source (HTML/CSS), includes the two phone mockups (leader app + WhatsApp-style chat)
- `logo.svg`, `Connected-icon.png`, `Connected-logo.png`: logo files

## Demo screens to build
1. Group leader dashboard (stats, alert card, member list with language + data bar, "Top up whole group")
2. WhatsApp-style chat: voice note in Urdu, line-check card, case ID, reply in Urdu with English
3. Case tracking page showing who owns the issue

## Interactive demo (`demo/index.html`)
One HTML file. Top switch: Visitor / Group leader / Both. Both phones share one live state.
- Visitor: language pick -> join group with code -> AI smart plan picker (free text or voice, any language) -> eSIM activation -> home (data left, AI tip, demo controls) -> AI support chat with tools (check_line, add_data, open_case).
- Leader: phone + SMS code sign in -> AI daily brief -> stats, AI forecasts, approve requests, auto top-up switch, members -> Cases tab with AI summaries and owner tracker.
- Side panel logs every AI step and tool call.
- Live AI uses the claude.ai artifact runtime (`claude.use("sample" | "dictation" | "tts")`). Opened as a plain file it falls back to scripted answers. In a real build, replace those calls with your own LLM, speech-to-text and text-to-speech APIs.
