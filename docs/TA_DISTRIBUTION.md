# 📏 TA Distribution Logic

Dokumentasi logic perhitungan TA (Timing Advance) Distribution.

---

## 3 Metode Perhitungan TA

| Metode | Sumber Data | Deskripsi |
|--------|-------------|-----------|
| **TA Average** | `AVERAGE_TA_NUM / AVERAGE_TA_DEN` | Rata-rata TA dari KPI harian |
| **TA Distr80/90** | `Distr80` atau `Distr90` column | Langsung dari pre-calculated database field |
| **TA pmTaInit2Distr** | `pmTaInit2Distr` array | Perhitungan custom dari histogram 12-index |

---

## TA from pmTaInit2Distr — Core Logic

### TA Index Mapping (12 Index)

pmTaInit2Distr adalah array 12 integer yang merepresentasikan **distribusi count** user pada setiap range jarak:

```
Index  │  Range Start  │  Range End   │  Distance Description
───────┼───────────────┼──────────────┼─────────────────────
  0    │       0 m     │     78.2 m   │  Sangat dekat
  1    │    78.2 m     │    234.6 m   │  Dekat
  2    │   234.6 m     │    547.4 m   │  Sedang dekat
  3    │   547.4 m     │  1,016.6 m   │  Sedang
  4    │ 1,016.6 m     │  1,955.0 m   │  Sedang jauh
  5    │ 1,955.0 m     │  3,519.0 m   │  Jauh
  6    │ 3,519.0 m     │  6,647.0 m   │  Sangat jauh
  7    │ 6,647.0 m     │ 14,467.0 m   │  Ultra jauh
  8    │ 14,467.0 m    │ 30,107.0 m   │  Extreme
  9    │ 30,107.0 m    │ 61,387.0 m   │  Extreme+
  10   │ 61,387.0 m    │ 84,847.0 m   │  Maximum range
  11   │ 84,847.0 m    │  999,999 m   │  Beyond max
```

### Parsing Logic

```
Pseudocode:
FUNCTION parse_pmta_init2distr(pmta_str):
    """
    Parse string pmTaInit2Distr menjadi list 12 integer
    
    Input format: "[347, 3920, 3198, 22696, 9312, 113, 0, 0, 0, 0, 0, 0]"
    Output: [347, 3920, 3198, 22696, 9312, 113, 0, 0, 0, 0, 0, 0]
    """
    
    # Remove brackets dan split
    cleaned = pmta_str.strip("[]")
    parts = cleaned.split(",")
    
    result = []
    FOR each part IN parts:
        value = TRY_PARSE_INT(part.strip())
        result.APPEND(value OR 0)
    
    # Pad/truncate to exactly 12
    WHILE length(result) < 12:
        result.APPEND(0)
    
    RETURN result[:12]
```

### Aggregation Logic

```
Pseudocode:
FUNCTION aggregate_pmta(site_id, days, technology, bands):
    """
    Aggregate pmTaInit2Distr counts dari N hari untuk setiap cell/sector
    """
    
    # 1. Query database: ambil pmTaInit2Distr per hari
    rows = QUERY(
        SELECT cellname, date, pmTaInit2Distr
        FROM ta_daily_ioh
        WHERE site_id LIKE '{site_id}%'
          AND date >= (today - days)
          AND technology = {technology}
    )
    
    # 2. Group by cell/sector
    aggregated = {}
    FOR each row IN rows:
        key = get_key(row.cellname)  # Sector atau Cellname
        
        counts = parse_pmta_init2distr(row.pmTaInit2Distr)
        
        IF key NOT IN aggregated:
            aggregated[key] = [0] × 12
        
        # Sum per-index (element-wise addition)
        FOR i FROM 0 TO 11:
            aggregated[key][i] += counts[i]
    
    RETURN aggregated
```

### Percentile Calculation

```
Pseudocode:
FUNCTION calculate_percentile_from_counts(counts, percentile):
    """
    Hitung percentile TA dari aggregated counts
    
    Logika (sesuai VBA original):
    1. Total count = sum(counts)
    2. Threshold = ceil(total × percentile / 100)
    3. Cumulative sum dari index 0 ke atas
    4. Saat cumulative >= threshold → return upper bound of that index
    
    Args:
        counts: List [347, 3920, 3198, ...] (12 integers)
        percentile: 80 atau 90
    
    Returns:
        TA value dalam METER (upper bound dari index yang tercapai)
    """
    
    # TA Index Mapping (upper bounds in meters)
    TA_BOUNDS = [78.2, 234.6, 547.4, 1016.6, 1955, 3519, 
                 6647, 14467, 30107, 61387, 84847, 999999]
    
    total = SUM(counts)
    
    IF total == 0:
        RETURN 0  # No data
    
    threshold = CEIL(total × percentile / 100)
    
    cumulative = 0
    FOR i FROM 0 TO 11:
        cumulative += counts[i]
        
        IF cumulative >= threshold:
            RETURN TA_BOUNDS[i]  # Return upper bound of this index
    
    RETURN TA_BOUNDS[11]  # Maximum range
```

---

## Contoh Perhitungan

### Input
```
pmTaInit2Distr (3 hari digabung):
Day 1: [100, 200, 300, 400,  50, 10, 0, 0, 0, 0, 0, 0]
Day 2: [150, 250, 350, 350, 100, 20, 0, 0, 0, 0, 0, 0]
Day 3: [120, 180, 280, 420,  80, 15, 0, 0, 0, 0, 0, 0]
```

### Step 1: Aggregate
```
Aggregated: [370, 630, 930, 1170, 230, 45, 0, 0, 0, 0, 0, 0]
```

### Step 2: Calculate 80th Percentile
```
Total = 370 + 630 + 930 + 1170 + 230 + 45 = 3375
Threshold = ceil(3375 × 80 / 100) = ceil(2700) = 2700

Cumulative:
  Index 0: 370        (< 2700) → continue
  Index 1: 1000       (< 2700) → continue
  Index 2: 1930       (< 2700) → continue
  Index 3: 3100       (≥ 2700) → STOP!

Result = TA_BOUNDS[3] = 1016.6 meter
TA = 1016.6 m = ~1.017 km
```

---

## Flow Diagram

```mermaid
flowchart TD
    A[Query pmTaInit2Distr per hari] --> B[Parse string ke array 12 int]
    B --> C[Group by sector/cellname]
    C --> D[Aggregate: element-wise SUM per index]
    D --> E[Calculate total count]
    E --> F[Calculate threshold<br/>ceil total × percentile / 100]
    F --> G[Cumulative sum dari index 0]
    G --> H{Cumulative >= Threshold?}
    H -->|No| I[i++, continue]
    I --> G
    H -->|Yes| J[Return TA_BOUNDS index i]
    J --> K[Convert meter → km]
    K --> L[Gunakan sebagai radius polygon]
```
