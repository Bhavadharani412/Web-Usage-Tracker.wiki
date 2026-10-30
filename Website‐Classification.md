# Website Classification

One of WebTrack’s strongest features is its ability to convert raw URLs into understandable website categories.

## The problem

A browser can contain dozens or hundreds of URLs, many of which belong to the same service. For example:
- `github.com/...`
- `www.github.com/...`
- `gist.github.com/...`

All of these contribute to the same underlying website experience. Without grouping, the data is noisy and difficult to interpret.

## Classification approach

WebTrack normalizes a URL and extracts its meaningful domain or website identity. It then maps that identity to:
- a display name,
- a category label,
- and optional page-type information.

Examples:
- GitHub → GitHub
- YouTube → YouTube
- Google Docs → Google Docs
- LeetCode → LeetCode
- Reddit → Reddit

## Page-type awareness

Some websites are more than just a domain. The system can distinguish content types such as:
- contest pages,
- search pages,
- watch pages,
- problems,
- documentation pages,
- or other sub-views.

This helps make reports more informative and more relevant to the user.

## Unknown sites

If a site is not in the configured rules, the extension still assigns a sensible generic category based on the domain. This keeps the system useful even when the exact website is not explicitly listed.

## Privacy-preserving design

During classification, the system is careful not to store broad sensitive data. It focuses on:
- normalized domains,
- categories,
- and summary-level metadata.

This is aligned with the repo’s privacy-first principles.

## Why it matters

Classification transforms raw browser history into insightful behavior patterns:
- “I spend most of my time on GitHub”
- “I watch a lot of YouTube”
- “I am using Google Docs heavily this week”
- “My browsing is heavily clustered around a few productive websites”

## Related pages

- [Privacy and Permissions](Privacy-and-Permissions)
- [Dashboard and Insights](Dashboard-and-Insights)
- [Architecture Overview](Architecture-Overview)