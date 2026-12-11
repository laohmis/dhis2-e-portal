# DHIS2 eResources Learning (Learning & Support Hub)

A static digital learning and reference portal providing step-by-step DHIS2 guidance, available in English and Lao (defaulting to Lao on first visit). There is no build step, database, or backend—the entire portal runs from plain HTML, CSS, and JavaScript plus external image and video assets.

**Live site:** https://laohmis.github.io/dhis2-e-portal/

## What is included

### Program Guidance

| Program | Learning area / Module | Status |
|---|---|---|
| Disease Surveillance 2.0 | About the Program (Background & SOP overview) | Available |
| Disease Surveillance 2.0 | Data Entry — 01. Communicable Disease Case Report (codes 1–18) | Available |
| Disease Surveillance 2.0 | Data Entry — 02. Malaria Case Report (code 19, Stages 1–4) | Available |
| Disease Surveillance 2.0 | Data Entry — 03. Zero Case Report | Available |
| Disease Surveillance 2.0 | Data Entry — 04. Completeness Report (Weekly submission) | Available |
| Disease Surveillance 2.0 | Data Analysis — Data Visualizer (Pivot table) | Available |
| Disease Surveillance 2.0 | Standard Reports — Reports App (NCLE line listing) | Available |
| Maternal and Child Health (MCH) | Data Entry — Antenatal Care (ANC) | Available |
| Maternal and Child Health (MCH) | Data Entry — Delivery Registry: Mother Data Entry | Available |
| Maternal and Child Health (MCH) | Data Entry — Delivery Registry: Infant Data Entry | Available |
| Maternal and Child Health (MCH) | Data Analysis — Antenatal Care (ANC) + Indicator Register | Available |
| Maternal and Child Health (MCH) | Data Analysis — Delivery Registry + Indicator Register | Available |
| Maternal and Child Health (MCH) | Data Analysis — Result Framework Dashboard: PDO 3 (Skilled birth attendance) | Available |
| Maternal and Child Health (MCH) | Data Analysis — Result Framework Dashboard: PDO 4 (Infants receiving Penta3) | Available |
| Maternal and Child Health (MCH) | Data Approval — Monthly Data Approval (MCH Version 2.1) | Available |

### Other Portal Sections

- **Home:** Welcome banner and quick navigation cards to Program Guidance, DHIS2 Developments, DHIS2 Updates, and Resources.
- **DHIS2 Developments:**
  - *DHIS2 Developer Learning Paths (v1.3):* Competency framework covering Data Entry, Standard Report, Application, User Creation, Problem Solving, and Community Support, linked to the **Table of Annex** (Technical, DHIS2, and General skills + SOPs and Google Drive materials).
  - *iCapture Developer Handbook:* Embedded developer documentation (7 chapters) for contributing to and maintaining the React/JavaScript iCapture application.
- **DHIS2 Updates:** Feature update covering the HMIS Laos upgrade to DHIS2 2.42 (October 2026).
- **Resources:** Direct access to the shared Google Drive folder (`04 - SOPs & Reference Materials`) for SOPs, manuals, training materials, and job aids.
- **About:** Background, problem statement, purpose, objectives, and target users of DHIS2 eResources in Lao PDR.

### Key Features

- **Bilingual (Lao / English):** Instant language toggle in the top header; selection is saved in `localStorage` (`dhis2e_lang_v2`).
- **Global Top-Bar Search:** Keyboard-accessible search across programs, lessons, developer paths, updates, and resources.
- **URL Hash Routing & HMIS Embed Support:** Deep-linkable `#/` hashes for every page and lesson step (supporting browser Back/Forward) plus `postMessage` route synchronization for embedding inside `https://hmis.gov.la`.
- **Interactive Lesson Player:** Collapsible numbered step rail, progress bar, branching decision points (*Patient Found* vs. *Patient Not Found* in CHR), click-to-enlarge screenshot lightbox, and a built-in Chrome Split View video tip (`split-view-guide.mp4`).
- **Interactive Data-Use Exercises:** Unscored comprehension checkpoints, guided finding-note builder, and pre-sharing checklists inside the PDO 3 and PDO 4 dashboard lessons.

## Folder structure

```text
dhis2-e-portal/
├── index.html                 # Complete portal (styles, translations, lessons, routing)
├── README.md
└── assets/
    ├── disease surveillance/
    │   ├── data-entry/
    │   │   ├── communicable Disease(codes 1–18)/
    │   │   ├── malaria Case Report(code 19)/
    │   │   ├── weekly completeness/
    │   │   └── zero case/
    │   ├── data-analysis/
    │   │   └── communicable Disease(codes 1–18)/
    │   └── standard-report/
    │       └── communicable Disease(codes 1–18)/
    ├── mch/
    │   ├── data-entry/
    │   │   ├── anc/
    │   │   └── delivery/
    │   │       ├── mother-data-entry/
    │   │       └── infant-data-entry/
    │   ├── data-analysis/
    │   │   ├── anc/
    │   │   ├── delivery/
    │   │   └── Result Framework Dashboard/
    │   │       ├── pdo3/
    │   │       └── pdo4/
    │   └── data-approval/
    │       └── mch2.1-data approval/
    ├── tutorials/
    │   └── split-view-guide.mp4
    └── images/
        └── background-image/
            └── dhis2-training-banner-background.jpeg
```

Screenshots and tutorial videos are stored as separate files rather than embedded in `index.html` to keep initial page loads fast on low-bandwidth connections. Each lesson module has its own subfolder under `assets/`.

## Image & media naming rules

Each lesson step points to a `.png` file matching its step/screenshot ID. Paths and filenames are **case-sensitive** on GitHub Pages and must match `index.html` exactly:

- **Surveillance — Communicable Disease (1–18):** `assets/disease surveillance/data-entry/communicable Disease(codes 1–18)/SUR-DE-001.png`, `SUR-DE-010A-01.png`, etc.
- **Surveillance — Malaria (19):** `assets/disease surveillance/data-entry/malaria Case Report(code 19)/SUR-DE-MAL-001.png`, `SUR-DE-MAL-010A-01.png`, etc.
- **Surveillance — Zero Case Report:** `assets/disease surveillance/data-entry/zero case/SUR-DE-ZCR-001.png`, etc.
- **Surveillance — Weekly Completeness:** `assets/disease surveillance/data-entry/weekly completeness/SUR-DE-WR-001.png`, etc.
- **Surveillance — Data Analysis:** `assets/disease surveillance/data-analysis/communicable Disease(codes 1–18)/SUR-DA-001.png`, `SUR-DA-008-01.png`, etc.
- **Surveillance — Standard Report:** `assets/disease surveillance/standard-report/communicable Disease(codes 1–18)/SUR-SR-001.png`, `SUR-SR-009-01.png`, etc.
- **MCH — ANC Data Entry:** `assets/mch/data-entry/anc/MCH-ANC-DE-001.png`, `MCH-ANC-DE-010A-01.png`, etc. *(Note: step IDs are `MCH-ANC-001`, while image files use `MCH-ANC-DE-001.png`.)*
- **MCH — Delivery Mother Data Entry:** `assets/mch/data-entry/delivery/mother-data-entry/MCH-DR-MT-001.png`, `MCH-DR-MT-010A-01.png`, etc.
- **MCH — Delivery Infant Data Entry:** `assets/mch/data-entry/delivery/infant-data-entry/MCH-DR-IF-001.png`, etc.
- **MCH — ANC Data Analysis:** `assets/mch/data-analysis/anc/MCH-ANC-DA-001.png`, `MCH-ANC-DA-008-01.png`, etc.
- **MCH — Delivery Data Analysis:** `assets/mch/data-analysis/delivery/MCH-DR-DA-001.png`, `MCH-DR-DA-008-01.png`, etc.
- **MCH — Result Framework Dashboard (PDO 3):** `assets/mch/data-analysis/Result Framework Dashboard/pdo3/MCH-PDO3-DA-001.png` through `MCH-PDO3-DA-013.png`. *(Practice/follow-up steps, optional ANC step `017`, and completion screens do not load screenshots.)*
- **MCH — Result Framework Dashboard (PDO 4):** `assets/mch/data-analysis/Result Framework Dashboard/pdo4/MCH-PDO4-DA-001.png` through `MCH-PDO4-DA-013.png`. *(Practice/follow-up steps and completion screens do not load screenshots.)*
- **MCH — Data Approval (v2.1):** `assets/mch/data-approval/mch2.1-data approval/MCH-DAPR-001.png`, `MCH-DAPR-007-01.png`, etc.
- **Split View Tutorial Video:** `assets/tutorials/split-view-guide.mp4`

The final "Lesson Completed" step of each lesson (and interactive practice steps in PDO 3 / PDO 4) intentionally has no screenshot (`null`).

If a step shows a missing-image message, check three things:
1. The image exists in the exact folder path expected by `index.html`.
2. The filename and `.png` extension match the exact case (e.g., `.png` vs `.PNG`).
3. The image file was committed and pushed to GitHub.

## Content register

Lesson steps are prepared in the **DHIS2 E-Portal Content Register** (Excel) and translation workbooks. Each row specifies a Content ID, program, learning area, lesson, step title, screenshot ID, and bilingual (English and Lao) instruction text.

> **Tip:** Format the Step ID column as **Text** in Excel so values like `08-01` or `9-1` are not automatically converted into dates.

## Run locally

Open `index.html` directly in any modern browser, or serve the folder over a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Add or update a lesson

1. Prepare the lesson steps (titles, instructions, and screenshot IDs) in English and Lao in the content register.
2. Save the `.png` screenshots in the lesson's folder under `assets/`, named exactly as specified.
3. Add the step data, translations, search index entry, router lesson key, and module card to `index.html`.
4. Commit `index.html` and the new images together to `main` and push to GitHub.
5. Wait 1–3 minutes for the GitHub Pages **Actions** build to finish, then hard-refresh (`Ctrl+Shift+R` or `Cmd+Shift+R`) to verify.

## Deployment (GitHub Pages)

The portal is deployed directly from the `main` branch root folder:

- Repository **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: **main**, folder **/ (root)**

The public URL follows `https://<owner>.github.io/<repository>/`. Keep the repository free of credentials or sensitive health data, as GitHub Pages repositories on free accounts are public.

## Notes

- **Frontend-only:** No user accounts, server-side analytics, or personal health data are stored by this portal. Draft notes typed into PDO practice forms stay in memory for that step only and are never saved or transmitted.
- **Translations:** Lao translations are synchronized with the project translation workbook and should be reviewed by a native Lao speaker when new modules are added.
- **External links:** Google Drive folders, Google Sheets indicator registers, OpenProject SOPs, YouTube tutorials, and official DHIS2 documentation open in a new tab and depend on external availability.