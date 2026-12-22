# Story Time English — Public Index Site (prepared, not yet published)

Static index page for **Story Time English** (@StoryTimeEnglishKids):
bilingual English + Traditional Chinese fairy tale videos for kids ages 3–8,
5 vocabulary words per video (IPA + Traditional Chinese).

中英對照童話索引站：適合 3–8 歲，每支學 5 個英文單字（音標＋繁體中文）。

- YouTube: https://www.youtube.com/@StoryTimeEnglishKids
- Coloring book PDF: https://storyteller1135.gumroad.com/l/eyaqxh

## Status

Prepared 2026-12-22 from `../ai-discoverability-2026-12-22/`.
**Do not publish until RTC approves the host and repo/URL name**
(recommended: GitHub Pages, free static hosting).

## Files

| File | Purpose |
|---|---|
| `index.html` | Human-readable index + schema.org `VideoObject` JSON-LD (13 videos) |
| `llms.txt` | Machine-readable summary for AI agents / crawlers |
| `videos.json` | Structured video + vocabulary data |
| `robots.txt` | Crawler rules (sitemap line is a commented placeholder) |
| `sitemap.xml` | Sitemap **placeholder** — replace `REPLACE-WITH-APPROVED-HOST` before publishing |
| `.nojekyll` | GitHub Pages: serve files as-is, no Jekyll processing |

## Before publishing (checklist)

1. RTC approves host + repo/URL name.
2. Replace `REPLACE-WITH-APPROVED-HOST` in `sitemap.xml`; uncomment/set the
   `Sitemap:` line in `robots.txt` with the real URL.
3. Check `index.html` canonical link — currently points to the YouTube channel;
   change to the site URL if RTC prefers the site as canonical.
4. Validate: `python3 -m json.tool videos.json`, open `index.html` locally,
   confirm all 13 YouTube links.
5. Publish, then add the site URL to the YouTube channel description/about links.

## Maintenance

- After each new video: append it to the channel index, `videos.json`,
  `llms.txt`, and the `index.html` list + JSON-LD.
- Regenerate weekly (e.g. with the Sunday compilation) and bump `lastmod`
  in `sitemap.xml`.
- No guaranteed English-learning outcome claims, in any language.
