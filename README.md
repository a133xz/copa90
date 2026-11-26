# COPA90 Ingest Tool

A dedicated media ingestion and backup application built for the COPA90 production team.

## Why This Project Exists

Video production generates large amounts of footage across multiple cameras, shoot days and recording sessions. Managing that footage reliably is critical, particularly when working with tight production schedules, multiple camera operators and limited time between shoots.

Traditionally, offloading media involves manually creating folders, naming card dumps, tracking roll numbers and making sure footage is backed up correctly. This introduces unnecessary friction and creates opportunities for human error.

The COPA90 Ingest Tool exists to make this process consistent, organised and reliable.

It provides a centralised workflow for offloading camera media, automatically managing folder structures and maintaining sequential card numbering across an entire production.

The goal is simple:

**Spend less time managing media and more time creating it, without compromising the safety or organisation of production footage.**

## Core Principles

- **Never lose footage:** Provide a reliable offloading and backup workflow that prioritises data integrity.
- **Never overwrite a previous dump:** Every card ingestion receives its own unique folder, even when the same physical memory card is reused.
- **Consistent organisation:** Automatically generate a predictable folder structure across all shoot days and cameras.
- **Reduce human error:** Remove repetitive manual tasks such as folder creation, naming and roll-number tracking.
- **Production-ready workflow:** Make media management fast and straightforward for anyone on the production team.

## Features

- **Automated Ingestion:** Offload camera media with a single click.
- **Sequential Card Numbering:** Automatically calculates the next available card number across the production.
- **Camera Organisation:** Separates footage into camera-specific directories.
- **Drive Backups:** Integrated drive-to-drive mirroring for redundant copies of production media.
- **Data Integrity:** Uses robust rsync-based transfer logic to support reliable file transfers.
- **Creative-Friendly UI:** A high-contrast dark interface inspired by IBM Carbon design principles.
- **Native macOS Application:** Built with Tauri for a lightweight desktop experience.

## Media Organisation & Naming Convention

A fundamental part of the COPA90 workflow is maintaining a consistent folder structure.

The application automatically creates the required directories during ingestion, ensuring every media dump has a predictable location.

### Folder Structure

```
DESTINATION DRIVE/
├── DAY_01/
│   ├── A_CAM/
│   │   ├── CARD_01/
│   │   ├── CARD_02/
│   │   └── CARD_03/
│   │
│   └── B_CAM/
│       ├── CARD_01/
│       └── CARD_02/
│
└── DAY_02/
    ├── A_CAM/
    │   └── CARD_04/
    │
    └── B_CAM/
        └── CARD_05/
```

### Sequential Card Numbering

**Card numbering represents an ingestion session, not a physical memory card.**

This distinction is important to how the COPA90 production workflow operates.

During a shoot, physical SD or CFexpress cards may be offloaded, formatted and reused multiple times throughout the day.

Every time a card is ingested, it must receive a new sequential folder number. Previously created folders must never be overwritten or reused, even if the same physical card is being used again.

For example:

**Morning shoot**

```
DAY_01/
├── CARD_01/
└── CARD_02/
```

After offloading, the physical cards are formatted and reused for an evening shoot.

**Evening shoot**

```
DAY_01/
├── CARD_01/
├── CARD_02/
├── CARD_03/
└── CARD_04/
```

The application automatically identifies the next available number and continues the sequence.

This ensures:

- Every ingestion session has a unique destination.
- Previously offloaded footage is never intentionally overwritten through folder reuse.
- Reused physical cards are treated as new ingestion sessions.
- The production team can easily identify and trace individual media dumps.

### Global Sequential Numbering

Card numbers continue sequentially across all shoot days rather than resetting to CARD_01 each morning.

For example:

```
graph TD
    Root["Production Drive"]
    Root --> D1["DAY_01"]
    Root --> D2["DAY_02"]

    D1 --> A1["A_CAM"]
    D2 --> A2["A_CAM"]

    A1 --> C1["CARD_01"]
    A1 --> C2["CARD_02"]
    A2 --> C3["CARD_03"]
```

This creates a consistent production-wide numbering system, making it easier to track media across multiple days of filming.

## Backup Workflow

Media safety is a priority.

In addition to ingesting footage from camera cards, the application provides drive-to-drive backup functionality.

This allows production media to be mirrored onto a secondary drive, providing an additional copy of the footage.

The intention is to reduce the risk of data loss and simplify the process of creating redundant production backups.

## Tech Stack

- **Desktop Framework:** [Tauri v2](https://tauri.app/)
- **Frontend:** [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Styling:** Vanilla CSS
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **Transfer Logic:** Custom Bash scripts using rsync (`ingest.sh`, `backup.sh`)

## Installation

### Requirements

- macOS
- Node.js and npm
- Rust toolchain (required by Tauri)

### Setup

1. Clone the repository:

```
git clone https://github.com/a133xz/copa90.git
cd copa90
```

2. Install dependencies:

```
npm install
```

3. Run in development mode:

```
npm run tauri dev
```

## Building for Production

To build the native macOS application:

```
npm run tauri build
```

The resulting application bundle can be found in the Tauri build output directory.

Code signing and notarisation may be required before distributing the application to other Macs.

## Future Development

The long-term vision is to evolve the application into a comprehensive production media management dashboard.

Potential additions include:

- Real-time ingestion queue monitoring.
- Multi-drive status and backup monitoring.
- Transfer progress and verification reporting.
- Improved media integrity checks.
- Production-wide card and roll tracking.
- Clear visibility of completed, failed and pending transfers.

### UI Direction

\<img src="./public/mockup.png" width="500" alt="COPA90 UI Proposal" />

---

**Built for the COPA90 Production Team.**

Designed to make production media management simpler, safer and more consistent.

## License

This project is licensed under the [MIT License](./LICENSE).

Copyright (c) Antonio R
