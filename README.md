# Windows 11 Support Knowledge Base — Technical Content Developer Portfolio

A 10-article self-service knowledge base written to demonstrate technical content development skills: structuring troubleshooting content, writing for a non-technical audience, and producing standalone support documentation with supporting visuals.

## Purpose

This repository is a portfolio sample, not a live support product. It shows how I approach:

- **Diagnosing and organizing troubleshooting content** — leading with symptoms and causes before solutions, and ordering fixes from least to most invasive.
- **Structuring long-form documents for self-service** — consistent headings, an in-document outline, and predictable section order across every article.
- **Pairing text with illustration** — each article includes an original troubleshooting-flow diagram built specifically for that topic.
- **Writing standalone, audience-appropriate content** — each article can be read and acted on independently, without needing the others.

## Contents

| # | Article | File | Category |
|---|---------|------|----------|
| 1 | Windows 11 Laptop or Desktop Cannot Connect to Wi-Fi | `articles/01-wifi-cannot-connect.docx` | Networking |
| 2 | Windows 11 Computer Running Slowly: Performance Troubleshooting Guide | `articles/02-slow-performance.docx` | Performance |
| 3 | Windows 11 Computer Won't Turn On or Boot | `articles/03-wont-boot.docx` | Hardware / Startup |
| 4 | Windows 11 Blue Screen Error (BSOD) Troubleshooting Guide | `articles/04-bsod.docx` | System Errors |
| 5 | Windows 11 Update Failed or Is Stuck | `articles/05-update-failed.docx` | System Maintenance |
| 6 | Laptop Battery Not Charging or Draining Quickly | `articles/06-battery-charging.docx` | Hardware / Power |
| 7 | No Sound or Audio Not Working in Windows 11 | `articles/07-no-audio.docx` | Hardware / Drivers |
| 8 | External Monitor Not Detected on a Windows 11 Computer | `articles/08-monitor-not-detected.docx` | Hardware / Display |
| 9 | Windows 11 Computer Overheating or Shutting Down Unexpectedly | `articles/09-overheating.docx` | Hardware / Thermal |
| 10 | Bluetooth Device Cannot Connect to a Windows 11 Computer | `articles/10-bluetooth-not-connecting.docx` | Networking / Peripherals |

## Article Structure

Every article follows the same template, so a reader who has used one article already knows how to navigate the next:

1. **Title & metadata** — Article ID, category, and applicable systems, for quick scanning in a KB index.
2. **In This Article (outline)** — an auto-generated Table of Contents built from the document's heading styles, so it stays accurate if content is edited and lets a reader jump straight to the relevant section.
3. **Overview** — a one-paragraph summary of the problem and what the article covers.
4. **Symptoms** — the observable signs a reader can use to confirm they're in the right article.
5. **Common Causes** — the underlying reasons the issue occurs, to build the reader's understanding, not just hand them steps.
6. **Prerequisites** — what access, tools, or information the reader needs before starting.
7. **Step-by-Step Solutions** — numbered methods ordered from least to most invasive, each a self-contained set of steps.
8. **Troubleshooting Flow (Illustration)** — a custom flowchart diagram visualizing the decision path through the methods above, for readers who prefer a visual/at-a-glance format.
9. **Advanced Troubleshooting** — deeper or edge-case guidance for readers who've exhausted the standard methods.
10. **When to Escalate / Contact Support** — clear criteria for when self-service isn't enough.
11. **Related Articles** — cross-links to other articles in this KB for adjacent issues.

## Illustrations

Each article includes one original diagram (`assets/*.png`) rather than a real product screenshot. Screenshots of a live OS date quickly and vary by build/hardware; a flowchart illustrates the *decision logic* of troubleshooting in a way that stays accurate regardless of exact UI wording, and is safe to reuse without licensing concerns. All 10 diagrams share one visual style (color palette, shapes, layout) for a consistent, professional look across the KB.

## How These Documents Were Built

This is a fully reproducible content pipeline, included in this repository for transparency:

- `scripts/articles-data.js` — structured content (all article text) as data, separated from formatting.
- `scripts/make_diagrams.py` — generates the 10 troubleshooting-flow diagrams into `assets/`, from a shared template.
- `scripts/build-docx.js` — reads `articles-data.js` and the diagrams in `assets/`, and renders each article into a formatted `.docx` file in `articles/` (headings, auto-generated TOC field, numbered/bulleted lists, embedded diagram, header/footer with page numbers).

To regenerate everything from `scripts/`: `python3 make_diagrams.py && node build-docx.js`.

Separating content (data) from formatting (template code) mirrors how structured content is managed in real documentation systems (e.g., a CMS or docs-as-code pipeline), and makes it easy to update copy, add a new article, or re-skin the whole KB without touching each file by hand.

## Repository Structure

```
.
├── README.md
├── articles/                        # the 10 deliverable Word documents
│   ├── 01-wifi-cannot-connect.docx
│   ├── 02-slow-performance.docx
│   ├── 03-wont-boot.docx
│   ├── 04-bsod.docx
│   ├── 05-update-failed.docx
│   ├── 06-battery-charging.docx
│   ├── 07-no-audio.docx
│   ├── 08-monitor-not-detected.docx
│   ├── 09-overheating.docx
│   └── 10-bluetooth-not-connecting.docx
├── assets/                          # source PNG diagrams used in each article
│   ├── 01_wifi.png
│   ├── 02_slow.png
│   └── ... (one per article)
└── scripts/                         # content pipeline (see "How These Documents Were Built")
    ├── articles-data.js
    ├── make_diagrams.py
    └── build-docx.js
```

## Notes for Reviewers

- Content is original and written for this portfolio; no proprietary or copyrighted support material was copied.
- Diagrams are original vector-style illustrations, not screenshots of any product's actual UI.
- Troubleshooting steps reflect standard, publicly documented Windows 11 administrative procedures (Settings paths, Device Manager, Command Prompt utilities) and are written generically enough to apply across hardware manufacturers.

## Author

Prepared as a portfolio sample for a Technical Content Developer role, demonstrating end-to-end knowledge base authoring: content structure, technical accuracy, instructional writing, and supporting visual design.
