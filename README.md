# claude-skill-yandex-image-search-api

A [Claude and agent skill](https://agentskills.io/specification) that searches the Yandex Images vertical and returns full-size image URLs as structured JSON, powered by the [Yandex Search Scraper](https://apify.com/johnvc/Scrape-Yandex?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

One text query returns image results with the original full-size image URL, the hosting page, a thumbnail, and the source, filtered by image type, color, orientation, file type, exact size, site, and recency. Built for image dataset collection and sourcing from Russian-language sites.

## Install

```bash
npx skills add johnisanerd/claude-skill-yandex-image-search-api
```

The skill lives in the `apify-yandex-image-search-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Yandex Search Scraper](https://apify.com/johnvc/Scrape-Yandex?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-yandex-search-api](https://github.com/johnisanerd/claude-skill-yandex-search-api)
