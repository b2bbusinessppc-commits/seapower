# P002: Sea Power — Command of the Sea & Strategic Overextension

[![PHSL Series](https://img.shields.io/badge/PHSL_Series-P002-1f4e5f.svg)](https://www.pystrategylab.com/freehistorysimulator)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](requirements.txt)
[![Framework](https://img.shields.io/badge/Mesa_2.2.1_%7C_Streamlit-FF4B4B.svg)](requirements.txt)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**An Agent-Based Modeling (ABM) sandbox reconstructing Alfred Thayer Mahan's *Sea Power* thesis through the pre-1914 Anglo-German naval rivalry—and mapping maritime hegemony directly onto platform vs. vertically integrated business competition.**

> *"Whoever rules the waves rules the trade of the world; whoever rules the trade rules the wealth of the world."*  
> — Alfred Thayer Mahan, *The Influence of Sea Power upon History* (1890)

**Lab Portal:** [PHSL Free Historical Strategy Simulators](https://www.pystrategylab.com/freehistorysimulator)

---

## Overview

Why did an island power with modest domestic manufacturing sustain global hegemony over a continental industrial giant—and under what exact counterfactual conditions could the continental power break the blockade?

**P002: Sea Power** translates Mahanian geopolitics into a transparent, white-box Python simulation built with **Mesa** and **Streamlit**. Three heterogeneous nation agents—**United Kingdom (Sea Power)**, **Germany (Land Power)**, and the **Netherlands (Commercial Neutral)**—compete over wealth accumulation, trade compounding, naval tonnage, and maritime blockade dynamics.

Every simulation run produces both a **Historical Strategy Debrief** and an **MBA Business Debrief**, highlighting how geographic overhead (*Land Security Burden*) maps directly to corporate organizational drag and channel control.

---

## Model Mechanics

```
  Economic Cycle                  Resource Allocation                 Sea Control Rule
┌────────────────────┐          ┌───────────────────────┐          ┌──────────────────────────┐
│ Industry × Mult    │          │ Budget = 40% × Wealth │          │ Strongest / Runner-Up    │
│ + Merchant × Trade │ ───────▶ │ Net = Budget ×        │ ───────▶ │   > 1.20  ⇒ Blockade     │
│   Efficiency       │          │   (1 - Land Burden)   │          │   ≤ 1.20  ⇒ Contested    │
└────────────────────┘          └───────────────────────┘          │      (-5% Naval Attrit.) │
                                            │                      └──────────────────────────┘
                                            ▼
                         Split by National Strategy (Navy / Merchant / Industry)
                         Counterfactual Hook (Year 15): Germany triggers the
                         Tirpitz Plan (80% Navy) if Land Burden < 0.10
```

### Core White-Box Rules (`st_seapower.py`)

| Agent | Initial Allocation (`Navy / Merchant / Industry`) | Industrial Multiplier | Strategic Archetype |
| :--- | :---: | :---: | :--- |
| **United Kingdom** | `60% / 30% / 10%` | `1.5×` (`0.2×` if blockaded) | Maritime Hegemon / Global Platform |
| **Germany** | `30% / 20% / 50%` *(pivots to `80% / 0% / 20%` at Year 15 if `land_burden_ger < 0.10`)* | `4.0×` *(domestic industrial resilience)* | Continental Power / Vertical Integrator |
| **Netherlands** | `10% / 80% / 10%` | `1.5×` (`0.2×` if blockaded) | Pure Trade State / Niche Specialist |

- **Winner-Take-All Command of the Sea**: When the leading navy exceeds the runner-up by a ratio `> 1.2`, the leader establishes **Sea Control** (`trade_eff = 2.0`) and **blockades** all other agents (`trade_eff = 0.05`, merchant ship asset value collapses from `2.0` to `0.2`). Below `1.2`, the seas remain **Contested** and the top two navies suffer `5%` attrition per turn.
- **Land Security Burden**: Each turn, `40%` of wealth is budgeted for reinvestment, but only `budget × (1 - land_security_burden)` reaches productive/naval capital. High continental defense obligations quietly starve long-term compounding.
- **Total Power Index**:
  $$\text{TotalPower} = \text{Wealth} + 5 \cdot \text{Industry} + 15 \cdot \text{Navy} + v_{\text{ship}} \cdot \text{MerchantFleet}$$
  where $v_{\text{ship}} = 2.0$ normally and $0.2$ under blockade.

---

## Historical × MBA Strategy Mapping

| Geopolitical Concept | Corporate Strategy Equivalent | Real-World Archetype |
| :--- | :--- | :--- |
| **Command of the Sea** | Distribution & Ecosystem Control | Apple App Store, Amazon Prime |
| **Naval Strength** | Core R&D & Capital Moats | Proprietary chips, platform lock-in |
| **Merchant Fleet** | Supply Chain & Logistics Network | Global fulfillment & partner channels |
| **Maritime Blockade** | Sanctions, Standards Exclusion & De-platforming | Export controls, app store removal |
| **Land Security Burden** | Organizational Overhead & Legacy Drag | Bureaucracy, compliance, non-core divisions |
| **Tirpitz Plan Pivot** | All-In Saturation Investment | Full-stack industrial breakout (Huawei, BYD) |

---

## Parameters & Suggested Experiments

| Sidebar Control | Range (Default) | What It Tests |
| :--- | :---: | :--- |
| **German Land Security Burden** (`land_burden_ger`) | `0.00 – 0.80` (`0.50`) | Two-front continental drag vs. diplomatic security |
| **UK Land Security Burden** (`land_burden_uk`) | `0.00 – 0.50` (`0.05`) | Insular geographic dividend of an island power |
| **Simulation Horizon** (`simulation_years`) | `20 – 100` (`60`) | Compounding horizon for trade vs. industrial output |

**Recommended Counterfactual Runs:**
1. **Historical Baseline (`Ger = 0.50, UK = 0.05`)**: Observe *Pax Britannica*—UK trade compounding locks Germany under blockade despite Germany's `4.0×` industrial multiplier.
2. **Tirpitz Breakout (`Ger = 0.05, UK = 0.05`)**: Eliminate Germany's continental burden to trigger the Year 15 *Tirpitz Plan* (`80%` naval allocation) and watch vertical industrial resilience overturn maritime hegemony.
3. **Continental Overextension (`Ger = 0.50, UK = 0.40`)**: Raise UK's land burden to simulate an empire bogged down in land wars, testing how quickly maritime dominance erodes into a costly stalemate.

---

## Quick Start

### Prerequisites
- Python `3.9+`

### Installation & Run
```bash
git clone https://github.com/pystrategylab/seapower.git
cd seapower
pip install -r requirements.txt
streamlit run st_seapower.py
```

### Zero-Cold-Start Web Edition (`web/` — Cloudflare Pages Ready)
A pure client-side HTML/CSS/JS edition with 1:1 algorithmic parity to the Python source code is included under `web/` (zero backend, zero cold start):
```bash
python3 -m http.server 8080 --directory web
```
Deploy directly to **Cloudflare Pages** by connecting this repository and setting **Build output directory** to `web` (leave Build command empty), or launch via the unified [PHSL Simulators Portal](https://github.com/pystrategylab/phsl-simulators).

### Project Structure
```text
seapower/
├── st_seapower.py      # Mesa ABM engine + Streamlit interactive war room
├── requirements.txt    # Python dependencies (streamlit, mesa==2.2.1, matplotlib, pandas, numpy)
├── packages.txt        # System font package for CJK chart rendering on Linux
├── LICENSE             # MIT License
├── web/                # Zero-cold-start static HTML/CSS/JS edition (Cloudflare Pages)
└── README.md           # Documentation
```

---

## PHSL Open-Source Series

Part of the **Python Historical Strategy Lab (PHSL)** computational strategy collection (*"Code is Inference. Bleed in the code, to survive in reality."*):

| Project | Repository | Historical Prototype | Strategic Theme |
| :--- | :--- | :--- | :--- |
| **P002** | [**seapower**](https://github.com/pystrategylab/seapower) *(this repo)* | 1914 Anglo-German Naval Rivalry | Command of the Sea, Blockade & Overhead Drag |
| **P003** | [**landpower**](https://github.com/pystrategylab/landpower) | 1904 Trans-Siberian Railway | Heavy-Asset J-Curve & Interior Lines |
| **P004** | [**P004-The-Moat-Trap**](https://github.com/pystrategylab/P004-The-Moat-Trap) | 1940 Maginot Line & Ardennes | Static Moat Trap & Dynamic Capabilities |
| **P005** | [**Fabianism**](https://github.com/pystrategylab/Fabianism) | Second Punic War (Fabius vs. Hannibal) | Asymmetric Attrition & Disruptive Innovation |
| **P006** | [**Gentactix**](https://github.com/pystrategylab/Gentactix) | Battle of Changping & Real GIS Maps | Multi-Model AI Wargame & Geometry Adjudication |
| **P008** | [**P008-Ming-Silver-Crisis**](https://github.com/pystrategylab/P008-Ming-Silver-Crisis) | 1627–1644 Late Ming Silver Crisis | Deflation Death Spiral & Liquidity Crunch |

---

## License

Released under the [MIT License](LICENSE).  
Built by **Python Historical Strategy Lab (PHSL)** — [pystrategylab.com](https://www.pystrategylab.com) · [research@pystrategylab.com](mailto:research@pystrategylab.com)
