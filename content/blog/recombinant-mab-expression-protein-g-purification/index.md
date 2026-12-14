---
title: "Transient Expression of Monoclonal Antibodies in Suspension HEK293F Cells and Protein G Affinity Purification"
date: 2026-09-03
categories: ["protocols"]
tags:
- HEK293F
- Transient Transfection
- Monoclonal Antibody
- Protein G
- Protein Purification
- SDS-PAGE
description: "A complete workflow for transiently transfecting suspension HEK293F cells with antibody heavy- and light-chain plasmids, expressing secreted IgG, and purifying it by Protein G affinity chromatography with ultrafiltration, UV quantification, and SDS-PAGE quality control."
---

{{< callout type="error" emoji="🤖" >}}
**AI disclosure**: The outline of this article was determined by the author. AI tools (Claude and DeepSeek) assisted with drafting the original manuscript and with the Chinese–English translation and formatting. The author has reviewed all content and takes final responsibility for its accuracy.
{{< /callout >}}

This article describes a workflow for transiently expressing recombinant monoclonal antibodies (IgG) in suspension HEK293F cells and purifying them by Protein G affinity chromatography. It covers cell transfection and expression, supernatant harvest and clarification, Protein G binding and low-pH elution (with immediate neutralization), ultrafiltration and quantification, and SDS-PAGE quality control and resin regeneration.

<!--more-->

The entire workflow is illustrated using a 45 mL shake-flask culture scale.

---

## 1. Workflow Overview and Key Points

Recombinant IgG consists of two identical heavy chains (HC) and two identical light chains (LC). After expression plasmids encoding HC and LC are co-transfected into suspension HEK293F cells, the cells assemble and secrete intact IgG into the culture medium. After several days of culture, the supernatant is harvested and enriched in a single step using Protein G affinity resin (which binds the Fc region of IgG), followed by low-pH elution. Because the acidic eluate partially denatures/aggregates IgG, **the eluate must drip directly into a collection tube pre-filled with alkaline neutralization solution** to prevent localized pH from dropping too low.

{{< callout type="warning" emoji="🔧" >}}
Key success factors:

- Cell viability at transfection must be high (typically > 90%);
- Pre-chill all buffers (4 °C) and avoid leaving the antibody at room temperature for extended periods;
- Low-pH elution must be neutralized immediately;
- Use a 30 kDa cut-off ultrafiltration device for concentration/buffer exchange to avoid losing IgG (approximately 150 kDa).
  {{< /callout >}}

## 2. Materials, Reagents, and Buffers

### 2.1 Reagents and Consumables

| Item | Purpose | Specification/Notes |
| -------------------- | --------- | ------------------------------------------------------------ |
| Suspension HEK293F cells | Expression host | Gibco Expi293F (catalog no. A14527) |
| Serum-free suspension medium | Cell culture | OPM 293F Hi-exp medium (catalog no. AC601501) |
| Opti-MEM reduced-serum medium | Dilution of plasmids and transfection reagent | Meilunbio PWL041 (with phenol red) or PWL042 (without phenol red) |
| HC expression plasmid | Encodes the antibody heavy chain | Transfection grade (endotoxin-free), acceptable A260/280 |
| LC expression plasmid | Encodes the antibody light chain | Same as above |
| Transfection reagent | Delivers plasmids into cells | Life-iLab EZ Trans cell transfection reagent (high efficiency), catalog no. AC04L092 (50 mL) |
| Feed solution | Prolongs expression | OPM OPM-293 ProFeed (catalog no. F081918-001, 1000 mL) + glucose stock (450 g/L) |
| Protein G affinity resin | IgG capture | GenScript Protein G Resin (catalog no. L00209); stored in 20% EtOH, wash with pre-chilled PBS before use |
| Gravity affinity chromatography column | Column chromatography | Choose the column according to supernatant volume (e.g., 3–6 mL bed volume) |
| 30 kDa ultrafiltration concentrator | Concentration/buffer exchange | Millipore Amicon Ultra-4 (Ultracel-30K), catalog no. UFC803024 (24 per box) |
| 0.45 µm filter | Supernatant clarification | Or clarify by centrifugation |
| Prestained protein marker, 5× loading buffer | SDS-PAGE | Contains a reducing agent |
| 4–12% precast gel | SDS-PAGE | Gradient gel |
| Coomassie Brilliant Blue R-250 | Gel staining | Staining/destaining |

### 2.2 Buffer Recipes

| Buffer | Recipe | Purpose |
| --------------------- | --------------------------------------------------- | -------------------------- |
| PBS (pre-chilled) | 1× PBS, pH 7.4 | Resin equilibration, washing, buffer exchange/volume adjustment after concentration |
| Elution buffer | Pierce IgG Elution Buffer (catalog no. 21004, 1 L; pH 2.8, ready-to-use) | Low-pH IgG elution |
| Neutralization solution | 1 M Tris-HCl, pH 9.0 | Pre-place approximately 1/10 of the expected elution volume in the collection tube |
| Regeneration/cleaning solution | 0.5 M Glycine, pH 2.7 | Resin regeneration (remove residual bound material) |
| PBST | PBS + 0.05% (v/v) Tween-20 | Resin regeneration washing |
| EtOH solutions | 70%, 20% (v/v) | Resin disinfection/storage (long-term storage in 20% EtOH at 4 °C) |

## 3. Cell Preparation and Transient Transfection

### 3.1 Culture Scale and Density

1. Use 293F cells with viability > 90% and seed them at approximately **1.5 × 10⁶ cells/mL** in a shake flask (**45 mL** culture volume; the total volume is approximately **50 mL** after adding the transfection complex). Culture at 37 °C, 5% CO₂, and approximately 120 rpm with agitation.
2. Record the cell density and viability before transfection and confirm that the cells are in the logarithmic phase.

### 3.2 Preparing the Plasmid–Transfection Reagent Complex

1. Take two centrifuge tubes and add **Opti-MEM** to each (volumes as in step 3).
2. Add the **HC plasmid** to one tube and the **LC plasmid** to the other (molar/mass ratio approximately 1:1).
3. Add the **transfection reagent** to one Opti-MEM tube and the plasmid DNA to the other; combine the diluted transfection reagent and the diluted plasmid, and mix by gentle flicking/pipetting.
4. **Incubate at room temperature for approximately 10 min** to form the DNA–transfection reagent complex.

{{< callout type="warning" emoji="⚠️" >}}
**Transfection system (45 mL culture):** Dilute 180 µL transfection reagent in 2.4 mL Opti-MEM; dilute approximately 30 µg each of the HC and LC plasmids in another 2.4 mL Opti-MEM. Combine and incubate at room temperature for approximately 10 min.
{{< /callout >}}

### 3.3 Transfection

1. Add the complex **dropwise** slowly to the shake flask (while agitating, so that the complex disperses evenly).
2. Continue culturing after transfection. In this record, feed was added **24 h** after transfection (2.5 mL feed + 0.625 mL glucose stock (450 g/L) per 50 mL system).
3. At **72 h** after transfection, add 2.5 mL feed without glucose.
4. Harvest the supernatant on **day 7** (approximately 7 days after transfection).

## 4. Supernatant Harvest and Clarification

1. Aliquot the culture into centrifuge tubes (approximately **45 mL/tube**).
2. **Centrifuge at 10 °C to remove cells** (4000 g, 40 min, 10 °C).
3. Collect the supernatant and filter it through a **0.45 µm filter** to obtain clarified supernatant for Protein G purification.

## 5. Protein G Affinity Purification

Purification follows a "batch binding of resin to supernatant → washing and elution in a gravity column" workflow.

### 5.1 Resin Preparation and Binding

1. Take Protein G resin. The resin is stored in **20% EtOH**; **wash it several times with pre-chilled PBS before use** (to remove EtOH and impurities).
2. Use approximately **600 µL resin per 50 mL supernatant** (adjust according to the resin binding capacity and your target yield).
3. Add the resin to the clarified supernatant and **bind overnight at 4 °C with rotation/shaking** (or for at least several hours to ensure sufficient binding).
4. The next day, carefully transfer the resin-containing suspension into a gravity affinity chromatography column and let the liquid flow through by gravity; collect or discard the flow-through.

### 5.2 Washing

1. After the liquid has drained from the column, fill the column bed with **pre-chilled PBS** and let it flow through by gravity. Repeat washing to approximately **10 column volumes**.
2. Never let the resin bed run dry (a thin layer of liquid may be left covering it).

### 5.3 Elution and Neutralization

1. Prepare collection tubes with **1 M Tris-HCl pH 9.0** pre-placed in each tube at approximately **1/10** of the planned elution volume (for example, if 900 µL is expected, pre-place approximately 90 µL).
2. Add **elution buffer** to the column (approximately 900 µL for a 50 mL starting system; let it stand for 3–5 min before opening the outlet to collect).
3. Let the eluate **drip naturally into the collection tube** so that it mixes immediately with the Tris solution, then **invert to mix** to prevent antibody aggregation/precipitation caused by locally low pH.
4. The elution buffer may be added 2–3 more times, and the eluates pooled.

## 6. Concentration, Buffer Exchange, and Quantification

1. Load the eluate into a **30 kDa cut-off ultrafiltration device** (Amicon Ultra 30K).
2. **Centrifuge at 4 °C and 4000 ×g** for 30 min (adjust the time according to the target concentration volume and avoid over-centrifugation).
3. Discard the filtrate. To exchange into PBS: add **pre-chilled PBS** (approximately 4 mL was used in this record) to rinse the original tube walls and transfer it into the ultrafiltration device; repeat **2–3 times** to exchange the buffer system into PBS while concentrating.
4. Collect the concentrate, **measure A280** to calculate the concentration (using the antibody extinction coefficient), and record A260/280 to monitor nucleic acid/impurity contamination.
5. Adjust the antibody to the **target concentration (typically approximately 2 mg/mL)** with PBS and aliquot for storage (short-term at 4 °C, long-term frozen at −80 °C).

## 7. SDS-PAGE Quality Control

1. **Sample preparation**: Dilute 5 µg antibody to 20 µL with PBS; add **5 µL 5× loading buffer** (containing DTT).
2. Mix, centrifuge briefly, and **heat at 95 °C for 10 min**.
3. **Loading**: Prestained protein marker 10 µL/well; sample 20 µL/well.
4. **Electrophoresis**: 4–12% gradient gel, **100 V for approximately 90 min** (or follow the gel manufacturer's recommended voltage/time, running until the bromophenol blue front reaches the bottom of the gel).
5. **Staining**: Remove the gel into a container, add **Coomassie Brilliant Blue staining solution** to submerge it, and stain on a shaker for **2–3 h**; discard the staining solution and destain on a shaker overnight with destaining solution or tap water.
6. **Photograph for documentation**.

Expected bands:

| Condition | Expected |
| --- | --------------------------------------- |
| Reducing | Approximately 50 kDa (HC) + approximately 25 kDa (LC); absence of high-molecular-weight aggregate bands is preferable |

## 8. Protein G Resin Regeneration and Storage

After purification, process the resin in the following order (recorded procedure):

1. Fill the column with PBS and wash **5 times**.
2. Add **0.5 M Glycine (pH 2.7)** at **2×** the resin volume, incubate for approximately **5 min**, and repeat **2 times** (to remove residual bound material).
3. Fill with PBS and wash **5 times**.
4. Fill with **PBST (0.05% Tween-20)** and incubate for approximately 5 min to remove hydrophobic impurities.
5. Wash **5 times** with PBS.
6. Fill with **70% EtOH** and incubate overnight (disinfection/cleaning, according to the manufacturer's recommendations).
7. Wash **5 times** with PBS, then transfer the resin to **20% EtOH** and **store at 4 °C**.

## 9. Troubleshooting

{{% details title="Troubleshooting" closed="true" %}}

| Observation | Possible Cause | Suggested Action |
| ---------------- | ------------------------ | --------------------------------------- |
| Yield far below expectation | Low transfection efficiency, suboptimal cell density/viability, harvested too early | Check cell viability and logarithmic growth; run a parallel GFP/reporter plasmid transfection to monitor efficiency; confirm harvest timing and feeding |
| Unclear elution peak/poor binding | Resin not properly equilibrated, abnormal supernatant pH or salt concentration, expired resin | Adjust the clarified supernatant to neutral pH; equilibrate the resin thoroughly with pre-chilled PBS; check the resin storage condition |
| Turbid/precipitated purified sample | Low-pH eluate not neutralized in time | Increase the Tris volume or mix earlier; adjust the pH immediately after elution if necessary |
| Extra or high-molecular-weight bands on the reducing gel | Residual host proteins or aggregates in the sample | Wash more stringently; combine with SEC or further polishing |
| Elevated A260/280 | Interference from nucleic acids or buffer components | Check whether elution and buffer exchange were thorough; if necessary, use the A280 extinction coefficient method and subtract the diluent background |

{{% /details %}}

## 10. Related Methods

- The purified antibody can be used for functional evaluation: [SARS-CoV-2 Spike pseudovirus neutralization assay]({{< relref "blog/sars-cov-2-spike-pseudovirus-neutralization-assay" >}}) and [indirect ELISA for RBD antibody binding]({{< relref "blog/sars-cov-2-spike-rbd-binding-elisa" >}}).
