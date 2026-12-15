# ⚡ Electricity Consumption Analysis — Power BI Dashboard

An end-to-end Business Intelligence solution built in **Microsoft Power BI (PBIP / TMDL / PBIR)** that analyzes **3,000 smart-meter readings** across **12 facilities**, **4 sectors**, and **4 Karnataka cities** (2025–2026) to deliver actionable insights into electricity demand, Time-of-Day (ToD) tariff exposure, solar renewable offset, power factor penalties, and Scope-2 carbon emissions.

---

## 📊 Portfolio KPI Highlights (2025–2026)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Gross Electricity Consumption** | `2.59M kWh` | Total facility load across 12 smart meters |
| **Net Grid Consumption** | `2.21M kWh` | Billed utility grid draw (`+5.4%` YoY in 2026) |
| **Solar Renewable Offset** | `14.6%` (`378.9K kWh`) | On-site solar PV generation (~271.3 Tons CO₂ avoided) |
| **Total Electricity Spend** | `₹24.53M` | Avg `₹11.10 / kWh` (incl. demand charges, tax & cess) |
| **Average Power Factor** | `0.924` | `₹1,99,047` in avoidable penalties when PF `< 0.90` |
| **Total Carbon Footprint** | `1,582.8 Tons CO₂e` | Calculated at `0.716 kg CO₂e / Net Grid kWh` |
| **Load Utilization / Outages** | `68.4%` / `158.8 hrs` | Max Peak Demand: `1,026.0 kW` |

---

## 🖥️ Dashboard Architecture (3 Interactive Pages)

All three pages share a corporate energy theme (`1280×720`), a horizontal **Page Navigator**, and **4 globally synchronized slicers** (`Year`, `Season`, `Sector`, `City`):

1. **Executive Overview**
   - 5 KPI cards (`Gross kWh`, `Net Grid kWh`, `Solar Offset %`, `Total Energy Cost`, `YoY Growth %`).
   - Monthly Net Grid vs. Energy Cost combo chart, Sector Share donut chart (`Industrial 59.2%`), Facility Net Grid vs. Solar Offset bar chart, and City comparison column chart.
2. **Tariff & Peak Load**
   - 4 KPI cards (`Total Energy Cost`, `Avg Cost per kWh`, `Max Peak Demand`, `Total PF Penalty`).
   - 100% Stacked Bar of Time-of-Day consumption (`Peak 18:00–22:00` = `24.1%` / `₹6.55M`), Ambient Temp vs. Consumption scatter plot, Weekday vs. Weekend cost comparison, and Monthly Unit Cost trend.
3. **Power Quality & ESG**
   - 4 KPI cards (`Avg Power Factor`, `Load Utilization %`, `Total Outage Hours`, `Total CO₂ Tons`).
   - Facility PF Penalty & Outage Hours bar chart, Monthly CO₂ Emissions vs. Solar Offset area chart, and a full-width 10-column Facility Diagnostic Scorecard.

---

## 🗄️ Data Model & Tech Stack

- **Source Data**: `Electricity_Consumption_Analysis_Dataset.xlsx` (Star-Schema Excel Workbook)
  - `Fact_Consumption` (`3,000` rows)
  - `Dim_Meters` (`12` facilities across Bengaluru, Hubballi, Mysuru, Mangaluru)
  - `Dim_Tariff` (`4` sector tariff slabs with ToD rates, fixed charges & taxes)
  - `Dim_Date` (`730` calendar days, `2025–2026`, with `Month_Name` sorted by `Month_Num`)
- **Relationships**: Active single-direction `1:*` links (`Dim_Date → Fact_Consumption`, `Dim_Meters → Fact_Consumption`, `Dim_Tariff → Dim_Meters`) with zero ambiguous filter paths.
- **DAX Engine**: 13 standardized measures housed in `_Measures` with INR (`₹`) currency formatting.
- **Tools**: Microsoft Power BI Desktop (`.pbip`, TMDL, PBIR), DAX, Power Query, Microsoft Excel.

---

## 📁 Repository Structure

```text
├── Electricity_Consumption_Dashboard.pbip              # Power BI Project entry file
├── Electricity_Consumption_Dashboard.Report/           # PBIR report pages, visuals & theme
├── Electricity_Consumption_Dashboard.SemanticModel/    # TMDL tables, relationships & 13 DAX measures
├── Electricity_Consumption_Analysis_Dataset.xlsx       # Complete 5-sheet Excel dataset
├── Electricity Consumption Analysis — Power BI Presentation (1).pptx  # 15-slide project presentation
└── .gitignore                                          # Excludes local Power BI cache files
