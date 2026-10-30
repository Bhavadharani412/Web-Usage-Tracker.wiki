# WebTrack

WebTrack is a privacy-first Chrome extension designed to help users understand their actual web activity, identify patterns in how they browse, and reduce tab overload without sacrificing control.

The project tracks active browser usage, groups related websites into meaningful categories, provides daily and weekly summaries, and suggests tabs that may no longer be useful. Everything is stored locally in the browser, and the extension does not depend on a remote server or account system.

## Why this project exists

Many tools track “open tabs” or raw browsing history, but that is not the same as real attention. WebTrack focuses on the time you actually spend actively using the browser and the websites that matter most to you.

This makes it useful for:
- understanding daily attention patterns,
- recognizing how time is distributed across websites,
- reducing browser clutter,
- reviewing tab behavior over time,
- gaining privacy-preserving insight into personal digital habits.

## Core capabilities

### Active usage tracking
WebTrack measures real active time only when:
- Chrome is focused,
- the tab is active,
- the machine is not idle,
- and user activity is ongoing.

This creates a more accurate picture of usage than passive tab-open tracking.

### Site grouping and classification
URLs are normalized and grouped by site or category. Examples include:
- GitHub
- YouTube
- Google services
- Stack Overflow
- LeetCode
- Reddit
- and many more

This helps users understand browsing behavior at a higher level instead of being overwhelmed by dozens of individual URLs.

### Tab cleanup suggestions
The extension identifies tabs that have not been used recently and presents them as cleanup candidates. It never auto-closes tabs; instead, it suggests review and gives the user full control.

### Daily and weekly reporting
WebTrack aggregates usage into:
- today’s active time,
- weekly totals,
- top websites,
- day-by-day trends,
- and insight summaries.

### Local-first privacy model
The project explicitly avoids collecting or transmitting personal browsing data. It stores only local usage metadata and category-level information.

---

## Key project value

WebTrack sits at the intersection of:
- personal productivity,
- digital wellbeing,
- browser automation,
- privacy-respecting analytics,
- and tab lifecycle management.

It is designed to help users answer questions like:
- Where did my time actually go?
- Which sites dominate my attention?
- What tabs are I no longer using?
- Am I improving or regressing across the week?

---

## Quick links

- [Getting Started](Getting-Started)
- [How Tracking Works](How-Tracking-Works)
- [Architecture Overview](Architecture‐Overview)
- [Website Classification](Website-Classification)
- [Privacy and Permissions](Privacy-and-Permissions)
- [Dashboard and Insights](Dashboard‐and‐Insights)
- [Tab Cleanup and Suggestions](Tab-Cleanup-and-Suggestions) 
- [Reliability and Recovery](Reliability-and-Recovery)
- [Testing and Benchmarks](Testing-and-Benchmarks)
- [Project Evolution and Roadmap](Project-Evolution-and-Roadmap)