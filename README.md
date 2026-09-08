# Large-Span Arched Steel Roof Structure – Design and Analysis

##  Project Overview

This project presents the **structural design and analysis of a large-span arched steel roof structure integrated with a space-frame system**.

The proposed structure is intended for modern infrastructure applications such as **land ports and industrial buildings**, where large unobstructed spaces are required. An arched roof configuration is adopted to achieve efficient load distribution, structural stability, and architectural appeal.

The structure is analyzed for the governing loading conditions relevant to the project location in **Bengaluru, India**, including:

- Dead Load (DL)
- Live Load (LL)
- Wind Load (WL)
- Seismic Load (EQ)
- Temperature Load (TL)

The structural analysis and member verification are carried out using **STAAD.Pro 2025**, with the design based on relevant Indian Standards.

---

##  Design Objectives

The primary objectives of the project are:

- Design and analyze a **large-span arched steel roof structure**.
- Provide a large unobstructed internal space.
- Maintain a **25 m clear height**.
- Develop an efficient **space-frame structural system** for load distribution.
- Consider dead, live, wind, seismic, and temperature effects.
- Verify structural strength and serviceability.
- Evaluate support reactions and internal force distribution.
- Ensure that the modeled structural members satisfy the adopted design criteria.

---

#  Project Details

| Parameter | Value |
|---|---|
| **Structure Type** | Long-span steel roof structure – Space Frame |
| **Location** | Bengaluru, India |
| **Building Length (X)** | 50 m |
| **Building Width (Z)** | 72 m |
| **Building Plan** | 72 m × 50 m |
| **Clear Height** | 25 m |
| **Column Spacing** | 12 m |
| **Analysis Software** | STAAD.Pro 2025 |
| **Support Condition** | Fixed supports at column bases |

---

#  Structural System

The proposed structural system consists of an **arched steel space-frame roof supported on steel columns**.

The arched configuration provides a large column-free roof area while allowing the roof members to participate in an efficient three-dimensional load-transfer system.

### Structural Members

| Structural Component | Section |
|---|---|
| **Columns** | ISHB 450 |
| **Purlins** | ISA 200 × 200 × 25 |
| **Web Members** | ISA 200 × 200 × 20 |
| **Bracing Members** | ISA 200 × 200 × 20 |
| **Column Bases** | Fixed Supports |

---

#  Project Files

The repository contains the following files:

| File | Description |
|---|---|
| `README.md` | Project overview, methodology, loading, design criteria, and results |
| `Report.pdf` | Detailed project report and analysis documentation |
| `Structure1.std` | Complete STAAD.Pro structural model |

##  STAAD.Pro Model

The complete **STAAD.Pro model** is included in this repository.

###  [Download Structure1.std](./Structure1.std)

Download the `.std` file and open it using **STAAD.Pro** to view and examine the structural model.

The model contains the structural geometry, member definitions, supports, loading conditions, and analysis setup used for the project.

> **Software:** STAAD.Pro 2025  
> **File:** `Structure1.std`

---

#  Analysis Methodology

The structural analysis follows the general workflow:

```text
Structural Geometry
        ↓
Structural System Selection
        ↓
Member Selection
        ↓
Section Assignment
        ↓
Support Definition
        ↓
Load Definition
        ↓
Load Combinations
        ↓
STAAD.Pro Analysis
        ↓
Member Design Checks
        ↓
Serviceability Verification
        ↓
Result Interpretation
