# Patent Portfolio Map

## Cools Rubin Ultra 4-GPU Realization

This document maps the patent-filed invention axes that together form the Cools manufacturing architecture for an ultra-large four-GPU package.

> **The portfolio is intentionally heating-method agnostic.**  
> **The foundational process axis is upper-side solid-conduction cooling with pressure held through joint solidification.**

---

## 1. Portfolio architecture

```text
LEVEL A — Core cooling and solidification control
LEVEL B — Heating compatibility and interface-selective heating
LEVEL C — Pre-rigidized interposer architecture
LEVEL D — Four-GPU region-specific mechanics and cooling openings
LEVEL E — Production tooling and molding manufacturability
LEVEL F — Package-substrate restraint and final residual-curvature control
```

```mermaid
flowchart TD
    A[Upper solid-conduction cooling] --> B[Pressure-held rapid solidification]
    B --> C[Pre-rigidized interposer module]
    C --> D[Four-GPU region-specific reinforcement]
    D --> E[Package-substrate restraint]
    E --> F[Residual-curvature sealing]
    G[Upper / lower / dual-side heating] --> B
    H[Optional interface-selective optical heating] --> B
    I[Molding tools and backside protection] --> C
```

---

# LEVEL A — Core cooling and solidification control

## A1. Substrate-attach thermal clutch: upper solid-conduction cooling

**Technical document:** `L2 서멀클러치(상하모두가열)(1).docx`

### Protected engineering axis

- upper high-conductivity shuttle contacting the package surface;
- conversion from air/gas convection to solid-conduction heat pickup;
- maintained pressure and flatness restraint during cooling;
- pressure release only after joint solidification or stiffness recovery;
- thermal pickup and remote thermal dump as separate states;
- thermal dump overlapped with handling of the next assembly;
- optional preheating of the upper surface to reduce through-thickness thermal gradients;
- active or passive shuttle actuation; and
- segmented/tiled cooling for large-area uniformity.

### Role in the four-GPU platform

This is the **main process axis**. It does not require a specific heating direction.

```text
Any suitable bonding heat
→ upper solid contact
→ rapid heat pickup
→ pressure-held solidification
```

---

## A2. Asymmetric thermal-clutch bonding

**Patent title:** *Semiconductor Bonding Method, Bonding Apparatus and Bonding Assembly Using an Asymmetric Thermal Clutch*

### Protected engineering axis

- thermal-resistance section adjacent to the joint;
- larger thermal-capacity section farther from the joint;
- the same passive structure acting as a heat barrier during heating and a heat-removal path during cooling;
- thermal-RC and time-constant design;
- optical and contact-heating embodiments; and
- optional integration into the workpiece or bond head.

### Role

Provides the general physics and broad protection for compressing the joint temperature-time profile from a long plateau to a sharp pulse.

---

## A3. Transparent pressing bond head with area-source flat-top light

**Patent title:** *Semiconductor Bonding Method and Apparatus Using a Transparent Pressing Bond Head with an Asymmetric Thermal Clutch for Area-Source Flat-Top Light*

### Protected engineering axis

- transparent bond head transmitting a flat-top area beam;
- simultaneous optical transmission and mechanical pressure;
- large thermal-capacity section plus joint-side thermal-resistance section;
- uniform gap and absorption under pressure;
- pressure held through rapid cooling and solidification;
- panel-level simultaneous bonding; and
- replaceable optical/thermal tool cartridges.

### Role

Protects a large-area optical implementation in which the pressure head itself performs optical, mechanical and thermal functions.

---

## A4. Dual-transmission through bond head and workpiece

**Patent title:** *Semiconductor Bonding Method and Apparatus Using Sub-bandgap Light Transmitted Through Both a Bond Head and a Workpiece with a Transparent Pressing Asymmetric Thermal Clutch*

### Protected engineering axis

- wavelength transmitted by both bond head and workpiece;
- absorption confined to the bonding interface;
- upper, lower and side supplementary illumination;
- recycling of unabsorbed light by a lower reflector;
- pressure-held rapid solidification; and
- thermal-clutch cooling through the transparent head.

### Role

Extends interface-selective heating to thick, stacked and large-area assemblies while preserving the same cooling and solidification core.

---

## A5. Stiffener-rigidized workpiece plus thermal-clutch cooling

**Patent title:** *Semiconductor Bonding Method, Apparatus and Semiconductor Module Combining a Stiffener-Rigidized Workpiece, Sub-bandgap Backside Irradiation and a Pressing Asymmetric Thermal Clutch*

### Protected engineering axis

- stiffener creating a rigid in-plane reference;
- pressure suppressing remaining local warp and gap variation;
- optional backside sub-bandgap interface heating;
- stiffener functioning as a cooling heat-capacity body;
- heat extraction rather than compensating upper heating; and
- maintained pressure through joint solidification.

### Role

Directly joins mechanical pre-rigidization with rapid conduction cooling and pressure-held freezing of geometry.

---

# LEVEL B — Heating compatibility and optional optical interface heating

## B1. Wavelength-selective lower optical bonding

**Patent title:** *Wavelength-Selective Sub-bandgap Optical Bonding Method for Interposer-to-Substrate Assembly and Semiconductor Package Thereof*

### Protected engineering axis

- light transmitted through an interposer or substrate;
- absorption at a barrier metal or interface absorber;
- lower-side, upper-side or dual-side illumination;
- die-shadow avoidance through lower illumination;
- full-field, selective-area, scanning or mask-patterned illumination;
- local heating of C4, microbump, Cu-Cu or hybrid-bond interfaces; and
- reduced global thermal expansion.

### Role

Optional high-performance heating path. It reduces heat input but does not replace the core upper conduction-cooling axis.

---

## B2. Die-top stiffener plus interface-selective optical bonding

**Patent title:** *Warpage-Reduced Semiconductor Package Using a Stiffener-Rigidized Interposer Module and Interface-Selective Optical Bonding, and Manufacturing Method Thereof*

### Protected engineering axis

- stiffener integrated before interposer-to-substrate joining;
- selective heating at the joint interface;
- mechanical and thermal synergy rather than independent measures;
- temporal heat confinement plus spatial heat extraction;
- stiffness–heating-locality matching window;
- lower/side optical path without die shadow; and
- panel-level bonding based on rigid-module coplanarity.

### Role

Protects the combined route where the bending-force source is reduced optically and remaining geometric freedom is removed mechanically.

---

# LEVEL C — Pre-rigidized interposer architecture

## C1. Die-top-bonded stiffener member

**Patent title:** *Semiconductor Package Including Die-Top-Bonded Stiffener Member and Warpage Reduction Method Thereof*

### Protected engineering axis

- stiffener bonded to one or more die top surfaces before package-substrate joining;
- multiple dies tied into one rigid body;
- compensation for different die heights;
- matched stiffness, thickness and CTE window;
- stiffener as both manufacturing reinforcement and first-stage heat spreader; and
- hierarchical cooling with an external secondary heat spreader.

### Role

Broad structural protection for pre-rigidizing a multi-die interposer module before the critical joining step.

---

## C2. Molding-based interposer with thermal-mechanical insert

**Patent title:** *Molding-Based Interposer Package Including High-Thermal-Conductivity Low-Thermal-Expansion Insert and Method for Reducing Reflow Warpage Thereof*

### Protected engineering axis

- positioned solid insert embedded within molding material;
- higher conductivity and lower CTE than the molding body;
- local stiffness, neutral-axis and heat-spreading control;
- ring, tile, island, mesh, slit and perforated forms;
- reinforcement based on a measured or simulated warpage map; and
- use in molded interposers with local silicon bridges.

### Role

Provides broader embedded-insert protection beyond a single plate material or geometry.

---

## C3. Generic EMC-embedded pre-reinforced interposer module

**Patent title:** *Pre-Reinforced Interposer Module Having Stiffener Plate Embedded in EMC Molding Layer to Pre-Increase Module Bending Stiffness Prior to Subsequent C4 Reflow, Manufacturing Method Thereof, and Semiconductor Package*

### Protected engineering axis

- stiffener embedded during EMC molding;
- independent module completed before C4 joining;
- equivalent bending stiffness at least 1.5× an unreinforced module;
- broad coverage of solid plate, perforated, frame, cellular, graded-thickness, slotted and segmented forms; and
- external cooling alignment after molding.

### Role

This is the broad parent architecture for preventing warpage before it is created.

---

## C4. Neutral-axis-offset stiffener placement

**Patent title:** *Pre-Reinforced Molding-Embedded Interposer Module Having a Stiffener Plate Spaced Apart from a Neutral Axis, and Method of Suppressing Warpage of a Semiconductor Package Using the Same*

### Protected engineering axis

- stiffener centroid intentionally spaced from the composite neutral axis;
- section moment of inertia increased without increasing plate mass;
- vertical position controlled during molding;
- application to four-GPU and large-body packages; and
- combination with cooling openings and region-specific reinforcement.

### Role

Extracts maximum bending stiffness from the same material and thickness.

---

# LEVEL D — Four-GPU-specific mechanics and cooling paths

## D1. Region-specific reinforcement for four or more GPU dies

**Patent title:** *Pre-Reinforced Interposer Module With Region-Specific Stiffener Distribution for Warpage Suppression of Large-Area AI Accelerator Package Having Four or More GPU Dies and Eight or More HBM Stacks, Manufacturing Method Thereof, and Semiconductor Package Using the Same*

### Protected engineering axis

- four or more GPU dies and eight or more HBM stacks;
- reinforcement aligned to GPU gaps, HBM gaps and long-edge ends;
- greater stiffness density, thickness or section moment at the ends than at the center;
- lever-effect compensation;
- cross, comb, frame, graded-end and segmented reinforcement; and
- direct linkage to C4 yield at outer GPU locations.

### Role

This is the most direct package-layout IP for the Rubin Ultra four-GPU manufacturing problem.

---

## D2. GPU-footprint cooling openings

**Patent title:** *Pre-Reinforced Molding-Embedded Interposer Module Having an Opening Corresponding to a Heat-Generating Die Region for Direct Cold Plate Contact, Manufacturing Method Thereof, and Semiconductor Package Using the Same*

### Protected engineering axis

- opening aligned to each high-heat die footprint;
- direct or thin-TIM cold-plate contact;
- reinforcement retained over HBM and edge regions;
- structural and thermal paths physically separated;
- vapor-chamber, cold-plate, lidless and immersion-cooling embodiments; and
- simultaneous control of junction temperature and warpage.

### Role

Prevents the stiffener architecture from sacrificing operational GPU cooling.

---

## D3. Stress-relief slots and slits

**Patent title:** *Stiffener Plate Having Stress-Relief Slot or Slit Pattern, Pre-Reinforced Interposer Module Including the Same, Manufacturing Method Thereof, and Semiconductor Package*

### Protected engineering axis

- elongated slots with high length-to-width ratio;
- slots crossing dominant CTE stress paths;
- rounded or chamfered ends;
- controlled open-area fraction;
- edge, corner and die-gap alignment; and
- combination of stiffness retention, stress interruption and molding flow.

### Role

Reduces cracking and delamination risk created by adding a high-stiffness plate to an EMC structure.

---

# LEVEL E — Production tooling and molding manufacturability

## E1. EMC mold with integrated stiffener positioning

**Patent title:** *EMC Molding Mold Integrated With Stiffener Positioning Means, Manufacturing Method of Pre-Reinforced Interposer Module Using the Same, and Pre-Reinforced Interposer Module Manufactured Thereby*

### Protected engineering axis

- pins, magnetic holding, vacuum holding or spacers integrated into the mold;
- control of planar and vertical stiffener position;
- alignment of gates, vents and vacuum channels with the stiffener layout;
- panel-level simultaneous molding; and
- support for segmented region-specific plates.

### Role

Converts the structural concept into repeatable production tooling.

---

## E2. Backside-connection protective molding carrier

**Patent title:** *EMC Molding Carrier Assembly Protecting Interposer Backside Connections With a Protective Film, Pre-Reinforced Interposer Module Formed Using the Same, Manufacturing Method Thereof, and Semiconductor Package*

### Protected engineering axis

- compressible protective film contacting or partially receiving C4/UBM structures;
- prevention of EMC flash and backside contamination;
- removal without harmful residue;
- simultaneous stiffener positioning and molding; and
- panel-level carrier architecture.

### Role

Protects the C4 side while pre-reinforcement is integrated on the opposite side.

---

# LEVEL F — Package-substrate restraint and final residual-curvature control

## F1. Edge reinforcement carrier for C4 reflow

**Patent title:** *Edge Reinforcement Carrier for Suppressing Package Substrate Warpage During C4 Reflow and Method of Manufacturing Semiconductor Package Using the Same*

### Protected engineering axis

- temporary or permanent reinforcement attached to the package-substrate edge before C4 reflow;
- closed frame, segmented sides, corner patches and cross-reinforced forms;
- removable and reusable carrier options;
- control of substrate end displacement during the liquidus window; and
- integration with later BGA reinforcement.

### Role

Controls the lower workpiece, preventing an independently warped package substrate from defeating the rigidized interposer module.

---

## F2. Counter-curvature residual-stress sealing during underfill cure

**Patent title:** *Interposer Package Wherein Natural Warpage is Counter-Compensated by Residual Stress Sealing Through External Counter-Curvature Application During Underfill Curing Step, Forming Method Thereof, and Semiconductor Package*

### Protected engineering axis

- measurement of natural post-join warpage;
- application of opposite curvature while underfill is uncured;
- mechanical, vacuum, magnetic, pneumatic, thermal-gradient or curved-carrier actuation;
- curing under counter-curvature;
- residual stress retained after fixture removal; and
- combination with pre-reinforcement.

### Role

Removes the last residual curvature after the main cooling and mechanical-control stages.

---

# 2. Portfolio-to-failure-mode matrix

| Reported / expected failure mode | Primary patent axes |
|---|---|
| Long hot residence after joint melting | A1, A2, A3, A4, A5 |
| Joint geometry changes before solidification | A1, A3, A5 |
| Global thermal-expansion bending | B1, B2, C1, C3 |
| Outer-GPU lever-effect displacement | D1, C4 |
| Uniform stiffener does not match warpage map | D1, C2, C4 |
| GPU cooling blocked by reinforcement | D2 |
| Stiffener introduces EMC stress and delamination | D3 |
| Stiffener position varies during molding | E1 |
| C4/UBM contaminated during pre-reinforcement molding | E2 |
| Package substrate bends independently | F1 |
| Small residual warp remains after all primary measures | F2 |
| Existing heating tool must be preserved | A1 with existing upper/lower/dual heating |
| Further global heat reduction is needed | B1, B2, A3, A4, A5 |

---

# 3. Layered protection strategy

## Broadest common concept

```text
Upper high-conductivity solid-contact cooling
+ pressure held through joint solidification
+ heating-method independence
```

## Structural prevention

```text
Pre-rigidized interposer
+ region-specific reinforcement
+ neutral-axis-offset placement
```

## Cooling–reinforcement coexistence

```text
GPU cooling openings
+ structural ribs over gaps and edges
```

## Manufacturing implementation

```text
Positioning mold
+ protective carrier film
+ panel-level molding
```

## Complete package control

```text
Interposer-module restraint
+ package-substrate edge restraint
+ underfill residual-stress sealing
```

---

# 4. Recommended claim-chart grouping for strategic discussions

### Group 1 — Thermal-compression bonder manufacturers

- A1, A2, A3, A4, A5
- emphasis on retrofit, takt, pressure-held solidification and cooling uniformity

### Group 2 — Advanced packaging foundries and OSATs

- C1–C4, D1–D3, E1–E2, F1–F2
- emphasis on four-GPU manufacturability, C4 yield and process integration

### Group 3 — GPU / AI accelerator companies

- A1, C1, C4, D1, D2, F1, F2
- emphasis on restoring the four-GPU single-package roadmap

### Group 4 — Cold-plate and thermal-module companies

- A1, D2
- emphasis on process cooling during manufacture and direct operational cooling after manufacture

### Group 5 — Optical bonding equipment companies

- A3, A4, A5, B1, B2
- emphasis on optional interface-selective heating combined with mandatory rapid solidification control

---

# 5. Transaction scope

The portfolio may support:

- joint technical evaluation;
- bonding-tool retrofit;
- thermal-clutch module supply;
- package-architecture licensing;
- device- or field-limited exclusive rights;
- joint qualification with a foundry or OSAT;
- transfer of a relevant patent family; or
- broader acquisition of the associated technology business.

Publication of this map does not constitute a license or permission to practice any described invention.

---

## Contact

**Cools Inc.**  
Jinhyun Cho  
Email: jhcho@cools.co.kr  
Email: jhcho9494@naver.com  
Mobile: +82-10-2280-9414
