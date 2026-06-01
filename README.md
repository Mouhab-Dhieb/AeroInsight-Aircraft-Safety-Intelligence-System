#  AeroInsight — Aircraft Safety Intelligence System

> **A production-grade aerospace BI platform** that transforms raw aviation accident data into structured KPIs, risk classification, and visual dashboards — simulating the inspection and safety monitoring workflows used by corporate organizations.

---

##  Dashboard Preview

| KPI Cards | Risk Distribution |
|:---:|:---:|
| ![KPI](charts/01_kpi_dashboard.png) | ![Risk](charts/02_risk_distribution.png) |

| Flight Phase Analysis | Temporal Trends |
|:---:|:---:|
| ![Phase](charts/04_flight_phase_analysis.png) | ![Trends](charts/05_temporal_trends.png) |

| Manufacturer Analysis | Priority Matrix |
|:---:|:---:|
| ![Mfr](charts/03_manufacturer_analysis.png) | ![Priority](charts/09_priority_matrix.png) |

---

##  System Architecture

```
4 Raw CSV Datasets  (336,000+ records)
         │
         ▼
┌─────────────────────────────┐
│  1. ETL Pipeline            │  Pandas · NumPy
│     ├── Column cleanup      │
│     ├── Date parsing        │
│     ├── Null handling       │
│     └── Text normalization  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  2. Feature Engineering     │  Business Logic
│     ├── Risk Level Engine   │  Critical / High / Medium / Low
│     ├── Failure Categories  │  Takeoff / Landing / Cruise
│     ├── Inspection Status   │  OPEN / CLOSED
│     └── Resolution Time     │  SLA simulation
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  3. SQL Database (SQLite)   │  aero.db
│     └── incidents table     │  150K rows
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  4. KPI Layer               │  Management metrics
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  5. Visualization (9 charts)│  Matplotlib · Seaborn
└─────────────────────────────┘
```

---

##  Key Performance Indicators

| Metric | Value |
|---|---|
|  Total Incidents Analyzed | 150,959 |
|  Critical Incidents | 2,686 |
|  Open Inspections | 147,213 |
|  Critical Rate | 1.8% |
|  Avg Resolution Time | 27.7 days |
|  Total Fatalities in Dataset | 35,638 |

---

##  Risk Classification Engine

| Condition | Risk Level | Inspection Status |
|---|---|---|
| Fatal + ≥3 fatalities | 🔴 Critical | OPEN |
| Any fatal injury | 🟠 High | OPEN |
| Serious injuries, no fatalities | 🟡 Medium | CLOSED |
| No injuries | 🟢 Low | CLOSED |

---

##  Key Insights

**1. Landing & Takeoff are highest-risk phases**
Landing (15,428) and Takeoff (12,493) together represent >65% of all phase-specific incidents. NDT inspection priority should focus on landing gear and engine systems.

**2. Safety trend is improving**
Annual incident counts show a measurable decline from mid-1990s through 2007, reflecting the impact of regulatory improvements and enhanced inspection protocols.

**3. VMC ≠ safe**
91% of incidents with known weather occurred in clear conditions (VMC), confirming that **pilot error and mechanical failure** are the dominant risk factors — not weather.

**4. Boeing has highest critical rate per incident**
Despite lower total volume than Cessna/Piper, Boeing incidents carry higher critical rates due to larger passenger load per event — relevant for commercial carrier risk assessment.

**5. Resolution time varies 9x across risk levels**
Critical incidents average 45 days vs. 5 days for Low-risk, confirming the need for automated triage to manage maintenance workload efficiently.

---

##  Project Structure

```
AeroInsight/
│
├── AeroInsight.ipynb          ← Main analysis notebook
│
├── data/
│   ├── airline_accidents.csv         ← NTSB main (150K rows)
│   ├── faa_incidents_data.csv        ← FAA incidents (100K rows)
│   ├── ntsb_aviation_data.csv        ← NTSB supplementary (85K rows)
│   ├── world_aircraft_accident_summary.csv  ← WAAS global (1.2K rows)
│   ├── aeroinsight_processed.csv     ← Cleaned, feature-engineered dataset
│   └── aero.db                       ← SQLite database
│
└── charts/
    ├── 01_kpi_dashboard.png
    ├── 02_risk_distribution.png
    ├── 03_manufacturer_analysis.png
    ├── 04_flight_phase_analysis.png
    ├── 05_temporal_trends.png
    ├── 06_inspection_workload.png
    ├── 07_damage_weather.png
    ├── 08_multi_source.png
    └── 09_priority_matrix.png
```

---

##  Stack & Tools

| Tool | Purpose |
|---|---|
| **Python 3.10** | Core language |
| **Pandas / NumPy** | Data manipulation & ETL |
| **SQLite3** | SQL database layer |
| **Matplotlib** | Charts & dashboards |
| **Seaborn** | Statistical visualizations |

---

##  Quick Start

```bash
# Clone
git clone https://github.com/Mouhab-Dhieb/AeroInsight-Aircraft-Safety-Intelligence-System.git
cd AeroInsight

# Install dependencies
pip install pandas numpy matplotlib seaborn

# Run notebook
jupyter notebook AeroInsight.ipynb
```

---

