<h1 align="center">content-brief-builder</h1>

<p align="center">
  <strong>Build a content brief from the pages that rank for your topic.</strong>
</p>

<p align="center">
  <img alt="Python 3.8+" src="https://img.shields.io/badge/python-3.8%2B-blue">
  <img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-0-brightgreen">
  <img alt="No API key" src="https://img.shields.io/badge/API%20key-none-orange">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-black">
</p>

---

You give it competitor URLs (3 to 8 works well). It reads them and writes a brief with:

- **Table stakes:** H2 and H3 topics on at least half of the pages, and on at least 2.
- **Gaps:** topics only one page covers (up to 12).
- **Questions:** from headings, body text and `FAQPage` schema.
- **Vocabulary:** terms used by more than one competitor.
- **Targets:** word count (median to 75th percentile), plus headings, images, tables and list items (75th percentile).

It doesn't use a SERP API, so there's no key to set up. Output from the bundled fixtures, four short made-up pages (shortened here):

```
Content Brief: hiking water filter
============================================================================
  built from 4 competing pages
  word target: 136–157   (competitors range 114–223)
  structure:   5 headings · 2 images · 1 tables · 3 list items
  schema seen: FAQPage (3), Question (3)

  COVERED BY MOST COMPETITORS
    4/4  Flow rate and how it degrades
    3/4  Filter types explained
    2/4  Viruses and purifiers

  COVERED BY ONLY ONE COMPETITOR
    · What a filter does not remove
    · Maintenance and freezing
    · How much should you spend?
    ...

  QUESTIONS TO ANSWER
    1/4   What a filter does not remove
    1/4   How much should you spend?
    1/4   Do water filters remove viruses?
    ...

  TERMS COMPETITORS USE (pages/competitors)
    filters (4/4) · filter (4/4) · water (4/4)
    ...
```

## Install

```bash
git clone https://github.com/neovalabs/content-brief-builder.git
cd content-brief-builder
python3 content_brief_builder.py URL1 URL2 URL3
```

Python 3.8+, standard library only. Nothing to `pip install`.

## Usage

```bash
python3 content_brief_builder.py URL1 URL2 URL3 --topic "hiking water filter"
python3 content_brief_builder.py --urls competitors.txt --topic "..." --out brief.md
python3 content_brief_builder.py --urls competitors.txt --json > brief.json
```

| Flag | Default | What it does |
|---|---|---|
| `--urls FILE` | | Text file of URLs, one per line |
| `--topic` | empty | Keyword used to label the brief |
| `--questions` | 15 | Questions listed |
| `--out FILE` | | Writes the brief as markdown: targets table, must-cover list, gaps, questions, vocabulary and sources |
| `--workers` | 4 | Parallel fetches |
| `--delay` | 0.3 | Seconds each worker waits before a fetch |
| `--json` | off | JSON output |
| `--selftest` | | Runs the built-in tests |
| `-q`, `--quiet` | off | No progress messages |

To try it on the fixtures:

```bash
python3 content_brief_builder.py "fixtures/*.html" --topic "hiking water filter" --delay 0
```

```bash
python3 content_brief_builder.py --selftest
```

## How headings are grouped

- Words are stemmed, so "Cleaning the filter" matches "How to clean the filter".
- Words that appear in many headings, often the topic name itself, count for less than the words that set a section apart.
- A heading joins a group if it matches any heading already in it.
- With 3 or more pages, a heading with the same wording on about 80% of them (at least 3) is treated as template text, such as a newsletter box, and dropped.

## Limits

- It matches words, not meaning. "Maintenance and freezing" and "Storage and winter care" show up as separate topics, so read the gap list before using it.
- With 2 or 3 competitors, "most of them" doesn't say much.
- Word targets describe the competitors. They aren't a quota.
- The brief is only as good as the URLs. Use the actual top results for the query.
- Menus, related posts and share bars are skipped by tag and by class, id or role. In a test on a live WordPress site, skipping by tag alone counted 341 "content" links and 261 list items on every page; adding class, id and role brought that to 37 links and 3 to 12 list items. `entry-header` and `post-header` classes aren't skipped, and neither are wrapper classes such as `has-sidebar`. A `<header>` element is skipped unless it's inside `<article>`, `<section>` or `<main>`, so an H1 there is read.
- It reads the HTML as served. Content added by JavaScript isn't seen.

## License

MIT license. Made by [Neova Labs](https://neovalabs.net), first published by [SEO ProCheck](https://seoprocheck.com).
