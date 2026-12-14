---
title: "PBMC Isolation: Ficoll Density Gradient Centrifugation and Red Blood Cell Lysis"
date: 2026-10-24
categories: ["protocols"]
tags: ["PBMC", "Ficoll", "Density Gradient Centrifugation", "Red Blood Cell Lysis", "Cell Cryopreservation", "RNA Extraction"]
description: "Starting from human peripheral blood (10 mL, EDTA) and small-volume mouse whole blood (about 200 μL), this protocol compares two PBMC/leukocyte enrichment routes—Ficoll density gradient centrifugation and red blood cell lysis—and links them to downstream RNA extraction or viable-cell cryopreservation."
---

{{< callout type="error" emoji="🤖" >}}
**AI disclosure**: The outline of this article was determined by the author. AI tools (Claude and DeepSeek) assisted with drafting the initial manuscript, Chinese–English translation, and formatting. The author has reviewed all content and takes final responsibility for its accuracy.
{{< /callout >}}

Isolation of peripheral blood mononuclear cells (PBMCs) is a foundational procedure in immunology. This article consolidates two protocols from our lab: one starts from human peripheral blood and uses Ficoll density gradient centrifugation to obtain PBMCs; the other starts from a small volume of whole blood and uses red blood cell lysis to enrich leukocytes. Sections 3 and 4 describe only the isolation process and the resulting products, without assuming a downstream use; RNA extraction and viable-cell cryopreservation are discussed together in Section 6.

<!--more-->

The two routes differ in sample volume, species, and product definition, and they cannot simply substitute for each other. Before reading, confirm which sample you have and which product you need, then choose the route.

{{< callout type="warning" emoji="🧬" >}}
Biosafety: human peripheral blood should be handled as potentially infectious—work in a biosafety cabinet, wear gloves, a mask, and goggles, disinfect the bench and equipment with an appropriate disinfectant, and dispose of sharps according to institutional rules. Animal experiments must follow the protocol approved by your institutional IACUC or ethics committee; removal and inactivation of infectious samples must follow institutionally validated methods. Do not infer that inactivation is complete merely because some lysis buffer was used.
{{< /callout >}}

## 1. Principles and the Two Routes

### 1.1 Cell Density Differences in Blood

Whole blood consists of plasma and blood cells. Red blood cells are anucleate and have the highest density (about 1.09–1.10 g/mL); granulocytes are about 1.08–1.09 g/mL; PBMCs, mainly lymphocytes and monocytes (plus a small number of dendritic cells), have a lower density (about 1.06–1.08 g/mL). Density gradient separation exploits exactly this difference.

### 1.2 Ficoll Density Gradient Centrifugation

Ficoll-Paque is a formulated density gradient medium; the common specification for human PBMC isolation has a density of about 1.077 g/mL (consult the product data sheet for the exact value). Anticoagulated whole blood is diluted with an equal volume of PBS and layered onto the medium. During centrifugation, red blood cells and granulocytes, which are denser than the medium, pellet at the bottom of the tube, while PBMCs, which are less dense, remain at the plasma–Ficoll interface, forming the buffy coat.

Dilution reduces blood viscosity and improves separation; slow layering and slow acceleration/deceleration prevent the interface from being disturbed.

### 1.3 Red Blood Cell Lysis

Red blood cell lysis buffer selectively destroys anucleate red blood cells while preserving nucleated leukocytes. Compared with density gradient separation, lysis has fewer steps and suits small samples, but it does not separate by density: granulocytes, platelets, and some residual red blood cells remain in the product. The lysed product is therefore a **leukocyte-enriched fraction**, not density-defined PBMCs.

### 1.4 Product Naming and Scope

| Dimension | Method 1: Ficoll density gradient | Method 2: Red blood cell lysis |
| --- | --- | --- |
| Separation principle | Layer cells by density | Selectively lyse red blood cells |
| Original SOP sample | 10 mL human peripheral blood | About 200 μL mouse whole blood |
| Separation medium | Ficoll-Paque | 1× red blood cell lysis buffer |
| Product definition | Density-defined PBMCs | Leukocyte-enriched fraction |
| Main cells | Lymphocytes, monocytes | Lymphocytes, monocytes, granulocytes |
| Main residuals | Small amounts of platelets, Ficoll | Granulocytes, platelets, residual red blood cells |
| Species applicability | This SOP is for human; mouse requires 1.084 medium | This SOP is for mouse |

The Ficoll route in this article comes from a 10 mL human peripheral blood SOP; the lysis route comes from a mouse SOP using about 200 μL whole blood. The species are not interchangeable: human PBMCs commonly use 1.077 g/mL Ficoll-Paque, whereas mice and rats have a different cell density distribution and usually require 1.084 g/mL medium with a scaled-down system. This article does not present the Ficoll route as a routine substitute for small-volume mouse blood.

{{< callout type="note" emoji="🏷️" >}}
Terminology: this article calls the Ficoll product **PBMCs** and the red blood cell lysis product a **leukocyte-enriched fraction**. The two are not equivalent and cannot substitute for each other.
{{< /callout >}}

## 2. Materials, Reagents, and Equipment

### 2.1 Samples and Common Consumables

| Category | Item | Notes |
| --- | --- | --- |
| Sample | Human peripheral blood | 10 mL, EDTA anticoagulant tube |
| Sample | Mouse whole blood | About 200 μL, EDTA anticoagulant tube |
| Buffer | PBS | pH 7.4, sterile; a Ca²⁺/Mg²⁺-free formulation is recommended |
| Consumable | Centrifuge tubes | 15 mL / 50 mL |
| Consumable | Microcentrifuge tubes | 1.5–2 mL |
| Consumable | Pipettes and sterile tips | 200 μL / 1 mL |
| Consumable | Disposable pipettes | For layering and aspirating the buffy coat |
| Consumable | Labels and marker | Sample ID, date, volume |

### 2.2 Specific to the Ficoll Method

| Category | Item | Notes |
| --- | --- | --- |
| Separation medium | Ficoll-Paque | Commonly 1.077 g/mL for human PBMCs; select according to the product data sheet |
| Centrifuge tube | 50 mL tube | For layering and centrifugation |
| Equipment | Refrigerated centrifuge | Settable to 20 °C, with adjustable acceleration/deceleration |

### 2.3 Specific to Red Blood Cell Lysis

| Category | Item | Notes |
| --- | --- | --- |
| Blood collection | Needle and syringe | Use the collection method approved by your institution |
| Lysis buffer | 1× red blood cell lysis buffer | Prepare fresh or store according to the data sheet |
| Centrifuge tube | 15 mL tube | May be pre-filled with 1× lysis buffer |

TRIzol LS, FBS, DMSO, and cryovials belong to downstream processing and are listed together in Section 6.

### 2.4 Equipment and Protection

- Refrigerated centrifuge: settable from 4–20 °C, with adjustable acceleration/deceleration.
- Biosafety cabinet: human blood and infectious samples should be handled inside the cabinet.
- Pipettes, swing-bucket or fixed-angle rotor: choose according to the instrument manual.
- 4 °C and −80 °C refrigerators and a liquid nitrogen tank: for reagent and sample storage.
- PPE: gloves, mask, goggles, lab coat.

Record centrifugation conditions as **×g, time, temperature, rotor, and acceleration/deceleration setting**. Converting between rpm and ×g depends on the rotor radius, so values cannot be transferred directly between different centrifuges.

## 3. Method 1: Ficoll Density Gradient Centrifugation (Human Peripheral Blood)

### 3.1 Blood Collection and Plasma Separation

1. Collect 10 mL of human peripheral blood in an EDTA anticoagulant tube. Immediately invert gently 8–10 times to mix; avoid vigorous shaking, which causes hemolysis.
2. Centrifuge at 450 ×g, 20 °C, for 10 min.
3. Carefully aspirate the upper plasma layer and aliquot it according to the actual yield into 1.5–2 mL tubes; label and store at −80 °C. Do not aspirate the buffy coat.
4. Keep the cell pellet for the next step.

After centrifuging EDTA-anticoagulated whole blood, the upper layer is by definition **plasma**; serum comes from a clot activator tube, and the two cannot be used interchangeably.

### 3.2 Diluting the Blood Sample

1. Add PBS in a volume equal to the original blood sample (10 mL) to the cell pellet.
2. Invert gently to resuspend the cells thoroughly. After removing plasma and adding 10 mL PBS, the diluted total volume is usually about 14–16 mL; use the tube graduations as the reference.

### 3.3 Ficoll Layering

1. Take two 50 mL centrifuge tubes and add 5 mL of Ficoll-Paque to each.
2. Tilt the tube to about 45° and slowly layer the diluted blood onto the Ficoll surface with a pipette or disposable pipette, about 10 mL per tube.
3. Keep the interface between Ficoll and blood sample clear; do not let the blood sample jet directly into the Ficoll layer.

### 3.4 Density Gradient Centrifugation

1. Set the centrifuge: 20 °C, 450 ×g, 20 min; acceleration setting 3, deceleration setting 2 (or the slowest setting on the instrument).
2. Set the timer to "at speed", i.e., start timing after the set speed is reached, so acceleration time is not counted.
3. After centrifugation, handle the tubes gently; do not shake or resuspend.

![Layers after Ficoll density gradient centrifugation and the position of the buffy coat](/blog/pbmc-isolation-ficoll-and-rbc-lysis/ficoll-gradient-layers.png "Figure 1. Before centrifugation, diluted blood is layered on Ficoll; after centrifugation, from top to bottom: plasma/platelets, PBMC buffy coat (red box), Ficoll + granulocytes, and red blood cell pellet. Original image from our lab's human PBMC isolation SOP.")

*Figure 1. Left: before centrifugation, diluted blood layered on Ficoll; middle and right: schematic and photograph after centrifugation. Labels in the figure are in English; see the legend below for the Chinese equivalents. Original image from our lab's human PBMC isolation SOP.*

- **Upper layer**: plasma and platelets (Platelet + Plasma)
- **Thin layer**: PBMCs, i.e., the buffy coat, shown in the red box
- **Middle layer**: Ficoll and granulocytes (Ficoll® + Gran.)
- **Bottom layer**: red blood cell pellet (RBC)

### 3.5 Collecting the Buffy Coat

1. Using a pipette or disposable pipette, carefully aspirate the buffy coat from the interface and transfer it to a new 50 mL centrifuge tube.
2. Take less rather than more; do not aspirate the Ficoll below or the red blood cell/granulocyte pellet at the bottom.
3. If there is a cloudy cell layer at the interface, you may rotate the tube slightly, but do not pipette up and down through the whole tube.

### 3.6 Washing

1. Add PBS to the collected cells to 10–15 mL and invert gently to mix.
2. Centrifuge at 450 ×g, 20 °C, for 10 min; discard the supernatant.
3. A second wash is recommended to remove residual Ficoll and platelets.
4. Resuspend the cell pellet in 1–2 mL PBS and take a small aliquot for counting and viability assessment. See Section 6 for the downstream use of the resulting PBMCs.

| Parameter | Value | Notes |
| --- | --- | --- |
| Blood sample | 10 mL EDTA whole blood | Process as soon as possible after collection |
| Plasma separation | 450 ×g, 20 °C, 10 min | Upper layer is plasma |
| PBS dilution | 1:1 (10 mL) | Use the graduations for the final volume |
| Ficoll volume | 5 mL/tube, 2 tubes total | Use 50 mL centrifuge tubes |
| Gradient centrifugation | 450 ×g, 20 °C, 20 min | Acceleration 3, deceleration 2, at speed |
| Washing | 450 ×g, 20 °C, 10 min | Two washes recommended |
| Product | PBMCs | Density-defined |

{{< callout type="warning" emoji="🥽" >}}
The original SOP used 15 mL centrifuge tubes, where 5 mL Ficoll plus 10 mL diluted blood exactly equals the 15 mL nominal capacity, making overflow likely during layering and centrifugation. This article switches to 50 mL tubes to leave headspace for the liquid surface and handling.
{{< /callout >}}

{{< callout type="warning" emoji="🎯" >}}
Layering must be slow. Once the interface is disturbed, the buffy coat disperses and recovery drops. Do not brake abruptly or shake the tube after centrifugation.
{{< /callout >}}

{{< callout type="note" emoji="📝" >}}
The original SOP records 2,000 rpm in one place and 1,600 rpm in another, but labels both as 450 ×g; on the same rotor with the same radius, both cannot simultaneously equal 450 ×g. This article uses only ×g; convert rpm according to your rotor radius (see Section 8). Recommended centrifugation conditions may differ between Ficoll products, so revalidate when changing products.
{{< /callout >}}

## 4. Method 2: Red Blood Cell Lysis (Small-Volume Mouse Whole Blood)

### 4.1 Blood Collection

1. Collect blood according to the animal protocol approved by your institution. Collect about 200 μL from the retro-orbital venous plexus into an EDTA anticoagulant tube.
2. Immediately invert gently to mix and prevent clotting.
3. For terminal collection, perform euthanasia by the approved method before collecting blood.

### 4.2 Plasma Separation

1. Centrifuge at 450 ×g, room temperature, for 10 min.
2. Transfer the upper yellow, clear liquid (plasma) to a microcentrifuge tube; label and store at −80 °C.
3. Keep the cell pellet.

### 4.3 Red Blood Cell Lysis

1. Resuspend the cell pellet in the anticoagulant tube with 500 μL of 1× red blood cell lysis buffer and transfer to a 15 mL centrifuge tube.
2. Take 1 mL of the resuspension from the centrifuge tube, rinse the original anticoagulant tube, and return it to the 15 mL tube; this step reduces material left on the tube wall.
3. Invert to mix and incubate at room temperature for 4 min.

### 4.4 Centrifugation and Collection After Lysis

1. Centrifuge at 450 ×g, room temperature, for 5 min.
2. Discard the supernatant; the pellet is the leukocyte-enriched fraction.
3. Resuspend in PBS as needed and take a small aliquot for counting. See Section 6 for the downstream use of the resulting fraction.

| Parameter | Value | Notes |
| --- | --- | --- |
| Blood volume | About 200 μL | EDTA anticoagulated |
| Plasma centrifugation | 450 ×g, room temperature, 10 min | Upper layer is plasma |
| Lysis buffer | 500 μL + 1 mL rinse | 1× working solution |
| Lysis | Room temperature, 4 min | Time strictly |
| Cell centrifugation | 450 ×g, room temperature, 5 min | Discard supernatant |
| Product | Leukocyte-enriched fraction | Contains granulocytes, platelets, residual red blood cells |

{{< callout type="warning" emoji="⏱️" >}}
Lysis time and volume are laboratory-internal parameters. Prolonged lysis may reduce leukocyte recovery; residual red blood cells and granulocytes are expected residuals of this method and should not be judged by a "PBMC purity" standard.
{{< /callout >}}

{{< callout type="note" emoji="📝" >}}
Our lab's current animal SOP uses only 500 μL resuspension plus 1 mL rinse; it does not include a "top up to 4 mL" step. See Section 8 for the wording in an earlier draft.
{{< /callout >}}

## 5. Method Comparison and Product Assessment

### 5.1 Products Differ in Composition

The Ficoll product is density-defined PBMCs, mainly lymphocytes and monocytes; the lysis product is a leukocyte-enriched fraction that also contains granulocytes, platelets, and residual red blood cells. The two cannot be evaluated by the same "purity" standard.

### 5.2 Operational and Equipment Comparison

| Dimension | Method 1: Ficoll | Method 2: Red blood cell lysis |
| --- | --- | --- |
| Purity assessment | PBMC proportion can be assessed by CD45/scatter | Cannot be called "PBMC purity" |
| Centrifugation rounds | Gradient centrifugation + 2 washes | Plasma separation + post-lysis centrifugation |
| Equipment | 50 mL tubes, refrigerated centrifuge | 15 mL tubes, centrifuge |
| Key technique | Layering, interface, buffy coat aspiration | Lysis time and volume |
| Main risk | Interface disturbance, residual Ficoll | Under- or over-lysis, residual granulocytes |

### 5.3 Minimum Post-Isolation Quality Control

Neither SOP specifies counting, viability, or purity. As a recommendation, record at least the following after isolation; the actual release criteria should be set by our lab according to the downstream experiment.

| Metric | Applicable method | Recommended record |
| --- | --- | --- |
| Plasma appearance and volume | Both | Color, hemolysis or clotting, actual volume |
| Total cell count | Both | Hemocytometer or automated counter |
| Viability | Both | Trypan blue or AO/PI |
| Composition | Ficoll | Flow: CD45, CD3, CD19, CD14 |
| Composition | Lysis | The markers above plus a granulocyte marker (e.g., CD66b) |
| Residual red blood cells | Both | Microscopy or flow; especially important for the lysis product |
| Residual platelets | Ficoll | A second wash reduces them |

{{< callout type="note" emoji="📊" >}}
This section offers recommended quality control and does not replace the release criteria of our lab's controlled SOP. The "~95% purity" in an earlier draft is not supported by measured data from our lab and is not adopted here.
{{< /callout >}}

{{< callout type="note" emoji="🔀" >}}
The two products are not interchangeable. When density-defined PBMCs are required, do not substitute the lysis product.
{{< /callout >}}

## 6. Downstream Processing: RNA Extraction or Viable-Cell Cryopreservation

This is the only section that branches by downstream purpose. Sections 3 and 4 describe only the isolation products; which product you have determines what you can do downstream and what extra precautions are needed.

### 6.1 Check the Product First, Then Choose the Downstream

First confirm whether you have Ficoll PBMCs or a lysed leukocyte-enriched fraction, then confirm whether the downstream needs RNA or viable cells. See Table 6 in this section for the compatibility matrix.

### 6.2 RNA Extraction (TRIzol LS)

1. Lysed leukocyte pellet: resuspend in 600 μL TRIzol LS, lyse thoroughly, and transfer to a microcentrifuge tube; complete the rest of the extraction according to the product data sheet, or store at −80 °C.
2. Ficoll PBMCs: wash twice with PBS first to remove as much Ficoll and as many platelets as possible; fresh cells can be lysed directly. If the cells have been frozen, thaw quickly and lyse directly; do not freeze again.
3. Record the input cell number, lysis buffer volume, storage time, RNA yield, A260/280, and RIN (or gel result).

{{< callout type="note" emoji="🧾" >}}
RNA from the lysis product contains contributions from granulocytes and platelets; do not interpret the results as a pure PBMC transcriptome.
{{< /callout >}}

### 6.3 Viable-Cell Cryopreservation (10% DMSO + 90% FBS)

1. Count and check viability before freezing; if viability is too low, first review the isolation and washing steps.
2. Prepare 10% DMSO + 90% FBS freezing medium and pre-chill it; adding DMSO to FBS generates heat, so prepare it fresh.
3. Resuspend at the cell concentration set by our lab (e.g., 1–2×10⁶ cells/mL), aliquot 1 mL per cryovial, and label the sample ID, date, and cell number.
4. Bring the freezing container to room temperature 1–2 h in advance; place the cryovials in the container, freeze at −80 °C overnight, and transfer to liquid nitrogen the next day.
5. For recovery, thaw quickly in a 37 °C water bath, slowly dilute with pre-warmed medium, centrifuge to remove DMSO, then count and check viability.

An isopropanol freezing container usually provides a cooling rate of about −1 °C/min (consult the product data sheet); it must be brought to room temperature before use, and the isopropanol should be replaced periodically according to the data sheet.

The original SOP's "5 mL original blood : 1 mL freezing medium" is a reagent budgeting ratio, not a cell concentration; the actual aliquot volume should be determined from the count.

{{< callout type="warning" emoji="🧪" >}}
DMSO is toxic to cells at room temperature. Pre-chill the freezing medium, add DMSO dropwise, work quickly, and label the cryovials clearly.
{{< /callout >}}

{{< callout type="warning" emoji="☠️" >}}
TRIzol contains phenol and guanidine isothiocyanate. Work in a fume hood and wear gloves and goggles; dispose of waste as institutional organic waste. Do not pour it directly into chlorine-containing disinfectant.
{{< /callout >}}

### 6.4 Compatibility Matrix

| Isolation product | Downstream | Compatibility | Key reason |
| --- | --- | --- | --- |
| Lysed leukocyte-enriched fraction | RNA extraction with TRIzol LS | Recommended | No residual density medium; the cell pellet can be lysed directly |
| Lysed leukocyte-enriched fraction | Viable-cell cryopreservation | Not recommended (requires dedicated validation) | Not density-defined PBMCs; contains granulocytes, platelets, and residual red blood cells; viability not validated in this SOP |
| Ficoll PBMCs | Viable-cell cryopreservation | Recommended | Standard PBMC freezing route; Ficoll and platelets can be removed |
| Ficoll PBMCs | RNA extraction with TRIzol LS | Feasible (requires thorough washing) | Residual Ficoll may inhibit downstream enzymes; freeze–thaw may affect RNA integrity |
| Plasma | Separate storage | Recommended | Aliquot separately from cells to avoid repeated freeze–thaw |

The core message of this table is asymmetry: the lysis product is suitable for direct lysis and RNA extraction but is not a routine source for viable-cell cryopreservation; Ficoll PBMCs are suitable for viable-cell cryopreservation and can also yield RNA, but must be washed thoroughly. When both RNA and viable cells are needed, set aside a small aliquot for direct lysis before freezing; do not freeze–thaw repeatedly.

### 6.5 Serving Two Downstreams from One Sample

PBMC yields from 10 mL of human peripheral blood are usually enough to split: before freezing, take a small portion for direct lysis and RNA extraction, and freeze the rest; or freeze first and later take one vial for RNA. The leukocyte yield from about 200 μL of mouse whole blood is limited, so usually only one downstream can be prioritized; decide during experimental design and record the choice.

## 7. Troubleshooting

{{% details title="Troubleshooting" closed="true" %}}

**Method 1: Ficoll density gradient**

| Symptom | Possible cause | Action |
| --- | --- | --- |
| Buffy coat is thin or invisible | Blood stored too long, insufficient dilution, incorrect centrifugation | Process soon after collection; confirm ×g and at speed; check whether Ficoll has expired |
| Interface disturbed, layers unclear | Layering too fast, acceleration/deceleration too abrupt, shaking after centrifugation | Layer slowly; acceleration 3, deceleration 2; handle gently after centrifugation |
| Ficoll contaminates the product | Aspirated the buffy coat too deeply | Take less; repeat the layering separation if necessary |
| Red blood cell contamination | Aspirated the bottom pellet, Ficoll degraded | Do not aspirate the pellet; check Ficoll storage conditions |
| Platelet contamination | Insufficient washes | Add another wash; remove the supernatant carefully |
| Low viability | Processing took too long, shear stress, wrong temperature | Shorten processing time; pipette gently; keep at 20 °C throughout |

**Method 2: Red blood cell lysis**

| Symptom | Possible cause | Action |
| --- | --- | --- |
| Low recovery | Insufficient rinsing, over-lysis, cells lost with the supernatant | Keep the rinse step; control lysis at 4 min; leave a little liquid when discarding the supernatant |
| Many residual red blood cells | Lysis too short, lysis buffer degraded | Confirm the 1× working solution; optimize time or volume if needed |
| Over-lysis | Lysis too long, buffer concentration too high | Time strictly; use the volume validated by our lab |
| Clots | Insufficient mixing, difficult collection | Invert gently immediately after collection |
| Plasma hemolysis | Rough collection or mixing | Handle gently; record hemolysis |

**Downstream**

| Symptom | Possible cause | Action |
| --- | --- | --- |
| Low RNA yield | Too few input cells, incomplete lysis, residual Ficoll | Record cell number; lyse thoroughly; wash twice |
| Low A260/280 | Residual phenol or salt, protein contamination | Wash according to the data sheet; avoid aspirating the interphase |
| Ficoll inhibits downstream reactions | Buffy coat contaminated with Ficoll, insufficient washing | Aspirate carefully; increase the number of washes |
| Low viability after recovery | Freezing or thawing technique, DMSO toxicity, poor cell state | Pre-chill the freezing medium; thaw quickly; remove DMSO |
| Cell clumps | Insufficient dispersion before freezing, DNA release | Pipette gently before freezing; filter after recovery |

{{% /details %}}

## 8. Differences from the Lab SOP and Errata

This section records only textual and version differences; it does not change our lab's current controlled SOP. Follow the approved version when performing experiments. The items are grouped into terminology, inconsistent records, capacity warnings, and additions from earlier drafts.

| # | Item | Original or earlier draft | Treatment here | Explanation |
| --- | --- | --- | --- | --- |
| 1 | Serum vs plasma | The human SOP and an earlier draft call the upper layer "serum" | Standardized to "plasma" | After centrifuging EDTA-anticoagulated whole blood, the upper layer is by definition plasma; serum comes from a clot activator tube. This article uses "plasma" throughout to avoid confusion with clotted samples. |
| 2 | rpm vs ×g | Step 1: 2,000 rpm/450 ×g; step 8: 1,600 rpm/450 ×g | Main text uses only ×g | On the same rotor with the same radius, the two rpm values cannot both correspond to 450 ×g. Convert rpm for your rotor; the next version should record the rotor model and radius. |
| 3 | Tube capacity | 5 mL Ficoll plus 10 mL diluted blood, 15 mL total | Switched to 50 mL tubes | This exactly equals the nominal capacity of a 15 mL tube; headspace should be left in practice. A 50 mL tube is safer. |
| 4 | Plasma aliquoting | 10 mL blood aliquoted into two 1.5 mL microcentrifuge tubes | Aliquot into 4–5 tubes according to actual yield, or use 2 mL tubes | With 10 mL whole blood and a hematocrit of about 45%, plasma is about 5–6 mL; two 1.5 mL tubes hold at most 3 mL. |
| 5 | Washing after Ficoll | Only one wash | A second wash is written as "recommended" | Standard workflows usually wash twice; this article does not change the minimum steps of the original SOP. |
| 6 | Quality control | No count, viability, purity, or residual red blood cell assessment | Added recommended quality control | The original SOP did not specify it; this article adds recommendations without replacing release criteria. |
| 7 | "Top up to 4 mL" | Only in an earlier draft | Follow the current SOP: 500 μL plus 1 mL rinse | The current animal SOP does not top up to 4 mL; 4 mL is only an optional additional volume, and lysis efficiency and recovery must be validated locally. |
| 8 | Uncited numbers | ~95% purity, ~20/60 min, 1.077 g/mL, −1 °C/min | Not adopted | The earlier draft had no primary data or citations. Density follows the product data sheet; cooling rate follows the freezing-container data sheet. |
| 9 | Product naming | An earlier draft called it "contains granulocyte fragments"; the animal SOP called the lysis product PBMCs | Standardized to "leukocyte-enriched fraction" | After lysis, intact granulocytes, platelets, and residual red blood cells remain—not just fragments; the product is also not equivalent to density-defined PBMCs. |
| 10 | Human vs mouse Ficoll | Human SOP uses 1.077; mouse applicability not stated | Species difference made explicit | 1.077 is for human PBMCs; mice and rats usually require 1.084 medium with a scaled-down system. |
| 11 | Human SOP material list | Lists red blood cell lysis buffer | Material lists split according to the actual workflow | That reagent is not used in the Ficoll workflow; this article does not list it under Method 1. |

{{< callout type="note" emoji="📌" >}}
This article is an explanatory consolidation, not a replacement for the controlled SOP; if it conflicts with the approved version, the approved version prevails. The errata suggestions are only for the next SOP revision.
{{< /callout >}}

## 9. Related Methods

- [Indirect ELISA for detecting antibody binding to the SARS-CoV-2 Spike RBD]({{< relref "blog/sars-cov-2-spike-rbd-binding-elisa" >}}).
- [SARS-CoV-2 Spike pseudovirus neutralization assay (packaging, infectivity calibration, and neutralization)]({{< relref "blog/sars-cov-2-spike-pseudovirus-neutralization-assay" >}}).

## Other Resources

- Böyum A. Isolation of mononuclear cells and granulocytes from human blood. Isolation of mononuclear cells by one centrifugation, and of granulocytes by combining centrifugation and sedimentation at 1 g. *Scand J Clin Lab Invest Suppl.* 1968;97:77–89. PMID: 4179068. <https://pubmed.ncbi.nlm.nih.gov/4179068/> — the classic method for PBMC isolation by Ficoll density gradient.
- Fuss IJ, Kanof ME, Smith PD, Zola H. Isolation of whole mononuclear cells from peripheral blood and cord blood. *Curr Protoc Immunol.* 2009;Chapter 7:Unit 7.1.1–7.1.8. <https://doi.org/10.1002/0471142735.im0701s85> — a standardized protocol for PBMC isolation from human peripheral and cord blood.
- Panda SK, Ravindran B. Isolation of human PBMCs. *Bio-protocol.* 2013;3(3):e323. <https://doi.org/10.21769/BioProtoc.323> — concise procedural steps for human PBMC isolation.
- Mallone R, et al. Isolation and preservation of peripheral blood mononuclear cells for analysis of islet antigen-reactive T cell responses: position statement of the T-Cell Workshop Committee of the Immunology of Diabetes Society. *Clin Exp Immunol.* 2011;163(1):33–49. <https://doi.org/10.1111/j.1365-2249.2010.04272.x> — consensus recommendations for PBMC isolation, cryopreservation, and recovery.
- Diehl KH, et al. A good practice guide to the administration of substances and removal of blood, including routes and volumes. *J Appl Toxicol.* 2001;21(1):15–23. <https://doi.org/10.1002/jat.727> — a reference for mouse blood collection routes and volume limits.
- Product data sheets: Ficoll-Paque (consult the density and centrifugation recommendations for the model in use), TRIzol LS Reagent (Thermo Fisher), and Nalgene Mr. Frosty freezing container (isopropanol volume and replacement interval). Refer to the catalog numbers and versions currently used by the lab.
