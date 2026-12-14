---
title: "SARS-CoV-2 Spike Pseudovirus Neutralization Assay: Packaging, Infectivity Calibration, and Neutralization"
date: 2026-09-03
categories: ["protocols"]
tags:
- SARS-CoV-2
- Pseudovirus
- Neutralization Assay
- Luciferase Reporter
- Antibody
description: "A complete workflow for packaging SARS-CoV-2 Spike pseudovirus (HIV backbone, firefly luciferase reporter) by dual-plasmid co-transfection, calibrating infectivity on Huh7 cells, and running serial-dilution neutralization assays with monoclonal antibodies."
---

{{< callout type="error" emoji="🤖" >}}
**AI disclosure**: The outline of this article was determined by the author. AI tools (Claude and DeepSeek) assisted with drafting the original manuscript and with the Chinese–English translation and formatting. The author has reviewed all content and takes final responsibility for its accuracy.
{{< /callout >}}

This article describes a complete workflow for quantifying antibody neutralization activity using an HIV-backbone Spike pseudovirus (pseudotyped lentivirus), in three parts: (1) packaging SARS-CoV-2 Spike pseudovirus carrying a firefly luciferase reporter gene in HEK293T cells; (2) measuring infectivity on Huh7 cells and calibrating different virus strains to a similar dose; and (3) performing in vitro neutralization assays with serially diluted antibodies and fitting the data.

<!--more-->

The pseudovirus system displays the SARS-CoV-2 Spike (S) protein as an envelope on the surface of replication-defective virus particles, so the neutralization assay can be performed under **BSL-2** conditions.

{{< callout type="warning" emoji="🦠" >}}
Biosafety: This system uses a single-round, replication-defective pseudovirus (based on an HIV-1 vector), but it involves recombinant lentivirus and luciferase reporter plasmids. Follow your institution's biosafety requirements: work in a biosafety cabinet and treat virus-containing waste with a disinfectant (e.g., chlorine-based disinfectant/hypochlorite) before disposal.

{{< /callout >}}

---

## 1. Principles of the Assay

1. **Pseudovirus particles**: An **envelope expression plasmid** encoding the S protein and a **backbone plasmid** carrying Gag/Pol and a firefly luciferase reporter (pNL4-3.Luc.R-E was used by our group) are co-transfected into HEK293T cells. The S protein expressed by the cells is assembled onto the surface of budding virus particles, producing single-round infectious pseudovirus particles; their genome does not encode functional virulence factors and only reports infection events.
2. **Infection and reporting**: Pseudovirus enters Huh7 (or other susceptible cells) through S protein binding to the host receptor. After the backbone genome enters the cell, it expresses firefly luciferase; after adding substrate, the luminescence signal (RLU) is proportional to the number of infected cells.
3. **Neutralization**: Serially diluted antibody is pre-incubated with pseudovirus. If the antibody blocks S-mediated infection, the RLU after adding cells decreases as the antibody concentration increases. Fitting the dose–response curve yields the half-maximal inhibitory concentration (IC50).

## 2. Materials, Reagents, and Equipment

### 2.1 Plasmids and Cells

| Item | Purpose | Notes |
| -------------------- | -------- | --------------------------------------------------------------- |
| S protein expression plasmid | Envelope plasmid | Eukaryotic expression plasmid encoding SARS-CoV-2 S (wild type or VOC mutants) |
| Backbone plasmid pNL4-3.Luc.R-E | Reporter backbone | Provides Gag/Pol and firefly luciferase; a single-round replication backbone lacking functional NEF/VPR/VPU/VIF genes |
| HEK293T cells | Pseudovirus packaging | Adherent culture; 70–80% confluent at transfection |
| Huh7 cells | Target cells for infection/neutralization | Plated in 96-well plates for infectivity and neutralization assays |
| TransStbl3 (or equivalent) competent cells | Backbone plasmid amplification | The lentiviral backbone contains long terminal repeats; culture at a lower temperature (approximately 30 °C) to reduce recombination |

### 2.2 Reagents, Consumables, and Equipment

| Category | Item | Notes |
| ---- | -------------- | --------------------------------------------------------- |
| Culture medium | Complete DMEM | Contains 10% FBS; maintenance of 293T/Huh7 cells |
| | Serum-free DMEM | For medium exchange before transfection/during infection and for virus dilution |
| | Opti-MEM or PBS | For diluting the transfection complex (depending on the transfection reagent type) |
| Transfection | Transfection reagent | Dual-plasmid transfection of 293T cells (VigoFect, 0.4 mL/vial) |
| Detachment | 0.25% trypsin-EDTA | Cell passaging |
| Virus harvest | 0.22 µm filter | Filter the supernatant to remove debris |
| Detection | Firefly luciferase lysis buffer | e.g., Promega E1531 (Luciferase Cell Culture Lysis Reagent 5×) |
| | Luciferase substrate | e.g., Promega E1501/E1500 (Luciferase Assay System) |
| Consumables | 96-well cell culture plate | Huh7 plating |
| | U-bottom 96-well plate | Virus/antibody serial dilution and mixing |
| | 96-well white plate | RLU reading (luminescence does not pass through the plate walls) |
| | 10 cm cell culture dish | 293T packaging |
| Equipment | CO₂ incubator, biosafety cabinet | — |
| | Multimode microplate reader/luminometer | RLU reading |

## 3. Pseudovirus Packaging and Harvest (HEK293T)

One **10 cm cell culture dish** is used as one packaging unit.

### 3.1 Plating 293T Cells

1. Detach 293T cells into single cells by standard adherent cell passaging and adjust the density to approximately **6 × 10⁵ cells/mL**.
2. Add **10 mL** of cell suspension per dish and swirl gently to distribute evenly.
3. Culture at 37 °C, 5% CO₂ for **14–16 h**, and transfect when the cells reach **70–80% confluence**.

### 3.2 Dual-Plasmid Transient Transfection

Amounts per 10 cm dish (approximately 70–80% confluent): **10 µg backbone plasmid : 20 µg S envelope plasmid (mass ratio 1:2)**.

1. **Dilute the transfection reagent**: Add 8 µL VigoFect to 500 µL PBS, mix, and let stand for approximately 5 min.
2. **Dilute the plasmids**: Add the S envelope plasmid and the backbone plasmid to the same tube containing 500 µL diluent, mix, and let stand for approximately 5 min.
3. **Complex formation**: Add the diluted transfection reagent **dropwise** to the diluted plasmids, mix by gentle flicking, and **incubate at room temperature for approximately 15 min** to form the DNA–transfection reagent complex.
4. **Transfection**: First replace the 293T culture medium with fresh serum-free medium (10 mL); then add the complex **dropwise in a circle along the dish wall/periphery** and swirl gently to distribute evenly.
5. **6 h** after transfection, switch back to complete medium and continue culturing for **48 h**.

### 3.3 Virus Harvest and Storage

1. Collect the cell supernatant after **48 h**.
2. Filter through a 0.22 µm filter to remove cell debris.
3. Aliquot the pseudovirus supernatant (e.g., into 15 mL tubes, or into small aliquots according to experimental usage), **label with the name and date**, and **store at −80 °C** (avoid repeated freeze–thaw cycles).

## 4. Infectivity Testing and Dose Calibration

Before use in neutralization assays, packaged pseudovirus must be tested for infectivity, and different virus strains/batches must be calibrated to a similar infectious dose (otherwise the measured neutralizing potency will drift with the virus input).

### 4.1 Plating Huh7 Cells (Infectivity Assay)

1.  Add 150 µL/well PBS to the outer ring of the 96-well cell culture plate: wells A1–A12, H1–H12, B1–G1, and B12–G12.
2. Dilute healthy Huh7 cells to **1 × 10⁵ cells/mL** in complete DMEM and add **100 µL/well** to the **inner 60 wells** of the 96-well cell culture plate.
3. Culture at 37 °C for **7–8 h** before infection.

### 4.2 Virus Dilution and Infection

1. In a **U-bottom 96-well plate**, prepare **four virus dilutions** in **serum-free DMEM**: undiluted, 2-fold, 4-fold, and 8-fold.
2. Add **100 µL** of each virus dilution directly to the wells (without discarding the existing cell culture medium) and infect at 37 °C for **24 h**.
3. 24 h after infection, switch back to complete medium and continue for **36 h** (detection at approximately 60 h in total).

### 4.3 Firefly Luciferase Detection

1. Discard the supernatant from the wells.
2. Add **50 µL 1× cell lysis buffer** per well (dilute the 5× stock to 1× with deionized water) and lyse on a shaker **at room temperature for approximately 40 min**.
3. Transfer **40 µL** of the lysate to a **96-well white plate** and add **an equal volume (40 µL) of luciferase substrate**.
4. Immediately read the luminescence signal (RLU) on a microplate reader. A higher RLU indicates stronger virus infectivity.

### 4.4 Dose Calibration for Neutralization

Adjust each virus strain/batch with serum-free DMEM so that the infection signal generated within the set volume falls within the same range (in this record, the virus input for neutralization was calibrated to approximately **10 × 10⁴ RLU**). The virus amount for subsequent neutralization assays is confirmed on this basis.

## 5. Neutralization Assay

### 5.1 Plating Huh7 Cells

Same as Section 4: plate Huh7 cells in complete DMEM, 100 µL/well, at 37 °C for **7–8 h**.

### 5.2 Virus Input

Dilute each virus strain to the calibrated infectious dose with serum-free DMEM (see step 4.4) and set aside.

### 5.3 Antibody Dilution and Antibody–Virus Incubation

1. Pre-adjust the test mAb to **0.5 mg/mL** (working stock concentration).
2. Prepare the dilution series in a **U-bottom 96-well plate** according to the table below:

| Well | Operation | Final antibody concentration after mixing (µg/mL) |
| ------- | --------------------------------------- | ------------------------------------- |
| Well 1 | 196 µL virus + **4 µL antibody (0.5 mg/mL)**, mix by pipetting | 10.000 |
| Wells 2–9 | 120 µL virus each | — |
| Well 2 | Transfer **60 µL** from well 1 and mix | 3.333 |
| Well 3 | Transfer 60 µL from well 2 and mix | 1.111 |
| Well 4 | 60 µL 3-fold transfers in sequence | 0.370 |
| Wells 5–9 | 3-fold transfers in sequence | 0.123 / 0.041 / 0.014 / 0.005 / 0.002 |

(i.e., 9 concentrations in a 3-fold series, covering 10 → 0.002 µg/mL. The inner 60 wells are used as experimental wells, with two replicates per concentration; well 10 serves as the **virus-only** control well.)

3. After mixing, place the U-bottom plate in a **37 °C incubator for 30 min** (antibody–virus pre-binding).

### 5.4 Infection

1. Add **100 µL** of the antibody–virus mixture directly to each well (without discarding the existing cell culture medium; the total volume per well is approximately 200 µL) and infect at 37 °C.
2. **24 h** later, switch back to complete medium and continue culturing for **36 h**.

> [!NOTE]
> The antibody–virus mixture is added directly to the existing cell culture (the old medium is not discarded); the "final concentration after mixing" in the table refers to the concentration in the mixture. During actual incubation, the total volume per well is approximately 200 µL, so the antibody concentration must be divided by approximately 2.

### 5.5 Readout

Same as step 4.3 (discard supernatant → 50 µL 1× lysis buffer at room temperature for 40 min → 40 µL + an equal volume of substrate → read RLU).

## 6. Data Recording and Result Calculation

### 6.1 Controls

| Control | Meaning | Handling |
| ------------- | ---------------- | --------- |
| Virus control (virus only, no antibody) | 0% neutralization (100% infection signal) | Should give the highest RLU |
| Cell control (cells only, no virus) | Background | Subtract from all readings |
| (Optional) Known neutralizing antibody | Positive control | Monitor batch-to-batch consistency |

### 6.2 Calculating Percent Neutralization

Using an mAb as an example (for serum, replace "concentration" with "dilution"):

```
Neutralization (%) = (1 − (RLU(sample) − RLU(background)) / (RLU(virus control) − RLU(background))) × 100%
```

- Calculate the percent neutralization for each antibody concentration and average the two replicates.
- Plot the antibody concentration (log10) on the x-axis and the percent neutralization (%) on the y-axis to obtain a sigmoidal dose–response curve.
- Fit with **four-parameter logistic (4PL) nonlinear regression** (e.g., GraphPad Prism's "log(inhibitor) vs. normalized response — Variable slope") and take the antibody concentration corresponding to 50% inhibition of the infection signal as the **IC50**.

> [!NOTE]
> "Background-subtracted normalization followed by four-parameter variable-slope fitting to derive IC50" is the standard analysis workflow for pseudovirus neutralization data (see reference: Ferrara & Temperton, 2018). If serum is tested and reported as a dilution, NT50 can be defined as the serum dilution at which the RLU difference relative to (virus-only well − cell-only well) decreases by 50% (Zhang et al., STAR Protocols, 2025).

### 6.3 Expected Results

- Antibodies with neutralizing activity show typical **dose-dependent inhibition**: near 0% at low concentrations and near 100% at high concentrations.
- Antibodies without neutralizing activity show near 0% neutralization at all concentrations (within the error range).
- If an antibody binds RBD/receptor but does not neutralize, the epitope may not block receptor binding, or the virus input may be too high (see Troubleshooting).

## 7. Troubleshooting and Notes

{{% details title="Troubleshooting" closed="true" %}}

| Observation | Possible Cause | Suggested Action |
| ------------------ | --------------------------------- | ------------------------------- |
| Overall RLU very low / no signal | Packaging failure, 293T confluence too high or too low, repeated virus freeze–thaw, poor Huh7 condition | Aliquot and store at −80 °C as soon as possible after harvest; ensure cells are in the logarithmic growth phase before transfection |
| Positive antibody also fails to neutralize | Virus input too high (relatively insufficient antibody), mAb epitope does not block binding | Reduce the virus dose and recalibrate; validate the system with a known neutralizing positive antibody |
| Incomplete neutralization curve (top does not reach 100%) | Maximum antibody concentration insufficient / virus input too high | Increase the starting concentration or reduce the virus input; extend the plateau at the highest concentration |
| Large batch-to-batch variation | Drift in virus titer between batches, differences between cell batches | Use the same calibrated target RLU each time; fix the plating density; include a positive control mAb on each plate |
| High RLU background | Contamination of lysis buffer/substrate, contaminated white plate | Prepare substrate fresh; use clean tips |

{{% /details %}}

{{% details title="Notes" closed="true" %}}

- Pseudovirus is a recombinant lentiviral reporter system; dispose of waste and disinfect according to regulations.
- The four virus dilution points (undiluted/2-fold/4-fold/8-fold) are used for initial infectivity screening; in the formal neutralization assay, the target RLU signal of different strains is adjusted to a similar range.

{{% /details %}}

## 8. Related Methods

- Preliminary screening for antibody binding: [indirect ELISA for detecting anti-SARS-CoV-2 Spike RBD antibody binding]({{< relref "blog/sars-cov-2-spike-rbd-binding-elisa" >}}).
- Preparation of the monoclonal antibody used in the neutralization assay: [transient expression of monoclonal antibodies in HEK293F cells and Protein G affinity purification]({{< relref "blog/recombinant-mab-expression-protein-g-purification" >}}).

## References

- Crawford KHD, et al. Protocol and Reagents for Pseudotyping Lentiviral Particles with SARS-CoV-2 Spike Protein for Neutralization Assays. Viruses, 2020. <https://doi.org/10.3390/v12050513> (PMC full text: <https://pmc.ncbi.nlm.nih.gov/articles/PMC7291041/>) — A representative BSL-2 protocol for fluorescence/luciferase reporter pseudovirus neutralization assays (virus dose, controls, and linear signal requirements).
- Di Genova C, et al. Production, Titration, Neutralisation, Storage and Lyophilisation of SARS-CoV-2 Lentiviral Pseudotypes. Bio-protocol, 2021. <https://doi.org/10.21769/BioProtoc.4236> — A detailed end-to-end description of lentiviral pseudovirus production, titration, neutralization, and storage.
- Ferrara F, Temperton N. Pseudotype Neutralization Assays: From Laboratory Bench to Data Analysis. Methods and Protocols, 2018. <https://doi.org/10.3390/mps1010008> — Standard workflow for normalizing neutralization (virus well 0%, cell well 100%) and deriving IC50 by four-parameter variable-slope fitting.
- Zhang Y, et al. Protocol for evaluating humoral immune responses in mice following SARS-CoV-2 vaccination. STAR Protocols, 2025. <https://doi.org/10.1016/j.xpro.2024.103548> — Example of the NT50 definition (the dilution at which the difference relative to NVC/NPC decreases by 50%).
- CDC/NIH. Biosafety in Microbiological and Biomedical Laboratories (BMBL), 6th ed. <https://www.cdc.gov/labs/bmbl/index.html> — An institutional biosafety risk assessment framework including inactivation and verification.
- Official instructions for the luciferase assay system: Promega E1501 Luciferase Assay System, E1531 lysis buffer (5×), and TB281 Technical Bulletin: <https://www.promega.com.cn/resources/protocols/technical-bulletins/0/luciferase-assay-system-protocol/>
