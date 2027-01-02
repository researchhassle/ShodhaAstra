# 🔬 ShodhaAstra

### All-in-One Scientific Laboratory Calculator Suite

ShodhaAstra brings frequently used wet-lab calculations and quick bench utilities into one fast, 100% browser-based workspace. It is designed for researchers, laboratory professionals, life-science students, pharmacologists, and experimental scientists working with solutions, dilutions, formulations, buffers, cell cultures, PCR/qPCR master mixes, dose-response curves, plate maps, labels, and electrophoresis gel ladders.

![Live on GitHub Pages](https://img.shields.io/badge/Live-GitHub%20Pages-4f46e5?style=flat-square&logo=github)
![Client-Side](https://img.shields.io/badge/100%25-Client--Side-059669?style=flat-square)
![Offline PWA](https://img.shields.io/badge/Offline-PWA%20Ready-0891b2?style=flat-square)
![Mobile & Dark Mode](https://img.shields.io/badge/Mobile%20%26-Dark%20Mode-334155?style=flat-square)
![Zero Ads](https://img.shields.io/badge/Ads-None%20%2F%20Free-d97706?style=flat-square)

🌐 **[Open ShodhaAstra](https://researchhassle.github.io/ShodhaAstra/)**

![ShodhaAstra - All-in-One Workbench](screenshots/00-home-workbench.png)

> *ShodhaAstra features **10 top-level tabs**: the **Workbench** (hosting the 9 merged **Lab Tools & Bench Utilities**) plus **9 dedicated full-width calculator tabs**.*

---

## ⚡ At a Glance

| Category | Included |
| :--- | :--- |
| **Bench Utilities (Workbench)** | 9 integrated sub-tools (`DNA / RNA`, `Primer Tm`, `Antibody & BCA`, `Centrifuge & Culture`, `96-Well Plate`, `IC₅₀ Plotter`, `Unit Converter`, `Bench Timers`, `Bottle Label`) |
| **Buffer Recipe Book** | **191 formulations** across 17 workflow categories with live scaling & PDF export |
| **Electrophoresis Ladders** | **14 ladders** (7 DNA, 3 RNA, 4 Protein) with band preview, comparison & calibration curve |
| **MasterMix Presets** | **11 editable presets** (PCR, qPCR, ddPCR, RT-qPCR, cDNA, NGS) + custom saved presets |
| **Neubauer Counter** | Local 4-corner cell counting, floating Detection drawer & seeding for 4- to 1536-well plates |
| **Privacy & Portability** | 100% client-side, zero uploads, offline PWA (`manifest.json` + `sw.js`), mobile & dark mode |

### Common Lab Workflows

- **Planning a qPCR plate?** Design wells in [`96-Well Plate`](#labtools) → click **`Send Count → MasterMix`**.
- **Preparing a buffer?** Search or pick a popular chip in [`Buffers`](#buffers) → scale volume → **`Save as PDF`**.
- **Checking a gel or PCR band?** Open [`Ladders`](#electrophoresis) → type expected sizes in **`Preview my band(s)`**.
- **Counting & seeding cells?** Load 4 corners in [`Neubauer`](#neubauer) → switch to **`Seeding`** → export PDF report.

---

## ✨ What's New

- 🛠️ **New merged `Lab Tools & Bench Utilities` on Workbench (9 sub-tools):** `DNA / RNA`, `Primer Tm`, `Antibody & BCA`, `Centrifuge & Culture`, `96-Well Plate`, `IC₅₀ Plotter`, `Unit Converter`, `Bench Timers`, and `Bottle Label`. See [Workbench](#labtools).
- 🧬 **Electrophoresis Ladder Reference upgraded:** Added **`Preview my band(s)`** sample overlays, **`+ Compare`** side-by-side shared log₁₀ axis comparison (2-3 ladders), **`Size Estimator`** (`log₁₀` calibration curve + R²), **`Gel view`** toggle (`Dark`, `Inverted`, `UV Blue`), recommended gel % badges, and automatic dark-mode sync. See [Tool 9](#electrophoresis).
- 🧴 **Buffer Recipe Book reorganized (191 formulations):** Serial numbers removed and grouped into **17 workflow-based categories**, with **Popular** quick-pick pills, a **Category Filter** dropdown, live scaled **Making** steps, **Copy Reagent Table**, and **Save as PDF**.
- 🧬 **MasterMix upgrades:** Added control reaction chips (`+1 NTC`, `+1 Pos`, `+1 No-RT`), cycler-aware **ROX selector**, **custom saved presets** (browser storage), `U/rxn` display alongside `U/µL`, and updated ddPCR primer volume (`1.98 µL` for exact `900 nM` in `22 µL`).
- 🔬 **Neubauer Counter polish:** Floating dark **`⚙ Detection`** drawer inside the stage, 3-tab sidebar (`Count | Seeding | Report`), bold red warnings / bold green sufficient-volume checks, and mobile vertical stack layout.
- 📱 **Mobile & Dark Mode optimized:** Swipeable sub-tabs on phones, touch-friendly controls, `16px` mobile inputs to prevent iOS Safari auto-zoom, and persisted light/dark mode across the suite and embedded Ladders page.
- ⚡ **Offline PWA support:** Added `manifest.json` and `sw.js` service worker caching for reliable bench use.
- ☕ **Enhanced Buy Me a Coffee (UPI) page:** Animated filling coffee beaker, lab-themed tiers, live QR amount caption, open-science trust strip, and a **Share ShodhaAstra** button.

---

## 🧰 Tools Overview

<a id="labtools"></a>

### 0. 🛠️ Workbench: Lab Tools & Bench Utilities *(9 sub-tools)*

The **Workbench** tab brings 9 everyday bench tools together in one clean, swipeable sub-tab panel:

- **DNA / RNA:**
  - *Nucleic Acid Converter:* `ng/µL ⇄ nM ⇄ copies/µL`, total mass, and approximate MW for `dsDNA`, `ssDNA`, and `RNA`.
  - *Nanodrop Purity Checker:* Dedicated **`DNA` / `RNA` toggle** with color-coded `A260/A280` and `A260/A230` status cards.
  - *Ligation / Gibson Insert:Vector Molar Ratio:* Dynamic ratio chips (`1:1`, `2:1`, `3:1`, `5:1`), total `fmol` / `pmol`, input validation, and context-aware Ligation vs. Gibson guidance.
- **Primer Tm:** Sequence analyzer (`length`, `GC%`, `Basic Tm`, `Salt-adjusted Tm`, anhydrous ssDNA `MW`), non-ATGC character warnings, oligo resuspension calculator (`µL` to add for target `µM`), and quick 3′-clamp / GC QC hints.
- **Antibody & BCA:**
  - *Antibody Dilution Helper:* Final volume, dynamic ratio chips (`1:500` to `1:10000`), copy button, and `<1 µL` intermediate-dilution pipetting tips.
  - *Protein Gel Loading (BCA / Bradford → SDS-PAGE):* Calculates lysate, buffer/water, and loading dye volumes per lane plus a BSA standard curve table.
- **Centrifuge & Culture:** `RPM ⇄ RCF (×g)` converter (radius-aware), cell population doubling time calculator, and antibiotic/media working stock quick-calc.
- **96-Well Plate:** Interactive click-or-drag plate map displaying `A1`-`H12`, inline-editable brush labels, **add custom brushes + live colour picker**, auto-contrasting well text, KPI counts, **Send Count → MasterMix**, **Export CSV**, and **Export PDF** (color-coded landscape sheet).
- **IC₅₀ Plotter:** Labeled spreadsheet table supporting direct Excel/Sheets multi-row paste (up to 3 replicates), units (`nM`, `µM`, `mM`, `ng/mL`, `µg/mL`, `mg/mL`), sort/normalize/sample-curve actions, labeled `log₁₀` SVG curve, and **Export Report / PDF**.
- **Unit Converter:** Temperature (`°C ⇄ °F ⇄ K`), mass (`Da ⇄ kDa`), concentration (`mg/mL ⇄ % w/v ⇄ mM`), and approximate `OD₆₀₀ → E. coli cells/mL`.
- **Bench Timers:** 3 parallel countdown timers with separate **Min** and **Sec** inputs, progress bars, and Web Audio chime alerts.
- **Bottle Label:** Printable reagent labels with **5 clickable container mockup buttons** (`Cryo 2 mL`, `Tube 15 mL`, `Tube 50 mL`, `Bottle 500 mL`, `Bottle 1000 mL`), custom `cm` dimensions, copies per print, type-aware space-filling typography, and exact 1:1 **A4 print sheet** layout with cut guides.

<a id="molarity"></a>

### 1. 🧪 Molarity & Solution Preparation Suite

![Molarity & Solution Preparation Suite](screenshots/01-molarity.png)

- Calculate solute mass from molarity, volume, and molecular weight.
- Calculate solution volume from solute mass and concentration.
- Calculate molarity from solute mass, molecular weight, and volume.
- Calculate stock dilution volumes using `C₁V₁ = C₂V₂`.
- Multi-unit support (`M`, `mM`, `µM`, `nM`; `L`, `mL`, `µL`; `g`, `mg`, `µg`).
- ⚡ **Quick Reagent MW Preset** dropdown for NaCl, D-glucose, Tris base, Tris-HCl, EDTA disodium 2H₂O, SDS, DTT, DMSO, and ampicillin.
- Copy any result with one click; the worked formula is shown under each result.

**Equations:** `m = M × V × MW` · `V = m / (M × MW)` · `M = m / (MW × V)` · `C₁V₁ = C₂V₂`

<a id="moles"></a>

### 2. ⚖️ Moles ⇄ Grams Molecular Converter

![Moles ⇄ Grams Molecular Converter](screenshots/02-moles-grams.png)

Convert between mass and amount of substance using molecular weight, with dynamic mass/molar unit switching and a unit-prefix breakdown (`fmol → mol`).

- `n = m / MW` · `m = n × MW`

<a id="dilutions"></a>

### 3. 🧫 Dilutions & Multi-Step Serial Dilution Matrix

![Dilutions & Multi-Step Serial Dilution Matrix](screenshots/03-dilutions.png)

Plan concentration gradients for laboratory assays and experimental workflows.

- Set initial stock concentration (mass/volume or molar units), dilution factor (`2×`, `3×`, `10×` presets or custom), number of steps, and final volume per well.
- View calculated concentrations, `log₁₀` values, animated tube-series visualization, and pipetting instructions (one-click copy).

<a id="invivo"></a>

### 4. 🐁 In Vivo Formulation & Animal Dosing Calculator

![In Vivo Formulation & Animal Dosing Calculator](screenshots/04-invivo.png)

Estimate drug and formulation requirements for experimental animal dosing.

- Enter dose, animal body weight, dosing volume, and number of animals to compute working concentration, total drug mass, and formulation volume.
- Configure solvent ratios (`DMSO`, `PEG300`, `Tween 80`, saline/water; `0%` supported cleanly with `>100%` ratio validation) and view sequential preparation steps.

> ⚠️ Add the aqueous phase last and dropwise while vortexing; ensure complete clarity before moving to the next solvent.

<a id="formula-mw"></a>

### 5. 🧬 Chemical Formula & Molecular Weight Engine

![Chemical Formula & Molecular Weight Engine](screenshots/05-formula-mw.png)

Calculate formula weight and elemental composition from chemical formulas (including parentheses and hydrate notation, with unmatched-parenthesis validation).

Examples: `NaCl`, `C6H12O6`, `CuSO4*5H2O`, `(NH4)2SO4`, and `C4H11NO3` (Tris).

<a id="buffers"></a>

### 6. 🧴 Standard Buffer & Solution Recipe Book

![Standard Buffer & Solution Recipe Book](screenshots/06-buffer-recipes.png)

Scale **191 laboratory buffer formulations** across **17 workflow-based categories** (no serial numbers).

- Search by name or reagent, filter by category, or jump straight to **Popular** quick-pick pills (`1X PBS`, `10X TBS`, `1 M Tris-HCl`, `50X TAE`, `10X TBE`, `1X RIPA`, `10X SDS-PAGE`).
- Single volume scaler (`100 mL` to `10 L`) updates the live **Making** instructions and scaled reagent weighing table together.
- **Copy Reagent Table** or **Save as PDF** for your lab notebook.

> **Rule of thumb:** Any buffer whose **Storage & Safety** line names a hazard must be prepared/disposed of in a **certified fume hood with appropriate PPE**, and waste routed through institutional hazardous-waste streams - never down the drain.

<a id="neubauer"></a>

### 7. 🔬 Neubauer Counter & Cell Seeding Calculator

![Neubauer Counter with demo images loaded](screenshots/07-neubauer.png)

Count unstained animal-cell suspension images from the four large corner squares of an Improved Neubauer chamber. Processing runs 100% locally in your browser.

- Upload 4 images (`TL`, `TR`, `BL`, `BR`) or click **Load Demo**.
- Auto-detect cells with optional manual adjustments (`Count +/−`, `Adjust Square`, `Pan`, `Auto Grid`, `Full Frame`, `Box → All`, `Fit`, `Undo`).
- Floating dark **`⚙ Detection`** drawer inside the counting stage keeps the workspace uncluttered.
- 3-tab sidebar: **`Count` | `Seeding` | `Report`**, with bold red warnings and bold green sufficient-volume checks.
- Seeding calculator supports **4-, 6-, 12-, 24-, 48-, 96-, 384-, and 1536-well plates** (by cells/well or cells/cm²).
- Export a printable **PDF Report** with annotated images, count details, detection settings, and seeding calculations.

**Counting equations:** `Cells/mL = (sum ÷ included squares) × DF × 10⁴` · `Total cells = cells/mL × total suspension volume (mL)`

<a id="mastermix"></a>

### 8. 🧬 MasterMix - PCR, qPCR, cDNA & NGS Master Mix Calculator

![MasterMix - PCR & qPCR Master Mix Calculator](screenshots/08-mastermix.png)

Build editable reaction recipes and scale shared reagents across a batch.

- **11 editable presets:** standard, hot-start, high-fidelity, multiplex, and direct/blood PCR; SYBR Green and TaqMan probe qPCR; digital PCR (`ddPCR`); one-step RT-qPCR; cDNA synthesis; and NGS library amplification.
- **Control reaction chips** (`+1 NTC`, `+1 Pos`, `+1 No-RT`), **cycler-aware ROX selector** (`No ROX` / `Low-ROX 0.1×` / `High-ROX 1×`), and **Save / Delete custom presets** stored locally in your browser.
- Supports `U/rxn` display alongside `U/µL`, live batch totals, reagent check-off, responsive card layout on phones, **Copy for spreadsheet**, **Copy checklist**, **Export CSV**, and **Print / Save as PDF**.

<a id="electrophoresis"></a>

### 9. 🧬 Electrophoresis Ladder Reference

![Electrophoresis Ladder Reference - DNA ladders with log-scale band maps and simulated gel lanes](screenshots/09-electrophoresis.png)

A visual band-size reference loaded in its own tab from `electrophoresis-ladder.html` (also bookmarkable directly).

- **14 ladders:** **All (14) · DNA (7) · RNA (3) · Protein (4)** with log-scaled band maps, simulated gel lanes, and recommended gel % badges.
- **Find a band:** Type a size (e.g., `750`, `1.5 kb`, `100 kDa`) to dim non-matching ladders and highlight hits.
- **Preview my band(s):** Overlay one or multiple expected band sizes (e.g., `650` or `2400, 1100, 450`) directly on matching log-scaled band maps.
- **Side-by-side comparison:** Click **`+ Compare`** on 2-3 ladders (same unit) to view them aligned on one shared `log₁₀` axis.
- **Gel Photo Size Estimator:** Enter migration distances (`mm` or `px`) for 2+ ladder bands plus an unknown band to get the estimated size, **R²**, and a live `log₁₀` regression curve.
- **Gel view toggle:** Switch simulated gel images between **Dark**, **Inverted** (journal style), and **UV Blue**.
- **Dark mode sync & deep links:** Mirrors ShodhaAstra's light/dark toggle automatically and supports direct ladder links (e.g., `#dna50`, `#dna1k`, `#prot_180`).

> Band positions are log-scaled and gel lanes are simulations to aid orientation. Always confirm band sizes and reference bands against your ladder manufacturer's datasheet.

---

## 🎯 Who Can Benefit?

- Research scientists and laboratory researchers
- Microbiologists, molecular biologists, and biochemists
- Biotechnology and drug discovery researchers
- Pharmacologists and preclinical researchers
- Undergraduate and postgraduate science students
- Academic institutions and research laboratories

## 🚀 Getting Started

1. Open the **[live application](https://researchhassle.github.io/ShodhaAstra/)** in a browser.
2. Start right on the **Workbench** (9 quick bench tools), or select a dedicated calculator from the top navigation.
3. Enter your experimental parameters and verify units.
4. Review the result and independently verify critical calculations before bench work.

## 🔒 Privacy, Offline PWA & Browser-Based Design

- **100% client-side:** Calculations, cell counting, dose-response plotting, plate maps, and label printing run locally in your browser - no data, images, or recipes are uploaded to a server.
- **Offline-ready:** Includes a web app manifest (`manifest.json`) and service worker (`sw.js`) for caching the core app shell.
- **Local persistence:** Theme preference, MasterMix custom presets/settings, and Neubauer session logs are stored only in your browser.

## 🧮 Scientific Accuracy & Responsible Use

ShodhaAstra is a computational aid, not a substitute for experimental validation, professional judgment, institutional SOPs, or approved protocols.

- Verify chemical formulas, molecular weights, and units before preparing solutions.
- Validate dilution schemes before transferring experimental samples.
- Independently review animal dosing, solvent compatibility, and preparation instructions; follow institutional and animal ethics requirements.
- Review automated cell detections, counting boundaries, and seeding assumptions against your plate manufacturer's specifications.
- Verify MasterMix presets, primer Tm values (Basic/Howley approximations vs. nearest-neighbor SantaLucia Tm), and reagent concentrations against your kit protocol.
- Treat electrophoresis band maps as log-scaled approximations and PDF reports as user-generated session snapshots, **not tamper-evident audit trails or validated regulated records**.

## ☕ Support the Project

If ShodhaAstra saves you time at the bench, consider supporting its continued development via the **Buy Me a Coffee** tab in the app (UPI amounts from ₹20 or any custom amount, no account required) - or help for free by clicking **Share ShodhaAstra** with your lab. Thank you!

## 📜 License

All rights reserved unless a `LICENSE` file is added to this repository. Refer to the repository root for current terms of use and distribution.

---

## 🔬 Project Information

- **Project:** ShodhaAstra - All-in-One Science Lab Calculator Suite
- **Live application:** [https://researchhassle.github.io/ShodhaAstra/](https://researchhassle.github.io/ShodhaAstra/)
- **GitHub repository:** [https://github.com/researchhassle/ShodhaAstra](https://github.com/researchhassle/ShodhaAstra)
- **Developed by:** [Ram Bharti, PhD](https://www.linkedin.com/in/ram-bharti-phd-754921405/)

*Built for science. Designed for researchers.*
