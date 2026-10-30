# Reliability and Recovery

WebTrack is engineered with reliability in mind. It must continue to work even when the browser or service worker is interrupted.

## Key reliability challenges

Chrome extensions can experience:
- background service worker suspension,
- browser restarts,
- interruptions during tab activity,
- and edge cases around midnight session boundaries.

The project addresses these with robust tracking and persistence patterns.

## Session state checkpointing

WebTrack persists active session state such as:
- tab ID,
- start time,
- accumulated seconds,
- and segment data.

This checkpointing helps recover from partial interruptions without losing the active session.

## Service worker recovery

When the service worker wakes up again, it reads the saved session state and reconstructs the in-flight user activity. This makes the extension resilient to background suspension.

## Midnight session splitting

Sessions that cross a day boundary are split into separate daily segments. This ensures the project reports accurate per-day totals and avoids misattributing activity to the wrong date.

## Diagnostics and observability

The project includes a diagnostics layer that tracks:
- recovery success,
- storage write latency,
- runtime errors,
- and rolling event history.

This improves maintainability and helps validate extension reliability under stress.

## Why reliability matters

For an extension like this, correctness is more important than raw feature count. If timing data is wrong, the tool becomes untrustworthy. WebTrack’s reliability features help ensure that time tracking remains accurate even under system churn.

## Related pages

- [How Tracking Works](How-Tracking-Works)
- [Architecture Overview](Architecture-Overview)
- [Testing and Benchmarks](Testing-and-Benchmarks)