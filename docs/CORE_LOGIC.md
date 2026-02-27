# 🔄 Core Processing Logic

Dokumentasi alur logic utama plugin — dari input user hingga visualisasi akhir.

---

## Processing Pipeline Overview

```
User Input → Validation → Data Fetch → Processing → Polygon Generation → Layer Creation → Rendering
```

### Detailed Pipeline

```mermaid
flowchart TD
    A[User Input] --> B{Input Mode?}
    B -->|Database| C[Fetch DB Credentials]
    B -->|CSV| D[Read Local CSV Files]
    
    C --> E[Build SQL Query<br/>with filters]
    E --> F[Execute Query<br/>Aggregate KPI]
    
    D --> G[Parse CSV Data<br/>Map Columns]
    
    F --> H[KPI Data Dictionary]
    G --> H
    
    H --> I[Fetch Site Data<br/>from Google Sheets/CSV]
    I --> J{For each site row}
    
    J --> K[Determine Azimuth<br/>& Beamwidth]
    K --> L{Azimuth Mode?}
    
    L -->|With Logic| M[Apply HOS Type Logic<br/>or Preset A/B/C/D]
    L -->|Manual| N[Use Manual Input<br/>from Dialog]
    L -->|Direct| O[Use CSV Value<br/>Directly]
    
    M --> P[Match Cellname to KPI Data]
    N --> P
    O --> P
    
    P --> Q{Adaptive Mode?}
    Q -->|Standard| R[Standard Beam Pattern]
    Q -->|Adaptive| S[Adaptive Beam Scaling]
    
    R --> T[Add Feature to Layer]
    S --> T
    
    T --> U[Apply QML Style]
    U --> V[Add Layer to QGIS Group]
    V --> W[Render on Map Canvas]
```

---

## 1. Dual Mode Input

### Database Mode (IOH)
```
Logic Flow:
1. Fetch database credentials dari remote URL (CSV format)
2. Open QSqlDatabase connection (MySQL driver + SSL)
3. Build SQL query dengan parameter filtering:
   - Site ID (prefix matching)
   - Technology (4G/5G → different tables)
   - Days interval (date range)
   - Band filter (optional)
4. Execute query dan aggregate KPI:
   - PRB = SUM(numerator) / SUM(denominator) × 100
   - CQI = SUM(numerator) / SUM(denominator)
   - EUT = SUM(numerator) / SUM(denominator) / 1000 (Mbps)
   - TA = value dalam meter → convert ke km
5. Return Dictionary: {cell_key: {ta, prb, cqi, eut, ...}}
```

### Universal CSV Mode
```
Logic Flow:
1. Read local KPI CSV file
2. Map columns berdasarkan user-defined mapping:
   - Cellname column → identifier
   - PRB, TA, CQI, EUT columns → KPI values
   - Band column → filtering
3. Parse dan convert values ke format internal
4. Return List of dictionaries
```

---

## 2. KPI Aggregation Logic

### Sector Level Aggregation
```
Pseudocode:
FOR setiap cell yang masuk ke sector yang sama:
    numerator_prb += cell.prb_numerator
    denominator_prb += cell.prb_denominator
    numerator_cqi += cell.cqi_numerator
    denominator_cqi += cell.cqi_denominator
    ...

sector_prb = numerator_prb / denominator_prb × 100
sector_cqi = numerator_cqi / denominator_cqi
sector_eut = numerator_eut / denominator_eut / 1000
```

### Cellname Level
```
Pseudocode:
FOR setiap cell individual:
    cell_prb = cell.prb_numerator / cell.prb_denominator × 100
    cell_cqi = cell.cqi_numerator / cell.cqi_denominator
    ...
```

### Zero-KPI Exclusion
```
Logic:
IF semua KPI values == 0:
    SKIP cell/sector (tidak divisualisasikan)
    LOG "Skipping zero-KPI cell: {cellname}"
```

---

## 3. Site Data Processing

### Site Data Source
```
Logic:
1. Fetch site CSV dari URL (Google Sheets published CSV)
2. Cache site data ke local disk (24 jam expiry)
3. Parse CSV: Site_ID, EUtranCell, Latitude, Longitude, Azimuth, Ant_BW, Sector, Class_Cell
4. Group by Site_ID
5. Filter relevant rows untuk input Site ID
```

### 3-Tier Cellname Matching Algorithm
```
Pseudocode:
FUNCTION match_cellname(cellname, sector, site_id, kpi_data):
    
    # Priority 1: Exact match
    IF cellname EXISTS di kpi_data:
        RETURN kpi_data[cellname]
    
    # Priority 2: Site + Band + Sector match
    FOR each entry di kpi_data:
        IF entry.site_id == site_id 
           AND entry.band == extract_band(cellname)
           AND entry.sector == sector:
            RETURN entry
    
    # Priority 3: Site + Sector match (tanpa band)
    FOR each entry di kpi_data:
        IF entry.site_id == site_id 
           AND entry.sector == sector:
            RETURN entry
    
    RETURN None  # No match found
```

---

## 4. Azimuth Processing

### HOS Type Detection Logic (4G)
```
Pseudocode:
FUNCTION get_hos_type_4g(cellname):
    pattern = extract_pattern(cellname)
    
    IF pattern matches "*_A*":
        IF count_class_A_in_sector >= 4:
            RETURN "HOS-A"
        ELSE:
            RETURN "MM-A"  # Multi-Modem type A
    
    IF pattern matches "*_B*": RETURN "HOS-B" or "MM-B"
    IF pattern matches "*_C*": RETURN "HOS-C" or "MM-C"
    IF pattern matches "*_D*": RETURN "HOS-D" or "MM-D"
    
    RETURN "Non-HOS"
```

### Azimuth + Beamwidth Calculation per HOS Type
```
Pseudocode:
FUNCTION calculate_azimuth(hos_type, base_azimuth, base_beamwidth):
    SWITCH hos_type:
        CASE "HOS-A":
            # 4 beams: offsets [-42, -12, +12, +44], BW=30°
            RETURN (base_azimuth + offset, 30)
        
        CASE "HOS-B":
            # 3 beams: offsets [-60, 0, +60], BW=60°
            RETURN (base_azimuth + offset, 60)
        
        CASE "HOS-C":
            # 2 beams: offsets [-30, +30], BW=60°
            RETURN (base_azimuth + offset, 60)
        
        CASE "HOS-D":
            # 1 beam: offset [0], BW=120°
            RETURN (base_azimuth, 120)
        
        CASE "Non-HOS":
            # 1 beam: offset [0], BW=original (65°)
            RETURN (base_azimuth, base_beamwidth)
```

---

## 5. Processing Orchestration

### Main Process Flow (Simplified)
```
Pseudocode:
FUNCTION on_process(dialog_params):
    site_id = dialog.site_id
    days = dialog.days_interval
    technology = dialog.technology          # "4G" or "5G"
    ta_source = dialog.ta_source            # "average", "distr80", "pmta"
    kpi_vis = dialog.kpi_visualization      # "PRB", "TA", "CQI", "EUT"
    az_mode = dialog.azimuth_mode           # "logic", "manual", "direct"
    aggregation = dialog.aggregation_level  # "sector", "cellname"
    bands = dialog.selected_bands           # ["L1800", "L2100"] or None
    
    # 1. Fetch site data
    site_data = fetch_site_csv(url, use_cache=True)
    
    # 2. Filter site data by site_id
    site_rows = [r for r in site_data if r.site_id.startswith(site_id)]
    
    # 3. Fetch KPI data
    IF input_mode == "database":
        kpi_data = get_kpi_data(site_id, technology, days, bands)
    ELSE:
        kpi_data = read_csv(kpi_file)
    
    # 4. Process visualization
    process_csv(site_rows, site_id, kpi_data, 
                ta_source, kpi_vis, az_mode, 
                aggregation, bands, labels...)
```

---

## 6. Date Mode Logic

### Days Interval Mode
```
Logic:
- Query KPI data untuk N hari terakhir
- Aggregasi: SUM seluruh hari
- Example: days=7 → data 7 hari terakhir
```

### Custom Date Range Mode
```
Logic:
- User pilih start_date dan end_date
- Query KPI data antara start_date dan end_date
- Aggregasi: SUM seluruh range
```

---

## 7. Band Filtering Logic

```
Pseudocode:
FUNCTION apply_band_filter(kpi_data, selected_bands):
    IF selected_bands is None or empty:
        RETURN kpi_data  # No filter, gunakan semua
    
    filtered = {}
    FOR each cell in kpi_data:
        cell_band = extract_band(cell.cellname)
        IF cell_band IN selected_bands:
            filtered[cell.key] = cell
    
    RETURN filtered
```

Band diextract dari pattern cellname:
- `*_L18_*` → L1800
- `*_L21_*` → L2100
- `*_5G21_*` → 5G2100
- `*_N26_*` → N2600
