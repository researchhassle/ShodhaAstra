# 🔬 ShodhaAstra

### All-in-One Scientific Laboratory Calculator Suite

ShodhaAstra brings frequently used wet-lab calculations into one browser-based workspace. It is designed for researchers, laboratory professionals, life-science students, pharmacologists, and experimental scientists working with solutions, dilutions, formulations, buffers, cell cultures, PCR/qPCR master mixes, and electrophoresis gel ladders.

🌐 **[Open ShodhaAstra](https://researchhassle.github.io/ShodhaAstra/)**

![ShodhaAstra - All-in-One Workbench](screenshots/00-home-workbench.png)

> *The All-in-One Workbench (above) shows seven tools together. The Neubauer Counter and the new **Electrophoresis Ladder Reference** each have their own dedicated tab.*

---

## 📑 Table of Contents

- [✨ What's New](#-whats-new)
- [🧰 Tools](#-tools)
  - [1. 🧪 Molarity & Solution Preparation Suite](#molarity)
  - [2. ⚖️ Moles ⇄ Grams Molecular Converter](#moles)
  - [3. 🧫 Dilutions & Multi-Step Serial Dilution Matrix](#dilutions)
  - [4. 🐁 In Vivo Formulation & Animal Dosing Calculator](#invivo)
  - [5. 🧬 Chemical Formula & Molecular Weight Engine](#formula-mw)
  - [6. 🧴 Standard Buffer & Solution Recipe Book](#buffers)
  - [7. 🔬 Neubauer Counter & Cell Seeding Calculator](#neubauer)
  - [8. 🧬 MasterMix - PCR, qPCR, cDNA & NGS Calculator](#mastermix)
  - [9. 🧬 Electrophoresis Ladder Reference *(new)*](#electrophoresis)
- [🎯 Who Can Benefit?](#-who-can-benefit)
- [🚀 Getting Started](#-getting-started)
- [🧮 Scientific Accuracy & Responsible Use](#-scientific-accuracy--responsible-use)
- [☕ Support the Project](#-support-the-project)
- [📜 License](#-license)

> 📸 **Screenshots:** A screenshot of the live interface is included under each tool below, captured from [the live website](https://researchhassle.github.io/ShodhaAstra/).

---

## ✨ What's New

- 🆕 **New tool - Electrophoresis Ladder Reference:** Log-scaled band maps and simulated gel lanes for **14 common ladders** (7 DNA, 3 RNA, and 4 protein), with category filters, a "Find a band" size search, highlighted reference bands, and copyable deep links to any ladder. See [Tool 9](#electrophoresis).
- 🧴 **Buffer Recipe Book expanded to 191 formulations:** Searchable by name, category, or number; a single volume scaler drives the live "Making" steps, the scaled reagent weighing table, **Copy Reagent Table**, and the new **Save as PDF** option.
- ⚡ **Quick Reagent MW presets in Molarity:** One-click molecular weights for NaCl, D-glucose, Tris base, Tris-HCl, EDTA disodium dihydrate, SDS, DTT, DMSO, and ampicillin.
- 🔬 **Neubauer Counter demo:** Explore the counter instantly with **Load Demo** (built-in phase-contrast corners) before uploading your own images, with per-corner counts, average, and spread (CV) quality badges.
- 🌗 **Light / dark theme toggle** in the header, plus a streamlined **Buy Me a Coffee (UPI)** support page.

---

## 🧰 Tools

ShodhaAstra includes **nine specialised tools**: seven calculators are available together in the All-in-One Workbench, while the Neubauer Counter and the Electrophoresis Ladder Reference each have their own tab.

<a id="molarity"></a>

### 1. 🧪 Molarity & Solution Preparation Suite

![Molarity & Solution Preparation Suite](screenshots/01-molarity.png)

- Calculate solute mass from molarity, volume, and molecular weight.
- Calculate solution volume from solute mass and concentration.
- Calculate molarity from solute mass, molecular weight, and volume.
- Calculate stock dilution volumes using the dilution equation.
- Work with common concentration and volume units (M, mM, µM, nM; L, mL, µL; g, mg, µg).
- ⚡ **Quick Reagent MW Preset** dropdown for nine common reagents: NaCl (58.44), D-glucose (180.16), Tris base (121.14), Tris-HCl (157.60), EDTA disodium 2H₂O (372.24), SDS (288.38), DTT (154.25), DMSO (78.13), and ampicillin (349.41).
- Copy any result with one click; the worked formula is shown under each result.

**Equations**

- Mass: `m = M × V × MW`
- Volume: `V = m / (M × MW)`
- Molarity: `M = m / (MW × V)`
- Dilution: `C₁V₁ = C₂V₂`

Use consistent units: for the first three equations, mass is in grams, volume in litres, molarity in mol/L, and molecular weight in g/mol.

<a id="moles"></a>

### 2. ⚖️ Moles ⇄ Grams Molecular Converter

![Moles ⇄ Grams Molecular Converter](screenshots/02-moles-grams.png)

Convert between mass and amount of substance using molecular weight, with flexible input units and a unit-prefix breakdown (fmol → mol).

- Moles: `n = m / MW`
- Mass: `m = n × MW`

<a id="dilutions"></a>

### 3. 🧫 Dilutions & Multi-Step Serial Dilution Matrix

![Dilutions & Multi-Step Serial Dilution Matrix](screenshots/03-dilutions.png)

Plan concentration gradients for laboratory assays and experimental workflows.

- Set the initial stock concentration (mass/volume or molar units), dilution factor, number of steps, and final volume per well.
- Use 2×, 3×, and 10× dilution presets or enter a custom factor.
- View calculated concentrations, log₁₀ values, a tube-series visualisation, and pipetting guidance.
- Copy the generated pipetting instructions.

<a id="invivo"></a>

### 4. 🐁 In Vivo Formulation & Animal Dosing Calculator

![In Vivo Formulation & Animal Dosing Calculator](screenshots/04-invivo.png)

Estimate drug and formulation requirements for experimental animal dosing.

- Enter dose, animal body weight, dosing volume, and number of animals.
- Calculate working concentration, total drug mass, and formulation volume.
- Configure solvent ratios and view DMSO master-stock and sequential preparation guidance.
- Work with DMSO, PEG300, Tween 80, and saline or double-distilled water.
- Copy the sequential addition steps for your bench notes.

> ⚠️ Add the aqueous phase last and dropwise while vortexing; ensure complete clarity before moving to the next solvent.

<a id="formula-mw"></a>

### 5. 🧬 Chemical Formula & Molecular Weight Engine

![Chemical Formula & Molecular Weight Engine](screenshots/05-formula-mw.png)

Calculate formula weight and elemental composition from chemical formulas.

- Parse formulas containing parentheses and hydrate notation.
- View element counts, mass contributions, and mass percentages.
- Copy the calculated molecular weight.

Examples: `NaCl`, `C6H12O6`, `CuSO4*5H2O`, `(NH4)2SO4`, and `C4H11NO3` (Tris).

<a id="buffers"></a>

### 6. 🧴 Standard Buffer & Solution Recipe Book

![Standard Buffer & Solution Recipe Book](screenshots/06-buffer-recipes.png)

Scale selected laboratory buffer recipes to the desired preparation volume.

- **191 formulations** - search by name, category, or number (e.g. PBS, TBS/TBST, DPBS, HBSS, 1 M Tris-HCl, 50X TAE, 10X TBE, 1X RIPA, 10X SDS-PAGE running buffer, TE, plasmid-miniprep buffers, Laemmli sample buffer, Western blocking/stripping buffers, loading dyes, and more).
- Use volume presets from 100 mL to 10 L, step the volume up/down, or adjust it directly - every number below updates together.
- View step-by-step **Making** instructions with the scaled masses/volumes highlighted, a scaled reagent weighing table (working concentration, base amount, scaled amount), preparation notes, and source constituents/alternatives.
- Copy the reagent table or **Save as PDF** for your lab notebook.

> **Rule of thumb:** Any buffer whose **Storage & Safety** line names a hazard must be prepared/disposed of in a **certified fume hood with appropriate PPE**, and waste routed through institutional hazardous-waste streams - never down the drain.

<a id="neubauer"></a>

### 7. 🔬 Neubauer Counter & Cell Seeding Calculator

![Neubauer Counter with demo images loaded](screenshots/07-neubauer.png)

Count unstained animal-cell suspension images from the four large corner squares of an Improved Neubauer chamber. Image processing runs locally in the browser - nothing is uploaded. *(Screenshot shows the built-in Load Demo images.)*

- Upload four separate images: top-left, top-right, bottom-left, and bottom-right - or click **Load Demo** to explore with sample images first.
- Automatically detect cells and review or manually adjust markers and counting regions (Count +/−, Adjust Square, Pan, Auto Grid, Full Frame, Undo).
- Apply the top/left inclusion and bottom/right exclusion rule when enabled.
- See per-corner counts (TL/TR/BL/BR), the average, and spread/CV quality badges at a glance.
- Calculate cell concentration and total cells using the dilution factor and entered total suspension volume.
- Plan seeding by cells per well or cells per cm² for **4-, 6-, 12-, 24-, 48-, 96-, 384-, and 1536-well plates**.
- Enter the well count, final volume, optional growth area, and extra mixture percentage; view required cell suspension and medium.
- Export a detailed printable report, including annotated images, count details, detection settings, and the current seeding calculation. Choose **Print / Save as PDF** in the report window.
- Save count summaries in the browser's session log, and copy results to the clipboard.

**Counting equations**

For the included large corner squares of an Improved Neubauer chamber (1 mm² per square, 0.1 mm depth):

- `Cells/mL = (sum of counts ÷ number of included squares) × dilution factor × 10⁴`
- `Total cells = cells/mL × total suspension volume (mL)`

The calculator can display a preliminary result with fewer than four included corners. Review all four corners and manually verify detections before using results. Enter the **entire available suspension volume**, not only the volume loaded onto the chamber. Plate growth areas and working volumes vary by manufacturer and must be verified.

<a id="mastermix"></a>

### 8. 🧬 MasterMix - PCR, qPCR, cDNA & NGS Master Mix Calculator

![MasterMix - PCR & qPCR Master Mix Calculator](screenshots/08-mastermix.png)

Build an editable reaction recipe, then scale shared reagents for a batch of reactions. MasterMix is available in the All-in-One Workbench and in its own navigation tab.

- Start with 11 editable presets: standard, hot-start, high-fidelity, multiplex and direct/blood PCR; SYBR Green and TaqMan probe qPCR; digital PCR; one-step RT-qPCR; cDNA synthesis; and NGS library amplification. Custom mixes are also supported.
- Set reaction count, final volume per reaction, separately added template or sample volume, and overage as a percentage or a number of extra reactions.
- Add, edit, or remove reagents; calculate stock-to-final concentrations and automatically fill the remaining shared-mix volume with the selected solvent.
- Review live batch totals and pipetting guidance, and tick off reagents as you work.
- Copy the worksheet as tab-separated data, export it as CSV, or print it. Use the browser's **Save as PDF** option if available.
- Recipes and run settings are saved locally in the browser when browser storage is available; nothing is uploaded.

**Master mix equations**

- Effective reactions: `reactions × (1 + overage % ÷ 100)`, or `reactions + extra reactions`.
- Reagent total: `volume per reaction × effective reactions`.
- Final concentration: `stock concentration × (reagent volume ÷ final reaction volume)`.
- Solvent fill: `final reaction volume − template volume − sum of shared reagent volumes`.

Presets are editable starting points, not validated protocols. Confirm reagent concentrations, magnesium, primer/probe ratios, enzyme requirements, and cycling conditions against the manufacturer's instructions and your laboratory SOP.

<a id="electrophoresis"></a>

### 9. 🧬 Electrophoresis Ladder Reference *(new)*

![Electrophoresis Ladder Reference - DNA ladders with log-scale band maps and simulated gel lanes](screenshots/09-electrophoresis.png)

A visual band-size reference for planning and interpreting gels, loaded in its own tab from `electrophoresis-ladder.html`.

- **14 ladders in total** - filter by category: **All (14) · DNA (7) · RNA (3) · Protein (4)**.
- **Find a band:** type a size (e.g. `750`, `1.5 kb`, `100 kDa`) to dim every ladder that doesn't contain that band.
- Each ladder card shows a **log-scaled band map** next to a **simulated gel lane**, with its size range, band count, and highlighted reference bands (which remain bold/easy to spot on a real gel).
- **DNA ladders** (agarose; PCR products, plasmid digests, cloning checks): 50 bp (50–1,500 bp, 17 bands), 100 bp (100–1,000 bp, 10 bands), 100 bp extended range (100–3,000 bp, 15 bands), 1 kb (250 bp–10 kb, 14 bands), 1 kb extended range (75 bp–20 kb, 15 bands), 1 kb, 0.5–10 kb (10 bands), and Lambda phage/HindIII digest (125 bp–23 kb, 8 bands).
- **RNA ladders** (denaturing formaldehyde/glyoxal gels): high range (200–6,000 nt, 8 bands), single-stranded RNA ladder (500–9,000 nt, 7 bands), and low range (100–1,000 nt, 8 bands).
- **Protein ladders** (SDS-PAGE / Western blot transfer checks): prestained (10–180 kDa, 10 bands), prestained wide (10–250 kDa, 9 bands), dual-colour prestained (10–250 kDa, 10 bands), and unstained protein marker (10–200 kDa, 12 bands).
- Every ladder has its own copyable deep link (e.g. `#dna50`, `#dna1k`, `#prot_180`) - share or bookmark the exact ladder you need.

> Band positions are log-scaled and the gel lanes are simulations to aid orientation. Always confirm band sizes and highlighted bands against your ladder manufacturer's datasheet.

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
2. Choose a calculator from the navigation, or use the All-in-One Workbench.
3. Enter the required experimental parameters and check the units.
4. Review the result and independently verify important calculations.

## 🔒 Privacy & Browser-Based Design

- **100% client-side and secure:** calculations, cell counting, and recipe scaling run in your browser - no data, images, or recipes are uploaded to a server.
- MasterMix recipes and Neubauer session summaries are stored only in your browser (when storage is available).

## 🧮 Scientific Accuracy & Responsible Use

ShodhaAstra is a computational aid, not a substitute for experimental validation, professional judgment, institutional standard operating procedures, or approved protocols.

- Verify chemical formulas, molecular weights, and units before preparing solutions.
- Validate dilution schemes before transferring experimental samples.
- Independently review animal dosing, solvent compatibility, and preparation instructions; follow institutional and animal ethics requirements.
- Review automated cell detections, counting boundaries, and seeding assumptions. Confirm plate specifications and suitability for your cell line.
- Verify MasterMix presets and reagent concentrations against your kit or protocol; do not treat presets as validated experimental conditions.
- Treat electrophoresis band maps as log-scaled approximations and simulated gel lanes as orientation aids - confirm against your ladder manufacturer's specifications.
- Treat PDF reports as user-generated session snapshots, **not tamper-evident audit trails or validated regulated records**. Retain original images and follow your laboratory's recordkeeping procedures.

## ☕ Support the Project

If ShodhaAstra is useful to your research or laboratory work, consider supporting its continued development through the **Buy Me a Coffee** option in the application (UPI amounts from ₹20, or any custom amount - no account needed). Keeping ShodhaAstra free and ad-free is possible because of supporters like you. Thank you!

## 📜 License

Refer to the repository's `LICENSE` file, if provided, for the applicable terms of use and distribution.

---

## 🔬 Project Information

- **Project:** ShodhaAstra - All-in-One Science Lab Calculator Suite
- **Live application:** [https://researchhassle.github.io/ShodhaAstra/](https://researchhassle.github.io/ShodhaAstra/)
- **GitHub repository:** [https://github.com/researchhassle/ShodhaAstra](https://github.com/researchhassle/ShodhaAstra)
- **Developed by:** [Ram Bharti, PhD](https://www.linkedin.com/in/ram-bharti-phd-754921405/)

*Built for science. Designed for researchers.*
