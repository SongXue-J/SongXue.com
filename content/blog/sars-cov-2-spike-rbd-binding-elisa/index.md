---
title: "Indirect ELISA for Detecting Antibody Binding to the SARS-CoV-2 Spike RBD"
date: 2026-09-03
categories: ["protocols"]
tags:
- SARS-CoV-2
- ELISA
- Antibody Binding
description: "An indirect ELISA using SARS-CoV-2 Spike RBD as the coating antigen: coating, blocking, serial primary-antibody dilution, HRP-conjugated secondary antibody, and ABTS detection read at 405 nm, for assessing the binding of serum or monoclonal antibodies to RBD."
---

{{< callout type="error" emoji="🤖" >}}
**AI disclosure**: The outline of this article was determined by the author. AI tools (Claude and DeepSeek) assisted with drafting the original manuscript and with the Chinese–English translation and formatting. The author has reviewed all content and takes final responsibility for its accuracy.
{{< /callout >}}

This article summarizes an indirect ELISA protocol that uses the recombinant SARS-CoV-2 Spike receptor-binding domain (RBD) as the coating antigen to assess the binding strength and titer of serum or monoclonal antibodies against RBD.

The main workflow and principle are as follows: after the antigen is coated onto a 96-well plate, blocking solution, serially diluted primary antibody (serum or antibody), and HRP-labeled anti-human IgG secondary antibody are added in sequence, followed by color development with ABTS substrate and absorbance reading at 405 nm.

<!--more-->

> [!NOTE]
> This article uses the detection of human serum IgG binding as an example (the secondary antibody is anti-human IgG-HRP). If the primary antibody is mouse or another species, simply replace the secondary antibody with the corresponding anti-species secondary antibody; the rest of the procedure is unchanged.

---

## 1. Principles and Design Considerations

Indirect ELISA uses hierarchical amplification—"coated antigen → primary antibody (test antibody) binding → enzyme-labeled secondary antibody recognizing the primary antibody → substrate color development"—to convert the amount of bound antibody into a quantifiable absorbance.

Three design points require particular attention:

- **The amount of coating antigen must not be too low**: when the RBD coating concentration is insufficient, the signal-to-noise ratio drops markedly even for high-titer serum. This protocol uses approximately 5 µg/mL for coating.
- **Blocking time strongly affects background**: blocking with 2% BSA for 2 h produces a clearly lower background than blocking for 1 h; this protocol is fixed at 2 h at room temperature.
- **The starting serum concentration must not be too dilute**: serum samples start at 1:10 (or 1:100) in PBS, are serially titrated in a U-bottom 96-well plate, and then transferred to the assay plate.

## 2. Materials, Reagents, and Buffers

### 2.1 Reagents and Consumables

| Item | Purpose | Specification/Notes |
| ---------------------- | --------- | --------------------------------------------------- |
| Recombinant SARS-CoV-2 S-RBD protein | Coating antigen | Soluble RBD expressed in HEK293 cells |
| 96-well microplate | Assay plate | Corning 9018 |
| U-bottom 96-well plate | Serum/antibody serial dilution | Nest |
| Anti-human IgG (H+L)-HRP secondary antibody | Detection antibody | Thermo Fisher 31410 (Goat anti-Human IgG (H+L), HRP) |
| ABTS substrate solution | Color development | Ready-to-use ABTS solution (Thermo Fisher 002024) |
| BSA for blocking | Blocking solution component | High-purity BSA, prepared as 2% (w/v) |
| Plate sealers/lids | Prevent evaporation | Cap during overnight coating and each incubation step |
| Multichannel pipette | Washing and sample addition | 8/12-channel |
| Paper towels/absorbent paper | Tapping the plate dry | Tap thoroughly dry after each wash |
| Microplate reader | Plate reading | Able to read absorbance at 405 nm |

### 2.2 Buffer Recipes

| Buffer | Recipe | Purpose and Notes |
| --------------------- | ------------------------------- | --------- |
| Coating buffer | PBS | Standard recipe |
| Wash solution (PBST) | PBS (pH 7.2) containing 0.05% (v/v) Tween-20 | 0.05% |
| Blocking solution | 2% (w/v) BSA in DPBS, filtered through 0.22 µm | Also used as the secondary antibody diluent |

### 2.3 Diluents and Matrix

- Primary antibody/serum dilution: PBS (human serum starts at 1:10 (or 1:100) in the first well).
- Secondary antibody dilution: dilute in blocking solution (2% BSA/PBS); do not add BSA separately.

## 3. Procedure

All incubations are performed in a humid chamber or with a lid to prevent evaporation from edge wells. The final volume per well is given in each step; replicate wells are recommended on the same plate.

### 3.1 Coating (4 °C, Overnight)

1. Dilute RBD to **5 µg/mL** in coating buffer.
2. Add **50 µL/well** to the 96-well plate. After adding, tap/swirl gently to spread the liquid evenly (avoid droplets on the well walls).
3. Cover with a plate sealer and **incubate overnight at 4 °C** (approximately 16–18 h).

> [!IMPORTANT]
> If the antigen lot changes or a truncated antigen is used, first run a concentration gradient (e.g., 2.5/5/10 µg/mL) with 2–3 known positive/negative samples to confirm that the coating concentration still gives an adequate signal-to-noise ratio. Too little antigen markedly lowers the signal-to-noise ratio.

### 3.2 Washing (3 × 200 µL PBST)

1. Discard the liquid from the wells (pour or flick out).
2. Add **200 µL PBST** per well, then **remove the liquid completely**: invert the plate onto a clean paper towel and tap several times; if necessary, flick 5 times and tap dry again.
3. Repeat for a total of **3 washes**. Tap thoroughly dry each time; residual liquid raises the background.

### 3.3 Blocking (Room Temperature, 2 h)

1. Add **200 µL blocking solution** (2% BSA/DPBS) per well.
2. Cover the plate and **incubate for 2 h at room temperature**.

### 3.4 Washing

Same as step 3.2 (3 × 200 µL PBST, tap dry).

### 3.5 Primary Antibody (Serum/Antibody) Incubation (Room Temperature, 1 h)

1. Serially dilute the test samples in PBS in a **U-bottom 96-well plate**. Human serum samples start at **1:10** (adjust according to sample type).
2. Transfer the diluted samples to the blocked assay plate at **50 µL/well**.
3. Cover the plate and **incubate for 1 h at room temperature**.

> [!TIP]
> Each plate should include: a negative control (e.g., known negative serum/irrelevant antibody), a blank (PBS only, as the background), and optionally a positive control. After dilution in the U-bottom plate, transfer promptly to avoid prolonged standing.

### 3.6 Washing

Same as step 3.2.

### 3.7 Secondary Antibody Incubation (Room Temperature, 1 h)

1. Dilute anti-human IgG-HRP to **1:5000** in blocking solution.
2. Add **50 µL** per well, cover the plate, and **incubate for 1 h at room temperature**.

### 3.8 Washing

Same as step 3.2 (tap dry more thoroughly after the final wash).

### 3.9 Color Development

1. Add **100 µL ABTS substrate** per well.
2. Incubate **at room temperature in the dark**. Start with **10 min**, observing color development periodically: read when the negative/blank controls remain pale while positive wells show distinct green; if color develops too quickly, shorten the time.
3. If color development is insufficient, extend to 15–30 min (multiple time-point readings are more robust when the signal increases linearly over time).

### 3.10 Plate Reading

Read and record absorbance at **405 nm**.

> [!NOTE]
> ABTS can be used as either an endpoint or a kinetic substrate; if the same plate is read at multiple time points (e.g., 10/15/20/30 min), you can check whether the signal has reached a plateau.

## 4. Dilution Scheme and Plate Layout

### 4.1 96-Well Plate Layout

Each column corresponds to one sample; 8 dilutions are laid out longitudinally in rows A–H (3-fold serial). Column 1 is reserved for the negative serum control, column 2 for the blank (PBS) control, and the remaining columns contain test samples.

| Row | Column 1 (Negative Serum) | Column 2 (Blank) | Column 3 (Sample 1) | Column 4 (Sample 2) | … |
| --- | ----------- | --------- | ----------- | ----------- | --- |
| A | 1:10 | PBS | D1 | D1 | … |
| B | 1:30 | — | D2 | D2 | … |
| C | 1:90 | — | D3 | D3 | … |
| D | 1:270 | — | D4 | D4 | … |
| E | 1:810 | — | D5 | D5 | … |
| F | 1:2430 | — | D6 | D6 | … |
| G | 1:7290 | — | D7 | D7 | … |
| H | 1:21870 | — | D8 | D8 | … |

(D1–D8 denote the eight 3-fold dilution levels; the vertical axis for antibody samples is in µg/mL, see the table below.)

### 4.2 Dilution Series

Prepare a 3-fold, 8-point serial dilution in a U-bottom 96-well plate, then transfer to the assay plate.

| Sample Type | Starting Concentration/Dilution | 8-Point Series (3-fold) |
| ----- | ------------- | ------------------------------------------------- |
| Monoclonal antibody | 10 µg/mL | 10, 3.33, 1.11, 0.37, 0.123, 0.041, 0.0137, 0.0046 µg/mL |
| Serum | 1:10 (or 1:100) | 1:10, 1:30, 1:90, 1:270, 1:810, 1:2430, 1:7290, 1:21870 |

## 5. Data Recording and Interpretation

### 5.1 Data Processing

1. Use the mean of the **blank (PBS-only) wells** as the background and subtract it from all readings.
2. Plot the titration curve with dilution on the x-axis (log scale) and OD₄₀₅ on the y-axis.

### 5.2 Common Quality Control Signals

- If the negative control is already clearly elevated at 1:10 → incomplete washing or insufficient blocking; see "Troubleshooting".
- If the signal of a known positive sample is uniformly low → check the coating antigen concentration/activity and the secondary antibody dilution.

## 6. Competitive ELISA (Variant Method)

Within the same antigen system, the assay can be extended to a competitive ELISA by changing the detection readout, to determine whether two antibodies recognize nearby epitopes or whether a test antibody can block a reference binding event. The following procedure is based on laboratory records:

| Step | Key Points |
| ------- | -------------------------------------------------------- |
| Coating | RBD/Spike protein 5 µg/mL, 100 µL/well, 4 °C overnight |
| Washing/blocking | PBST 3 × 200 µL → 2% BSA 200 µL/well, room temperature 2 h |
| Primary antibody (pre-binding) | Serially dilute the test antibody/serum (concentrations must be optimized), room temperature 2 h |
| Competitor antibody | Add **biotinylated reference antibody** directly (without washing), room temperature 30 min; lowering its concentration increases competition sensitivity |
| Washing | PBST 7 times |
| Detection | Streptavidin-HRP 1:5000 (diluted in blocking solution) 50 µL/well, room temperature 1 h |
| Color development/plate reading | Wash 3 × PBST → ABTS 100 µL/well → 405 nm (read at 10/20/30 min if desired) |

Competition value calculation: `Competition value = OD(sample well) / OD(PBS well) × 100%`. A lower OD indicates greater epitope overlap between the test antibody and the biotinylated reference antibody.

## 7. Troubleshooting

| Observation | Possible Cause | Suggested Action |
| ---------- | --------------- | --------------------------------------- |
| Low signal-to-noise ratio, weak positive signal | Insufficient coating antigen/decreased antigen activity | Increase coating concentration or use a new antigen lot; verify antigen purity and correct folding |
| High background (negative also high) | Incomplete washing, insufficient blocking, secondary antibody too concentrated | Tap thoroughly dry each time; block for 2 h at room temperature; reduce secondary antibody to 1:5000 or lower and perform checkerboard titration |
| Elevated readings in edge wells | Evaporation/edge effects | Use only the inner wells for samples; add PBS or seal the outer ring |
| Large differences between replicate wells | Uneven pipetting or washing | Use a multichannel pipette and consistent tapping; mix samples in the U-bottom plate first |

## References

- Amanat F, et al. A serological assay to detect SARS-CoV-2 seroconversion in humans. Nature Medicine, 2020. <https://doi.org/10.1038/s41591-020-0913-5> — A representative method for indirect ELISA detection of anti-S/RBD antibodies.
- Stadlbauer D, et al. SARS-CoV-2 Seroconversion in Humans: A Detailed Protocol for a Serological Assay, Antigen Production, and Test Setup. Current Protocols in Microbiology, 2020. <https://doi.org/10.1002/cpmc.100> — A companion detailed protocol for RBD/spike antigen production and two-step serum ELISA.
- Baine C, et al. An Optimised Indirect ELISA Protocol for Detection and Quantification of Anti-viral Antibodies in Human Plasma or Serum: A Case Study Using SARS-CoV-2. Bio-protocol, 2023. <https://doi.org/10.21769/BioProtoc.4905> — A reference indirect ELISA protocol using RBD/Spike as the coating antigen and BSA blocking.
- Goat anti-Human IgG (H+L), HRP — Thermo Fisher Scientific, catalog no. 31410. Product page: <https://www.thermofisher.com/antibody/product/Goat-anti-Human-IgG-H-L-Secondary-Antibody-Polyclonal/31410>
- ABTS, solution — Thermo Fisher/Invitrogen, catalog no. 002024. Product page: <https://www.thermofisher.com/order/catalog/product/002024>
- Thermo Fisher ABTS instructions: <https://assets.thermofisher.cn/TFS-Assets/LSG/manuals/MAN0011191_ABTS_UG.pdf>
