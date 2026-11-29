# scraper

One repo holding the 10 free open-source web-scraping / data-collection tools
from the [@syntaix.ai Instagram post](https://www.instagram.com/p/DaNePThiT8T/)
(June 30, 2026). Each tool lives in its own folder, as a shallow clone of its
upstream repo — snapshot taken **Nov 29, 2026**.

## Tools

| # | Tool | Folder | Source repo | Stars | License | What it does |
|---|------|--------|-------------|-------|---------|--------------|
| 1 | Firecrawl | `firecrawl/` | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 212,485 | AGPL-3.0 | AI-ready web crawler — crawl + scrape whole sites into clean markdown/JSON |
| 2 | Crawl4AI | `crawl4ai/` | [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 88,115 | Apache-2.0 | LLM-friendly crawler with markdown extraction, built for AI agents |
| 3 | Browser Use | `browser-use/` | [browser-use/browser-use](https://github.com/browser-use/browser-use) | 122,313 | MIT | Browser automation for AI agents — lets an agent drive a real browser |
| 4 | Crawlee | `crawlee/` | [apify/crawlee](https://github.com/apify/crawlee) | 26,608 | Apache-2.0 | Full web-scraping/crawling framework (Python + JS), Apify's crawler lib |
| 5 | Scrapy | `scrapy/` | [scrapy/scrapy](https://github.com/scrapy/scrapy) | 65,683 | BSD-3-Clause | Classic Python scraping framework — spiders, pipelines, high scale |
| 6 | MarkItDown | `markitdown/` | [microsoft/markitdown](https://github.com/microsoft/markitdown) | 198,905 | MIT | Microsoft's tool to convert PDF/Office/HTML/etc. to Markdown |
| 7 | Scrapling | `scrapling/` | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | 106,915 | BSD-3-Clause | Fast, adaptive Python scraper with auto-parsing and stealth handling |
| 8 | AutoScraper | `autoscraper/` | [alirezamika/autoscraper](https://github.com/alirezamika/autoscraper) | 8,144 | MIT | Learns scraping rules from one example page, then repeats them |
| 9 | curl-impersonate | `curl-impersonate/` | [lwthiker/curl-impersonate](https://github.com/lwthiker/curl-impersonate) | 7,271 | MIT | curl patched to mimic real browsers' TLS fingerprints (beats bot checks) |
| 10 | scrcpy (bonus) | `scrcpy/` | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 156,049 | Apache-2.0 | Android screen mirroring/control from your PC (bonus dev tool) |

Stars are live counts as of Nov 29, 2026.

## Notes

- **Firecrawl is AGPL-3.0** — the only copyleft license here. If you modify it and
  run it as a service, the AGPL requires sharing your changes. The other nine
  are permissive (MIT / Apache-2.0 / BSD-3-Clause).
- **Size:** 409 MB total. `crawlee/` alone is 265 MB (docs/examples); the rest
  are 228 KB – 40 MB each.
- Each folder keeps its upstream `LICENSE` file and its own `.git` history
  (shallow, `--depth 1`). To update a tool later, `git pull` inside its folder
  or re-clone.
- Nothing here is deployed or published — this is a local collection of the
  upstream projects, kept with their licenses intact.
