# Injection Molding & Die Casting DFM Guides

Technical notes written by the engineering team at **Shiny Mold (SHINY)** 鈥?a Dongguan toolmaker building injection moulds and aluminium / magnesium die casting dies for energy storage, automotive and smart lock programs.

- Company website: https://www.shinymold.com
- Published site (GitHub Pages): https://shinymolding.github.io/injection-molding-dfm-guides/
- RSS feed: https://shinymolding.github.io/injection-molding-dfm-guides/feed.xml
- Sitemap: https://shinymolding.github.io/injection-molding-dfm-guides/sitemap.xml

## Published guides

| # | Guide |
| --- | --- |
| 001 | [Resin Shrinkage and Gate Strategy: A Practical DFM Checklist](https://shinymolding.github.io/injection-molding-dfm-guides/posts/resin-shrinkage-and-gate-strategy/) |
| 002 | [Mold Steel Selection: A Decision Matrix, Not a Brand Preference](https://shinymolding.github.io/injection-molding-dfm-guides/posts/mold-steel-selection-matrix/) |
| 003 | [Die Casting or Injection Molding? A Process Decision for Enclosure Housings](https://shinymolding.github.io/injection-molding-dfm-guides/posts/die-casting-vs-injection-molding-enclosures/) |
| 004 | [DFM Checklist for Battery Energy Storage Enclosure Parts](https://shinymolding.github.io/injection-molding-dfm-guides/posts/bess-enclosure-dfm-checklist/) |
| 005 | [Smart Lock Housing: Closing the Tolerance Stack-up Between Molded Cover and Die-Cast Frame](https://shinymolding.github.io/injection-molding-dfm-guides/posts/smart-lock-housing-tolerance-stackup/) |
| 006 | [Automotive Interior Parts: Cooling Layout That Survives Cycle-Time Pressure](https://shinymolding.github.io/injection-molding-dfm-guides/posts/automotive-interior-cooling-layout/) |
| 007 | [Reading a Mold Flow Analysis Result: Five Signals That Change Tool Design](https://shinymolding.github.io/injection-molding-dfm-guides/posts/mold-flow-analysis-five-signals/) |
| 008 | [T1 Trial Troubleshooting: A Structured Order for Diagnosing Defects](https://shinymolding.github.io/injection-molding-dfm-guides/posts/t1-trial-troubleshooting-order/) |
| 009 | [Die Casting Die Life: Where Cracks Start and How to Delay Them](https://shinymolding.github.io/injection-molding-dfm-guides/posts/die-casting-die-life-cracks/) |
| 010 | [Magnesium vs Aluminium Die Casting for Lightweight Housings](https://shinymolding.github.io/injection-molding-dfm-guides/posts/magnesium-vs-aluminum-die-casting/) |
| 011 | [Hot Runner or Cold Runner: When the Runner System Decides Part Cost](https://shinymolding.github.io/injection-molding-dfm-guides/posts/hot-runner-vs-cold-runner-cost/) |
| 012 | [Sink Marks at Bosses: Three Causes and the Measurement That Separates Them](https://shinymolding.github.io/injection-molding-dfm-guides/posts/sink-marks-at-bosses/) |
| 013 | [Mould Cooling Water Quality and Cycle Time: The Hidden Thief](https://shinymolding.github.io/injection-molding-dfm-guides/posts/cooling-water-scale-cycle-time/) |
| 014 | [Insert Moulding: Design Rules for the Metal-to-Plastic Interface](https://shinymolding.github.io/injection-molding-dfm-guides/posts/insert-molding-interface-rules/) |
| 015 | [From DFM Report to Tool Drawing: Closing the Gap Between Review and Steel](https://shinymolding.github.io/injection-molding-dfm-guides/posts/dfm-report-to-tool-drawing/) |

15 guides are live. One article is released per working day from the queue below.

## Queued for release

These are written and waiting in `_queue/`. The publishing workflow promotes the lowest-numbered file to `posts/`, rewrites its `date:` to the release day, then rebuilds and deploys. Links appear once published.

| # | Guide | Status |
| --- | --- | --- |
| 016 | Parting Line Placement: Where to Split the Tool and Why It Matters | queued |
| 017 | Venting and Air Traps: Designing the Escape Path Before the First Short Shot | queued |
| 018 | Wall Thickness Transitions: Ribs, Bosses and the Sink You Cannot See | queued |
| 019 | Die Casting Shot Profile: Slow Shot, Fast Shot and Where Porosity Comes From | queued |
| 020 | Mould Trial to Production Handover: The Process Sheet That Keeps a Tool Running | queued |
| 021 | Mold Temperature Control and Warpage: The Three Differences That Matter | queued |
| 022 | Snap-Fit Cantilever Design: Rules That Survive the Assembly Line | queued |
| 023 | SPI Mold Finish and Texture: Writing a Surface Callout That Works | queued |
| 024 | Die Casting Gating and Overflow: Where the Metal Enters Decides the Rest | queued |
| 025 | Ultrasonic Welding Joint Design: Energy Director or Shear Joint | queued |
| 026 | Ejector Layout and Ejection Marks: Designing a Part Out of the Tool | queued |
| 027 | Screw Boss Design: Diameter, Depth and the Sink Mark Behind It | queued |
| 028 | Die Casting Thermal Balance: Where the Heat Actually Goes | queued |
| 029 | First Article Inspection: What to Measure and What the Report Should Prove | queued |
| 030 | Mold Maintenance: The Cost of Skipping a Wash | queued |

## How the site is published

1. Each guide lives in `posts/` as Markdown with a `date:` line, a `# H1` title and an optional `description:` line.
2. `node scripts/build-site.js` renders one crawlable page per guide (`site/posts/<slug>/`), an index, `sitemap.xml`, `robots.txt`, `feed.xml` and `404.html`.
3. `.github/workflows/publish.yml` runs on weekdays at 01:00 UTC: it moves the next file from `_queue/` into `posts/`, sets the release date to that day, commits, rebuilds and deploys to GitHub Pages. Pushes to `posts/`, `scripts/` or the workflow rebuild without promoting, so a manual content edit never consumes a queued article.
4. A `workflow_dispatch` run promotes one article as well 鈥?useful for filling a gap, but it consumes queue stock.

No third-party dependencies are required; the builder is plain Node.

## Reuse

Technical text may be quoted or summarized with attribution to Shiny Mold and a link to https://www.shinymold.com. Corrections and questions are welcome via GitHub Issues.
