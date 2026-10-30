# How Tracking Works

WebTrack’s core design is based on tracking actual active time rather than simply counting open tabs. This creates a stronger, more meaningful view of user attention.

## Core tracking principle

The extension only records time when the user is:
- actively using Chrome,
- focused on a valid tab,
- not idle,
- and the browser window is in the active state.

This is different from passive monitoring, which might count time while a page is open in the background.

## Event-based tracking

Rather than relying on a continuously running timer, the system uses event-driven updates. It observes browser state transitions such as:
- tab activation,
- tab changes,
- window focus changes,
- idle state changes,
- and tab removal.

This means the application only records the timing of real activity transitions and sums them into meaningful usage windows.

## Idle awareness

When the system detects that the user is idle or away from the keyboard and mouse, tracking pauses automatically. This prevents inflated usage data when a user is away from their computer.

## Active session logic

The extension tracks session state such as:
- current tab,
- active state,
- start time,
- accumulated duration,
- and segment data.

These sessions are continuously updated and checkpointed so that browser lifecycle interruptions do not fully destroy the tracking state.

## Service worker recovery

A Chrome extension may suspend the background service worker in certain circumstances. WebTrack is designed to survive this by persisting key tracking state to browser storage and restoring it when the service worker wakes up again.

This is a major reliability improvement because it prevents data loss during browser restarts or service worker pauses.

## Midnight splitting

If a session spans midnight, it is split across days so that each date reflects the exact time attributable to it. This ensures daily usage totals remain precise.

## Storage model

The project stores:
- daily usage summaries,
- session state,
- settings,
- diagnostic information,
- and inactivity metadata.

It keeps the data local to the browser.

---

## In short

WebTrack does not attempt to measure “everything that happened online.” It focuses on:
- when the user was actually active,
- what active tab they were using,
- how long they spent on it,
- and how that activity aggregates into daily and weekly patterns.

## Related pages

- [Architecture Overview](Architecture-Overview)
- [Reliability and Recovery](Reliability-and-Recovery)
- [Dashboard and Insights](Dashboard-and-Insights)