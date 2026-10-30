# Architecture Overview

WebTrack is organized as a Manifest V3 Chrome extension with a small set of specialized subsystems.

## High-level structure

The project is split into several layers:

### 1. Browser event layer
This layer listens to Chrome events such as:
- tab activation,
- tab updates,
- tab removal,
- window focus changes,
- idle state changes,
- and alarm triggers.

### 2. Background service worker layer
The background logic handles:
- session lifecycle,
- data aggregation,
- inactivity checks,
- storage updates,
- and system coordination.

Core components include:
- `service-worker.js`
- `tracker.js`
- `tab-manager.js`
- `idle-manager.js`
- `aggregation.js`

### 3. Classification layer
The classification framework normalizes URLs and assigns logical categories to them:
- site rules,
- domain normalization,
- and page-type matching.

This allows the system to group related pages into meaningful site categories.

### 4. Storage layer
The extension stores data in browser storage for:
- daily metrics,
- session checkpoints,
- settings,
- and diagnostics.

This is designed to be local, resilient, and privacy-aware.

### 5. UI layer
The project exposes user-visible surfaces:
- popup for daily summaries,
- dashboard for longer-range views,
- cleanup UI for reviewing inactive tabs,
- and settings/diagnostics views.

---

## Main subsystem responsibilities

### Tracking subsystem
Responsible for:
- observing active usage,
- dividing usage into segments,
- tracking state transitions,
- and persisting checkpointed data.

### Tab manager
Responsible for:
- tab lifecycle monitoring,
- activity and inactivity detection,
- and tab cleanliness heuristics.

### Clustering and classifier
Responsible for:
- URL parsing,
- domain normalization,
- site matching,
- category assignment,
- and grouping multiple URLs into a single logical site.

### Aggregation system
Responsible for:
- daily summarization,
- weekly rollups,
- and report generation.

### Diagnostics system
Responsible for:
- service worker health tracking,
- storage latency monitoring,
- error logging,
- and reliability observability.

---

## Why this architecture works

The design keeps responsibilities separated:
- browser events are captured at the edge,
- tracking logic interprets them,
- clustering classifies and groups domains,
- storage persists state securely,
- and UI layers read the results for user review.

This keeps the extension maintainable while supporting reliability features such as session recovery and local diagnostics.

## Related pages

- [How Tracking Works](How-Tracking-Works)
- [Website Classification](Website-Classification)
- [Reliability and Recovery](Reliability-and-Recovery)
- [Testing and Benchmarks](Testing-and-Benchmarks)