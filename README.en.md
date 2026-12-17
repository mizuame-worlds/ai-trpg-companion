# AI TRPG Companion — Design Specification

[日本語版](README.md)

Published by: 水;雨 (mizuame-worlds)

This is the design document for a record-keeping and refereeing tool for playing tabletop RPGs with an AI as the GM (game master).

> **This is not a distribution of a finished app.** It is published so that you can hand this design document to an AI that can build apps and have it rebuilt in your own environment.
>
> Building and verification have been done with **Muse** (Meta's personal AI agent). In December 2026, a minimal rebuild from this design document was also confirmed working in **ChatGPT** (the intended approach is to start minimal and add features as they become necessary).
>
> This is not run as a large-scale service. The purpose is to share the design thinking behind a tool the author actually plays with, for anyone who is interested.

## Concept

"The AI is the GM (the storyteller); the tool is the referee and the record-keeper."

An AI GM has three weaknesses:

1. **State cannot be checked** — over a long session it forgets and contradicts itself. HP and inventory get buried in the chat log.
2. **Dice rolls have no transparency** — when the AI merely narrates a roll, the outcome is decided by the wording of the generated text, and the tension dies.
3. **Session logs are a chore to handle** — records are scattered across chats, and both handovers and replay write-ups become manual work.

This tool solves 1 and 3 with "a per-campaign ledger and log accumulation," and 2 with "dice driven by random processing independent of text generation, with a public log."

## Sample screens

The images below are mock-ups. They differ from the actual screens, and all data shown is fictional.

![Sample screen: party dashboard and dice log](dashboard.WEBP)

![Sample screen: session log export](image.webp)

## Premises

- The GM is always an external AI. All humans are players.
- Works solo, or with friends gathered around one screen. No online sync or accounts needed.
- A web app that needs no installation. Data is stored server-side, so the same campaign can be opened from a different device.
- No API integration. Exchange with the AI is done by copy-and-paste.

### The Companion's runtime and the GM AI are separate

The tool itself is a web app running inside an environment that can build and run apps (in the author's case, Muse).
The AI playing the GM is separate from that: ChatGPT, Claude, Gemini — any AI you can hold a conversation with will do.
Because exchange between the tool and the GM AI is copy-and-paste, you can switch GM AIs mid-campaign and the campaign record carries over as-is.

## Features

### Campaign management
- All data (PCs, logs, ledger) is completely separated per campaign. Any number of campaigns in different systems can run in parallel.
- Campaign info can record the synopsis, unresolved plot threads, rights notation, the first AI used, and the sources used (rulebooks, etc.).

### PC sheets and party dashboard
- A display where every PC's state is visible at a glance: name, HP and other resource bars, status conditions.
- Resources are freely defined as "name + current / maximum" (a system-agnostic generic core).
- Character images (portraits, sheet images) can be registered per PC.
- Big-screen mode: state and the latest dice results shown large, for putting on a TV so everyone can see.

### Dice and checks
- d4–d100, with number of dice and modifiers.
- Dice outcomes are decided by random processing independent of the AI's text generation. The GM AI cannot manipulate the result.
- Results remain in a public log everyone can see (structurally removing AI favouritism).
- A check result can be copied as a sentence ready to hand to the AI.

### Playing-card deck (for card-based resolution systems)
- For systems that resolve checks with playing cards — such as Tokyo N◎VA or Terra the Gunslinger — the deck lives on the tool side. Shuffling is random processing independent of the AI's text generation; the AI never merely narrates a draw (the same principle as the dice).
- Deck state is stored server-side per campaign: the draw pile (only the count is public, contents hidden), the discard pile, and each PC's and the GM's hand.
- Dealing at act start, playing from hand, flipping from the deck — all operations happen in the tool and are recorded in a public card log. Hands can be hidden.
- Presets per system. Examples:
  - **N◎VA style**: 4-card hands, immediate refill after playing. Flipping a face card is automatically flagged as a fumble, an Ace as a critical success. A joker can be declared as any card.
  - **Terra style**: 5-card hands, refilled to 5 only after resolution (or when the hand hits 0). The red and black jokers never enter the deck; they are calamity tokens held by the DL (GM), with assignment, recovery, and declarations recorded in the log. Card values (Ace = 20, face cards = 10) are displayed.
- When the deck runs out, the discard pile is shuffled back in. Deck state and the card log are included in the JSON backup.

### Session-start brief
- At the start, formats "synopsis so far + current full state + unresolved threads" into a short brief.
- Paste it to the GM AI at the top of the session to resume without the AI misremembering.

### Session logs and replay export
- Chat logs with the AI GM can be pasted in and accumulated per session.
- Two export formats, selectable and saved per session (which one is better varies by episode; for example, a roughly 6,700-character session splits awkwardly, so that session alone can be set to bulk). Sessions without an individual setting follow the per-campaign default:
  - **Article split**: divided into article units (episode N) of roughly 5,000 characters, for posting replays. Breaks align with speech and paragraph boundaries.
  - **Bulk**: the full session text without splitting, for pasting into Obsidian and the like.
- The choice applies to preview, copy, numbering, and Markdown export, and is preserved in JSON backups.
- Replay titles follow the form "AI TRPG『(system name)』リプレイ (N)" (AI TRPG "(system name)" Replay (N)).
- A standard "replay note" is added automatically, once, at the head of the export. The default text reads: "To preserve the live feel of the session with the AI, this replay reproduces the exchanges from the time as faithfully as possible. The AI's rules interpretations and explanations may contain errors." It is editable per campaign (clearing it removes the note), and per-session overrides are possible.
- Rights notation and provenance (AI used, sources used) are appended automatically on export. Per-session overrides are possible.
- Markdown bulk export, article preview, and copy are supported.

### Backup
- Campaign export/import (JSON), including all metadata.

## Data storage and separation

- Data is stored server-side. Browser localStorage can disappear depending on the environment, so records that must not be lost live on the server.
- Each user's data is stored only within that user's own environment (account) and is not shared with other users. When rebuilding, keep data separated per user, accessible only to the user themselves.
- Data is also separated per campaign, so campaigns never mix.
- JSON export lets you take all of your data out at any time.

## How it connects to the AI

- Copy-and-paste operation: the tool formats prompts (the start brief, check results) and the user pastes them into the AI chat.
- After a session, the chat log is pasted into the tool for accumulation.
- No direct API integration. Not being tied to a specific AI is what makes switching and parallel use possible.

## How to build it

Hand this document to an AI that can build apps (such as Muse) and ask:

> Please build a web app called "AI TRPG Companion" from this specification. Store data on the server, separated per campaign.

Start with the minimum configuration (campaign management, PC sheets, dice + public log, start brief, log accumulation + Markdown export), play one actual session, and then add what is missing. That is the recommended path.

## The core of the design

- **The tool is the canonical record; the AI and the thread are replaceable** — because the record lives on the tool side, the campaign continues even if you change the GM AI or split conversation threads.
- **Checks are random processing independent of text generation, and results are public** — separating GM discretion from dice outcomes.
- **Provenance is kept** — which AI and which sources were used to play is part of the record.

## License

This design document is published under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.
With attribution (水;雨 (mizuame-worlds)), you may freely use, modify, and redistribute it.
