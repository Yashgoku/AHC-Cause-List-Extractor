# AHC Cause List Extractor

**Allahabad High Court — Counsel Case Finder**

A browser-based legal-tech utility built to extract counsel-specific cases from large combined Allahabad High Court cause list PDFs (2,000–3,000+ pages). All PDF parsing, matching, and verification happen locally in your browser—your PDF is never uploaded to any server.

Developed by **Adv. Yash Tyagi**.

## Why This Tool?

Daily combined cause lists at the High Court of Judicature at Allahabad often span thousands of pages. Standard `Ctrl+F` searches miss line-wrapped names, minor spelling or OCR variants, connected (`With`) entries, and cross-page continuations, while giving no structured verification against court headers or case numbers.

## Key Features

- **Large PDF Support (Client-Side):** Parses 2,000–3,000+ page cause list PDFs locally using `PDF.js` without uploading documents to any backend server.
- **Coordinate-Based Table Parsing:** Detects column boundaries (`Sr.No.`, `Case Detail`, `Party`, `Petitioner Counsel`, `Respondent Counsel`) and restricts matching to counsel columns rather than party names or metadata notes (`Applied by`).
- **Court, Bench & Continuation Tracking:** Tracks court numbers from headers/footers, detects mid-page bench changes, handles connected sub-entries (e.g., `52.1 With`), merges cross-page continuations, and consolidates duplicate occurrences.
- **Automatic OCR Fallback:** Lazy-loads `Tesseract.js` only for pages without a usable text layer (with blank-page ink detection to skip empty pages).
- **Custom Counsel Profiles:** Ships with default profiles (`Shams Uz Zaman` and `Fakhr Uz Zaman`) and lets you add, edit, toggle, or remove custom advocate profiles and spelling aliases saved in browser `localStorage`.
- **Flexible Name Matching with Safeguards:** Uses normalized skeleton matching for line-wrapped/spaced names, known variants, controlled fuzzy matching (Levenshtein distance up to 2 with head/tail checks and OCR digit-to-letter normalization), extended-suffix flagging, and an explicit reject list for similar non-target names.
- **Independent Second-Pass Verification:** Re-checks every candidate match against raw layout-free page text across six checks:
  1. Case number present on the source page
  2. Counsel name present on the source page
  3. Counsel name located within the same case entry segment (excluding `Applied by` lines)
  4. Court number confirmed from page header/footer
  5. Judge/Bench name available for the section
  6. Name appears in the counsel column, not as a party name
- **Interactive Source Page Viewer:** Opens the exact PDF page with rendered canvas, zoom/navigation, highlighted case/counsel tokens, verification check results, raw entry text, and local manual corrections (automatically retained as `Needs Verification`).
- **Search, Filters & Completeness Log:** Filter by Court, Case Type, Counsel, Judge, or Verification Status; classifies items as `Fresh`, `Unlisted`, or `Regular`; tracks unprocessed, failed, and unreadable pages in a processing log.
- **Word Report & Print Export:** Exports a formatted landscape `.docx` report grouped into **Verified Matches** and **Needs Verification** (and sub-grouped by counsel), plus print-ready styling.

## How to Use

1. Open `index.html` in a modern desktop browser (or open the deployed GitHub Pages link if enabled).
2. Add or select one or more **Counsel profiles** (name and optional comma-separated aliases).
3. Drop your Allahabad High Court Cause List PDF into the upload box (or click to browse).
4. Keep **Automatic OCR fallback** checked if the PDF contains scanned or text-poor pages, then click **Start Extraction**.
5. Review results labeled **Verified** vs **Needs Verification**, inspect highlighted entries via the **Page** button, and click **Export Word report** (`.docx`) or **Print**.

## Tech Stack

- **HTML5, CSS3, Vanilla JavaScript** (single-file architecture, no build step required)
- **PDF.js** (`pdfjs-dist@4.10.38`) — client-side PDF text extraction & page rendering
- **Tesseract.js** (`tesseract.js@5`) — lazy-loaded browser OCR fallback
- **docx.js** (`docx@9.5.1`) — Word `.docx` report generation
- **Font Awesome** (`@fortawesome/fontawesome-free@6.4.0`) & **Google Fonts** (`Inter`, `Merriweather`)

> *Note on Privacy & Network:* Your cause list PDF stays strictly inside your browser memory and is never sent to any server. Internet access is only used to load CDN libraries and fonts.

## Disclaimer

Always confirm extracted entries against the official Allahabad High Court cause list before relying on them in court. Entries that fail any automated check or include manual corrections remain marked **Needs Verification**.

## License

Released under the **MIT License** (see the `LICENSE` file in this repository).
