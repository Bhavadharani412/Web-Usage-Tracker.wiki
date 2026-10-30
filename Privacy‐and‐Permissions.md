# Privacy and Permissions

WebTrack is designed as a privacy-first local browser tool. It does not rely on external analytics, cloud sync, or account-based tracking.

## Privacy-first design principles

The project intentionally stores only the data necessary to provide useful local insights. This includes:
- active time totals,
- category-level website data,
- daily and weekly aggregation,
- diagnostics that are stripped of personal content,
- and user-configurable cleanup metadata.

The extension does not store:
- raw browsing URLs,
- page titles,
- full content,
- or personal content from web pages.

## Required permissions

WebTrack requests only the Chrome permissions needed for its functionality.

### `tabs`
Used to read active tab information and support tab lifecycle tracking.

### `storage`
Used to persist:
- settings,
- daily summaries,
- session checkpoints,
- and diagnostic information.

### `idle`
Used to detect when the system is idle so that usage pauses when the user is away.

### `alarms`
Used to schedule periodic flushes and maintenance actions.

## Local-only data model

WebTrack emphasizes:
- browser-local storage,
- no remote infrastructure,
- no centralized analytics pipeline,
- and no account-based data collection.

This makes the project more transparent and easier to trust.

## Diagnostic privacy

The repo includes health diagnostics and observability tools, but those diagnostics intentionally avoid capturing:
- URLs,
- domains,
- page titles,
- content,
- or any personal browsing context.

This ensures the project remains privacy-conscious even while providing robustness and reliability metrics.

## Why this matters

Many browser tools trade user trust for convenience. WebTrack’s approach is different: the extension is built to help the user understand their behavior without turning the browser into a surveillance platform.

## Related pages

- [Getting Started](Getting-Started)
- [How Tracking Works](How-Tracking-Works)
- [Testing and Benchmarks](Testing-and-Benchmarks)