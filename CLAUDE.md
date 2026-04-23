# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a LaTeX internship report project. The entire report is a single source file (`presentation.tex`) that compiles to `presentation.pdf`. The report documents AI-powered marketing intelligence and automation work done at 3Embed Pvt. Ltd. (Appscrip) by Indu Shekhar Jha (IIITDM Kurnool, Roll No: 122CS0076).

## Build Command

```
pdflatex -synctex=1 -interaction=nonstopmode -file-line-error presentation.tex
```

The VS Code LaTeX Workshop extension is configured in `.vscode/settings.json` with a `pdflatex` recipe pointing to the MiKTeX installation at `C:\Users\INDU_Research\AppData\Local\Programs\MiKTeX\miktex\bin\x64\pdflatex.exe`. Building via the extension (Ctrl+Alt+B or the green play button) is the standard workflow.

Run twice if cross-references or the table of contents appear stale (pdflatex requires two passes to resolve forward references).

## Document Structure

`presentation.tex` is a monolithic `report`-class document with these chapters in order:

| Chapter | Content |
|---------|---------|
| 1 — Introduction | Organisation overview, internship objectives, scope |
| 2 — Literature Review & Background | Background on SEO, GEO, LLMs, event-driven arch |
| 3 — Marketing GEO Dashboard | GEO visibility across ChatGPT/Gemini/Perplexity |
| 4 — SEO Analytical Dashboard | Multi-API (6 providers) traffic/lead/ranking dashboard |
| 5 — Organisational Automation Pipelines | LinkedIn ICP scraper + e-commerce extractor |
| 6 — Agentic SEO Audit Report Workflow | Multi-agent AI audit pipeline |
| 7 — Technology Stack Overview | Python, FastAPI, Kafka, ClickHouse, Supabase, Playwright, OpenAI |
| 8 — Challenges, Learnings & Conclusion | Reflections |
| Appendix A — Project Timeline | Gantt-style milestones |
| Appendix B — API Integration Details | Endpoint specs |
| Appendix C — Database Schema Design | Schema diagrams |
| Appendix D — Glossary | Term definitions |

## Key LaTeX Details

- Custom colours: `primary` (#1A1A2E), `accent` (#0F3460), `highlight` (#E94560)
- TikZ is used for architecture diagrams (flowcharts with `flowstep`, `det`, `ag` styles)
- `\lstset` configures code listings with line numbers and syntax colouring
- `\onehalfspacing` throughout; `parskip` for paragraph spacing
- `hyperref` with `pageanchor=false` over front matter to avoid duplicate anchor warnings — re-enabled before `\tableofcontents`
- Assets (images, PDFs) live alongside `presentation.tex` in the root directory

## Supporting Files

- `presentation.pdf` — compiled output (do not edit directly)
- `presentation.aux`, `.log`, `.toc`, `.lof`, `.lot`, `.out` — LaTeX build artefacts (safe to delete to force a clean build)
- `*.pdf`, `*.png`, `*.jpg`, `*.mp4`, `*.mov` — figures and evidence assets included in the report
