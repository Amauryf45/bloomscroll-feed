# bloomscroll-feed

A daily selection of tech and AI news, as one JSON file.

A script on my Mac builds `feed.json` each morning and pushes it to the `feed` branch. A personal iPhone app downloads it from:

```
https://raw.githubusercontent.com/Amauryf45/bloomscroll-feed/feed/feed.json
```

## Format

```json
{
  "version": 1,
  "generatedAt": "2026-11-30T15:12:00Z",
  "items": [
    {
      "id": "…",
      "date": "2026-11-30",
      "headline": "…",
      "short": "…",
      "keyPoints": ["…"],
      "whyItMatters": "…",
      "sources": [{ "title": "…", "url": "…" }],
      "tags": ["…"],
      "importance": 55,
      "imageURL": "…"
    }
  ]
}
```

The summaries are written by a script from the linked articles. Check the sources before relying on them.
