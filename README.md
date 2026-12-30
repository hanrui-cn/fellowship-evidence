# FBCS Fellowship evidence (Ray Han)

All-English evidence index for the BCS Fellowship application, published at
https://hanrui-cn.github.io/fellowship-evidence/

## Structure

```
dossier/
├── index.html                 # Four criterion sections, with a previous-submission
│                              #   outcome table, collapsed submitted statements and
│                              #   concise evidence proof points
├── robots.txt                 # Disallow search-engine crawling
├── README.md                  # This file
└── assets/
    ├── publications.html    # Seven papers, roles, venue records and local PDFs
    ├── patents.html         # Complete patent list (18 patents and applications)
    ├── papers/              # Six full papers plus the HELDR first-page record
    ├── english-renderings.md  # English renderings of other Chinese-language originals
    ├── *.pdf / *.md           # Evidence documents
    └── web/                   # Archived public records and downloaded originals
```

## Conventions

- The page is an assessor-facing evidence index, not an evidence audit. Keep the
  first layer short: criterion category, previous outcome, one-sentence proof point
  and the decisive document link.
- The four submitted statements are frozen. They remain collapsed and must not be
  edited as part of dossier changes.
- Group evidence under the submitted R1–R3 results where useful. Merge rows that
  prove the same outcome; do not repeat letters, quotations or cross-references.
- Do not use the main page to reconcile names, dates or source discrepancies, or to
  quote full letters. Open the evidence document for detail.
- File and external links open in a new tab. Keep local archives available without
  displaying every mirror alongside each primary source.
- `index.html` and `assets/patents.html` carry `noindex, nofollow`; `robots.txt`
  disallows crawling across the published evidence site.
- Chinese-language originals are authoritative. Entrepreneurship R3 documents and the NKRP participant roster have an English translation beside them as `<name>-en.md` (plus a `<name>-zh.md` transcription where the original is a scan or image); other Chinese-language originals are rendered in `assets/english-renderings.md`.

Open `index.html` in a browser. The page is self-contained, responsive and printable.
