# Testing and Benchmarks

WebTrack includes a strong testing and validation story to help prove the system’s correctness, reliability, and performance.

## Test suite

The project uses:
- Node’s built-in test runner,
- browser-based verification,
- and benchmark-style validation for critical behaviors.

## Core test categories

Examples from the project include:
- tracker state machine validation,
- service worker recovery validation,
- URL classification tests,
- week math and date boundary tests,
- aggregation tests,
- browser compatibility tests,
- diagnostics buffer tests,
- and UI verification.

## Benchmarking focus

The project explicitly validates:
- stopwatch accuracy,
- forced suspension recovery,
- and diagnostics overhead.

This helps demonstrate that the system is not just functional, but dependable under real-world conditions.

## Reliability claims

The repo highlights metrics such as:
- zero drift in stopwatch benchmarks,
- zero loss in forced suspension recovery scenarios,
- and bounded diagnostics buffer behavior.

These are meaningful proof points for users and contributors who care about correctness.

## Why testing matters here

A time-tracking tool is only as good as its accuracy. Testing gives confidence that:
- time is not inflated,
- session boundaries are correct,
- data is preserved across interruptions,
- and extension health remains observable.

## Related pages

- [Reliability and Recovery](Reliability-and-Recovery)
- [Project Evolution and Roadmap](Project-Evolution-and-Roadmap)
- [Architecture Overview](Architecture-Overview)