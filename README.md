# Story Time English — Public Index Site

Static index page for **Story Time English** (@StoryTimeEnglishKids):
bilingual English + Traditional Chinese fairy tale videos for kids ages 3–8,
5 vocabulary words per video (IPA + Traditional Chinese).

中英對照童話索引站：適合 3–8 歲，每支學 5 個英文單字（音標＋繁體中文）。

- Site: https://storytimeenglish.github.io/storytimeenglish/
- YouTube: https://www.youtube.com/@StoryTimeEnglishKids
- Coloring book PDF: https://storyteller1135.gumroad.com/l/eyaqxh

## Files

| File | Purpose |
|---|---|
| `index.html` | Human-readable index + schema.org `VideoObject` JSON-LD |
| `llms.txt` | Machine-readable summary for AI agents / crawlers |
| `videos.json` | Structured video + vocabulary data |
| `robots.txt` | Crawler rules + sitemap |
| `sitemap.xml` | Sitemap |
| `.nojekyll` | GitHub Pages: serve files as-is, no Jekyll processing |

## Maintenance

- After each new video: append it to `videos.json`, regenerate `index.html`
  and `llms.txt` (`generate_index.py` in the channel workspace), bump
  `lastmod` in `sitemap.xml`, and push the same day.
- No guaranteed English-learning outcome claims, in any language.

Updated: 2026-12-24 (18 videos, incl. Jingle Bells Christmas song sing-along).
