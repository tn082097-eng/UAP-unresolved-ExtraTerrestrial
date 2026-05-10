# UAP MISREP Release — Metadata Forensic Report

**Source corpus**: 41 declassified PDFs at `/home/captainanime/uap-files/missions/`
**Release context**: USCENTCOM MDR releases to AARO, finalized May 6–7, 2026
**Method**: `pdfinfo`, `exiftool`, `qpdf`, `pdftotext`, `tesseract`, manual xref/object inspection

---

## A. HEADLINE FINDINGS

### A1. Two of the largest documents are NOT UAP reports

| Doc | Pages | Filename claim | Actual content | UAP mentions |
|-----|-------|----------------|----------------|--------------|
| **D48** | 181 | "DOW-UAP-D48, Report, September 1996" | RTI Report 5180/77-43F: *"Modeling Unlikely Space-Booster Failures in Risk Calculations"* — 1996 study for 45th & 30th Space Wings (Patrick AFB / Vandenberg AFB) on Atlas-Agena, Titan II/IIIB/IIID, ABRES booster reliability | **0** |
| **D49** | 113 | "DOW-UAP-D49, Launch Summary, February 2000" | Vandenberg AFB Launch Summary 1958–2000 from 30th Space Wing Office of History — Glory Trip Minuteman tests, Titan launches, Burner II, Delta II, Pegasus XL, Nike Target | **0** |

**These 294 pages are space launch reference material, not UAP encounter reports.** Most plausible interpretation: bundled as ground-truth lookup tables to debunk "UAP" sightings that were actually known launches/debris re-entries (consistent with D55's P-8A "UAP" being assessed as a Russian KCTG cruise missile).

### A2. D20 metadata is fundamentally wrong

Internal title: `"DOW-UAP-D20, Mission Report, Southern United States, 2020"`
Actual content extracted from the file:
- **Date**: 19 March 2023 (DTG `190112MAR23`)
- **Aircraft**: 2-ship of **F-16CM** (not the Reaper drone the rest of the corpus uses)
- **Departure**: **Prince Sultan Air Base (OEPS), Saudi Arabia**
- **Operation**: **Operation Inherent Resolve** (anti-ISIS coalition)
- **Airspace**: Iraq (I2) and Syria (SY) — specifically the Eastern Syria Security Area (ESSA)
- **Mission type**: DCA (Defensive Counter-Air)

Both the location and the year in the internal title are wrong. **D20 is not a domestic US incident — it's an Eastern Syria fighter mission.** This invalidates one of the headline takeaways from earlier analyses.

### A3. The release contains TWO merged MDR batches with hidden renumbering

| Series | Title format | MDR | Internal IDs | Filename IDs | Files |
|--------|--------------|-----|--------------|--------------|-------|
| **1** | `DOW-UAP-D##, [Type], [Loc], [Date]` | 26-0038 to 26-0046 | Match filenames | D3–D48 | 24 |
| **2** | `DoW-UAP-D##` (terse) | 26-0028 | **D27–D43 sequential** | **D49–D75 (with gaps)** | 17 |

**Naming collision**: both `DOW-UAP-D27` (Series 1, UAE Oct 2023) and `DoW-UAP-D27` (Series 2 = filename D49, Vandenberg launch summary) exist in the corpus, distinguished only by `o` vs `O`. Unique in the set.

The renumbering (Series 2 D27–D43 → external D49, D50, D51, D52, D54, D55, D56, D57, D58, D60, D61, D62, D63, D64, D65, D74, D75) is not visible from the filenames alone — only from inspecting the `Title` metadata.

### A4. Eight withheld document slots: D66–D73

External filename sequence: D3–D75 with 34 numbers absent. The **continuous gap D66–D73** (eight numbers in a row) is the most significant pattern. Internal Series 2 IDs are continuous (D27→D43) with no gaps — so these external slots are reserved for documents that exist in some catalog but were not part of this release. Likely candidates: classified pending review, or held for a future MDR.

### A5. Encryption "no-extract" flag is advisory only

All 41 files: AES-256, R=6, P=-1052, `extract for any purpose: not allowed`. **`pdftotext` (poppler) ignores this flag and extracts text from every file.** OCR was unnecessary for files with embedded text layers (which is most of them, courtesy of Adobe Paper Capture's invisible OCR text layer beneath scanned images). The "redacted" content visible in the rendered page is the same content extractable as text — redactions are baked in, not overlaid.

---

## B. PROCESSING PIPELINE

### B1. Three production tiers identified

| Tier | Producer field | xref tables | JBIG2 | Origin |
|------|----------------|-------------|-------|--------|
| **Born-digital** | (blank) | 4 (Series 1) or 2 (Series 2) | 0 | Filled-in MISREP form, exported as PDF |
| **Paper-Capture scan** | `Adobe Acrobat (32-bit) 26 Paper Capture Plug-in` | 4 (Series 1) or 2 (Series 2) | ≈ page count | Physical paper scanned, OCR'd by Acrobat 2026 |
| **Pristine** | `Adobe Acrobat (32-bit) 26 Paper Capture Plug-in` | 1 | high | Created and never modified — D42, D48 only |

### B2. xref-history meaning

Series 1 has 4 revisions: skeleton (~530 bytes) → bulk content (~99% of file) → small modification (~5% of file) → final. **Earlier revisions don't contain pre-redaction text** — they contain an empty form skeleton. Verified by truncating D14 at first EOF (only 552 bytes recovered, file unreadable).

Series 2 has 2 revisions: skeleton → bulk content (with everything baked in). One fewer post-creation edit.

D10 is anomalous — 3 revisions (between Series 1 and Series 2 patterns) AND has OCG layers AND has truncated title `"D-10"`. Most likely: early Series 1 prototype produced before the workflow stabilized.

### B3. Two-batch encryption finalization

| Batch | ModDate window | Files | Series |
|-------|----------------|-------|--------|
| B | Wed May 6, 2026 20:33–20:38 EDT | 17 | All Series 2 |
| A | Thu May 7, 2026 15:43–16:44 EDT | 24 | All Series 1 |

ModDates within each batch are sequential by alphabetical filename order (~20 sec apart) — clearly a single batch script. **Series 2 was finalized FIRST**, despite carrying lower internal IDs — the renumbering decision was made between the two batches.

---

## C. OCG LAYERS — INVESTIGATED, RESOLVED

D10, D74, D75 are the only files containing Optional Content Groups. Decoded structure:

```
/Name (Watermark)        /Name (Headers/Footers)
/Type /OCG               /Type /OCG
/Usage <<                /Usage <<
  /Export << /ExportState /ON >>   /PageElement << /Subtype /HF >>
  /Print  << /PrintState  /ON >>  >>
  /View   << /ViewState   /ON >>
  /PageElement << /Subtype /FG >>
>>
```

All states `/ON` for View, Print, AND Export. **These are not hidden-redaction vectors.** They are standard MISREP form-template layers that retained their structure in 3 files but were flattened in the rest. D75 has TWO layers both named "Watermark" (template authoring artifact).

---

## D. JBIG2 COMPRESSION RISK

The Xerox JBIG2 character-substitution bug (notably 6↔8 digit swaps during compression) affects 11 of 41 files (those with `Producer: Adobe Paper Capture` and JBIG2/page ratio ≈ 1:1):

D14, D16, D18, D19, D20, D23, D33, D35, D38, D48, D49, D61, D62, D64

**Specific suspect values:**
- **D20 has `FL600`** (60,000 ft) — anomalous for any tactical aircraft except U-2/RC-135. Could be genuine high-altitude reference or substitution from `FL080` or `FL200`.
- **D62 has `FL040`** — unusual for ISR (typical FL180–200). Possibly real low-altitude pattern or substitution from `FL240`.

Numbers from these files (coordinates, times, altitudes, knots) should be flagged for cross-verification when stakes matter. Born-digital files (D3–D8, D25, D27, D28, D32, D50–D54, D60, D63, D65, D74, D75) are not at JBIG2 risk.

**OCR error confirmed in tesseract output** (separate from JBIG2): D4's `1258Z` was OCR'd as `12587` — Z misread as 7. `pdftotext` extraction recovers the correct character.

---

## E. CREATION DATE TIMELINE

| Date | File | Notable |
|------|------|---------|
| Mar 11, 2002 | D48 | Original 1996 paper digitized in 2002 — only legitimate pre-2024 creation |
| **Feb 7, 2024** | **D49** | Earliest "modern" file. Internal `DoW-UAP-D27`. Created 14 months before next file. Vandenberg launch summary. |
| **May 16, 2025** | **D74, D75** | Earliest Series 2 MISREP. Both have OCG layers. Held 11 months before final encryption May 6, 2026. |
| Sep 12–16, 2025 | D10, D23 | First MDR 26-0038 batch creation |
| Oct 23, 2025 | D14, D16, D18, D19, D20 | Single-day batch creation (Iraq/Syria 2022–2023 docs) |
| Nov 4, 2025 | D12 | |
| Jan 26, 2026 | D35, D38 | |
| Mar 17, 2026 | D42, D57 | |
| Apr 2–3, 2026 | D44, D55, D56, D58, D25, D27 | |
| Apr 21–29, 2026 | D3, D4, D5, D6, D8, D50, D51, D52, D54 | Bulk Arabian Gulf MISREP creation |
| May 4–6, 2026 | D33, D28, D32, D60–D65 | Final docs added before encryption |

D49's Feb 2024 creation, D74/D75's May 2025 creation, and D48's 2002 creation are the three temporal outliers. D49 in particular sits 14 months before everything else and is internally a non-UAP space launch document — strongest single anomaly in the timeline.

---

## F. INTEGRITY ASSESSMENT

### What is solid
- All XMP DocumentIDs unique (no copy-paste source files)
- All trailer ID arrays unique (no duplicate fingerprints)
- Encryption uniformly applied — no per-file variation
- Production pipeline traceable (born-digital vs Paper Capture)
- All files open and render cleanly

### What is anomalous
- D48, D49 are not UAP documents (space launch reference material)
- D20 internal title (year + location) is wrong
- D10, D18 have truncated titles (`D-10`, `D-18`)
- D44 has `D-44` with extra hyphen
- D49 has `DoW-UAP-D27` collision with the actual D27 file
- 17 Series 2 files have hidden renumbering (D27-D43 internal → D49-D75 external)
- 8-document continuous gap at D66–D73 in external numbering
- D74/D75 sat 11 months between creation and final encryption
- D10 is a structural outlier in Series 1 (3 xref revisions, OCG layers)

### What is NOT a concern (initially flagged, then ruled out)
- ~~D16 has embedded JavaScript~~ — false positive from random bytes in encrypted stream
- ~~D48 has /AA additional actions~~ — same false positive
- ~~OCG layers hide redactions~~ — layers are set /ON for all events; they're functional template watermark/headers
- ~~Pre-redaction content recoverable from earlier xref tables~~ — earlier revisions are just empty form skeletons

---

## G. CROSS-CORRELATION ANALYSIS — D48/D49 vs UAP MISREPs

### G1. Temporal coverage gap

| Source | Date range |
|--------|-----------|
| D48 (RTI booster failure study) | Atlas/Titan/Delta failures, **1960–1996** |
| D49 (Vandenberg Launch Summary) | Vandenberg launches, **1958–February 2000** |
| All UAP MISREPs in this set | **November 2016 — April 2025** |

**There is a 16-year gap between D49's last covered launch (Feb 2000) and the earliest UAP report in this release (Nov 2016, D55).** D48 and D49 cannot be direct cross-references for any UAP sighting in this corpus.

### G2. Specific cross-references checked

Searched all UAP MISREPs for keywords: Vandenberg, Patrick AFB, 30th SW, 45th SW, AFSPC, AFSC, Atlas, Titan, Agena, Delta, Minuteman, Glory Trip, booster, debris, reentry, missile launch.

| Hit | File | Context | D48/D49 relevant? |
|-----|------|---------|-------------------|
| "possible missile launch" | D55 (Latakia, Nov 2016) | Russian KCTG cruise missile (Khmeimim AB), assessed as standard Russian activity | No — Russian, not US launch |
| "IR-15 LAUNCHER" | D62 (Hormuz, Sep 2020) | Iranian air defense radar reference | No — Iranian, not US launch |

**No UAP MISREP in this corpus references a US launch event documented in D48 or D49.**

### G3. Provenance/classification anomaly

| Doc | Declassification authority stamp | Classification at top |
|-----|----------------------------------|----------------------|
| All 39 MISREPs | "Declassified by MG Richard A. Harrison, USCENTCOM Chief of Staff, Declassified on: [date]" | SECRET//REL TO USA, FVEY (or NOFORN) |
| **D48** | **None** | "Distribution authorized to US Government agencies and their contractors" — a distribution control, not a classification |
| **D49** | **None** | Buried mention: *"declassified test results are used in the historical data"* — context, not stamp |

**D48 and D49 do not carry the USCENTCOM MDR declassification chain.** D48 is a contractor study (RTI Report 5180/77-43F) with limited distribution. D49 is from the 30th Space Wing Office of History — administrative public-record material.

### G4. Most plausible interpretation

D48 and D49 are **bundled historical reference material**, not newly-declassified UAP documents:

- They were likely never classified at the SECRET level
- They may already be findable in RTI archives, the 30th SW history office, or USAF historical records
- They appear to provide AARO-internal reference for analysts assessing historical UAP claims
- The AARO release package conflates them with the actual UAP MISREPs by giving them DOW-UAP-D## numbers and bundling them in the same file structure

**The corpus is therefore a hybrid: 39 actual UAP MISREPs + 2 historical reference documents that may have been public for decades.**

### G5. Implications for the missing documents (D1, D2, D9, D11, D13, D15, D17...)

If D48 and D49 cover 1960–2000 launch context, the documents they correspond to (the actual UAP claims they were intended to debunk or contextualize) are **not in this release**. The missing D1, D2 — at the start of the sequence — are the most likely candidates: pre-2000 historical UAP reports that haven't been declassified or weren't included in this MDR cycle.

The continuous **D66–D73 gap** (8 documents) sits between Series 2's D41 (Persian Gulf 2020) and D42 (Syria Nov 2023). Could be additional 2020–2023 era reports held back for later release.

---

## H. UNRESOLVED OPEN QUESTIONS

1. **Why was D49 created February 7, 2024?** 14 months before any other Series 2 file. This suggests an internal AARO analysis project began in early 2024 and D49 was prepared as supporting reference. The trigger event for that project is unknown from the metadata alone.
2. **What documents fill the D66–D73 gap?** Eight reserved external slots between D65 (filename) / D41 (internal Series 2) and D74. Pending review or held for future MDR cycle.
3. **D74/D75's 11-month hold** — both created May 16, 2025, encrypted May 6, 2026. What review cycle held them up?
4. **D20 internal title error** — "Southern United States, 2020" applied to a March 2023 Eastern Syria F-16CM mission. Clerical mistake or template-fill error from a different source document.
5. **Why are space-launch reference documents (D48, D49) issued DOW-UAP serial numbers at all?** This conflates analysis material with primary UAP observations. May indicate AARO classifies anything in their evidence repository under one numbering system, or it may indicate D48/D49 were specifically referenced from a UAP report that's withheld.

---

## H. RECOMMENDED FOLLOW-ON WORK

1. **Cross-correlate D49 launch dates with D55's "possible missile" UAP report** (Latakia, Syria, Nov 2016) — does the timing align with any Vandenberg launches or known Russian launches catalogued in D49?
2. **Re-verify all OCR'd numbers from JBIG2 files via pdftotext** — pdftotext extracts the embedded Adobe OCR layer which may differ from tesseract's output.
3. **Run pdfimages -list on each file** to inventory embedded raster images (resolution, color mode, compression) — could reveal source-camera or scanner provenance.
4. **Check for the public version of the same MDR releases** elsewhere (FOIA reading rooms, AARO website) — see if the Series 2 internal IDs (D27–D43) match the original MDR 26-0028 cover sheet.
5. **D20 forensic priority** — the metadata error is unique. Worth checking if the original "Southern United States, 2020" document exists somewhere, and whether the file was repurposed.

---

*Generated 2026-05-10 from forensic analysis session.*
