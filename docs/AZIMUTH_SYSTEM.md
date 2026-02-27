# 🧭 Azimuth System

Dokumentasi logic azimuth — cara menentukan arah dan lebar beam setiap sektor.

---

## 3 Mode Azimuth

```mermaid
graph LR
    A[Azimuth Input] --> B{Mode?}
    B -->|Preset| C[HOS Type Logic<br/>A/B/C/D]
    B -->|Custom| D[User Formula<br/>Parser]
    B -->|Direct| E[CSV Value<br/>Langsung]
    
    C --> F[Azimuth + Beamwidth]
    D --> F
    E --> F
    
    style C fill:#3498db,color:#fff
    style D fill:#e74c3c,color:#fff
    style E fill:#2ecc71,color:#fff
```

---

## Mode 1: Preset (A/B/C/D)

### HOS Type Classification

**HOS (Higher Order Sectorization)** — teknologi yang membagi sektor fisik menjadi beberapa beam logical.

#### 4G HOS Type Detection
```
Pseudocode:
FUNCTION get_hos_type_4g(cellname):
    """
    Deteksi HOS Type dari pattern cellname 4G
    """
    # Extract class letter dari cellname
    # Pattern: SITEID_BAND_X# (X=class letter, #=sector number)
    
    class_letter = extract_class_from_cellname(cellname)
    sector_cells = count_cells_in_same_sector(cellname)
    
    SWITCH class_letter:
        CASE "A": 
            IF sector_cells >= 4: RETURN "HOS-A"
            ELSE: RETURN "MM-A"
        CASE "B":
            IF sector_cells >= 3: RETURN "HOS-B"
            ELSE: RETURN "MM-B"
        CASE "C":
            IF sector_cells >= 2: RETURN "HOS-C"
            ELSE: RETURN "MM-C"
        CASE "D":
            RETURN "HOS-D"
        DEFAULT:
            RETURN "Non-HOS"
```

#### 5G HOS Type Detection
```
Pseudocode:
FUNCTION get_hos_type_5g(cellname):
    """
    Deteksi HOS Type dari pattern cellname 5G
    Pattern: *5G21_A* dan *5G21_B*
    """
    IF cellname contains "5G21_A": RETURN "HOS-A"
    IF cellname contains "5G21_B": RETURN "HOS-B"
    RETURN "Non-HOS"
```

### Preset Offset Table

| Class | Beam Count | Offsets (dari base azimuth) | Beamwidth |
|-------|-----------|----------------------------|-----------|
| **A** | 4 | -42°, -12°, +12°, +44° | 30° |
| **B** | 3 | -60°, 0°, +60° | 60° |
| **C** | 2 | -30°, +30° | 60° |
| **D** | 1 | 0° | 120° |

### Visual Preset

```
Class A (4 beams, 30° each):           Class B (3 beams, 60° each):
        │                                       │
   ╱╲  │  ╱╲                               ╱    │    ╲
 ╱    ╲│╱    ╲                           ╱       │       ╲
╱  -42°││ +12° ╲                       ╱   -60°  │  +60°   ╲
│      ││      │                     ╱            │            ╲
╲  -12°││ +44° ╱                     │            │            │
 ╲    ╱│╲    ╱                       │     0°     │            │
   ╲╱  │  ╲╱                         ╲           │           ╱
       │                               ╲         │         ╱
       │                                 ╲       │       ╱

Class C (2 beams, 60° each):           Class D (1 beam, 120°):
        │                                       │
   ╱    │    ╲                              ╱    │    ╲
 ╱      │      ╲                         ╱       │       ╲
│  -30° │  +30° │                      ╱         │         ╲
│       │       │                    ╱            │            ╲
╲       │       ╱                   │             │             │
 ╲      │      ╱                    │     0°      │             │
   ╲    │    ╱                      │             │             │
       │                             ╲           │           ╱
                                       ╲         │         ╱
```

### Azimuth Calculation Logic
```
Pseudocode:
FUNCTION calculate_azimuth_with_logic(base_azimuth, sector_class, logic_config):
    """
    Apply azimuth offset berdasarkan preset A/B/C/D
    
    Returns: list of (azimuth, beamwidth) tuples
    """
    preset = logic_config.presets[sector_class]
    
    result = []
    FOR i, offset IN enumerate(preset.offsets):
        beam_azimuth = (base_azimuth + offset) % 360
        beam_bw = preset.bandwidth
        result.APPEND((beam_azimuth, beam_bw))
    
    RETURN result
```

---

## Mode 2: Custom Formula

User dapat membuat formula sendiri untuk konfigurasi beam count, offsets, dan bandwidth.

### Formula Format
```
Format: "sector_count: [offset1, offset2, ...], bandwidth"

Contoh:
  "2: [-30, 30], 60"           → 2 beams, ±30° offset, 60° BW
  "3: [-42, 0, 42], 60"       → 3 beams, custom offsets, 60° BW
  "5: [-72, -36, 0, 36, 72], 36" → 5 beams, narrow
```

### Parser Logic
```
Pseudocode:
FUNCTION parse_custom_azimuth_formula(formula_str):
    """
    Parse custom formula dari user input
    """
    # Split by ":"
    parts = formula_str.split(":")
    sector_count = INT(parts[0].strip())
    
    # Extract offsets (dalam brackets)
    rest = parts[1]
    bracket_content = extract_between_brackets(rest)
    offsets = [INT(x.strip()) FOR x IN bracket_content.split(",")]
    
    # Extract bandwidth (setelah brackets, setelah comma)
    remaining = rest.AFTER("]")
    bandwidth = INT(remaining.strip(", "))
    
    # Validasi
    IF length(offsets) != sector_count:
        RETURN Error("Offset count mismatch")
    
    RETURN {
        "sector_count": sector_count,
        "offsets": offsets,
        "bandwidth": bandwidth
    }
```

---

## Mode 3: Direct from CSV

Menggunakan azimuth dan beamwidth langsung dari file CSV tanpa perhitungan tambahan.

```
Pseudocode:
FUNCTION direct_azimuth(csv_row):
    azimuth = FLOAT(csv_row["Azimuth"])
    beamwidth = FLOAT(csv_row["Ant_BW"])  # Default: 65°
    RETURN [(azimuth, beamwidth)]
```

---

## 3-Tier Cellname Matching

Saat mencocokkan cellname dari site data ke KPI data, digunakan matching 3 tingkat:

```mermaid
flowchart TD
    A[Input: cellname dari site CSV] --> B{Tier 1:<br/>Exact Match?}
    B -->|Yes| C[Return KPI data]
    B -->|No| D{Tier 2:<br/>Site + Band + Sector?}
    D -->|Yes| E[Return KPI data]
    D -->|No| F{Tier 3:<br/>Site + Sector?}
    F -->|Yes| G[Return KPI data]
    F -->|No| H[No match - skip cell]
    
    style B fill:#2ecc71,color:#fff
    style D fill:#f39c12,color:#fff
    style F fill:#e74c3c,color:#fff
```

### Matching Detail
```
Tier 1 — Exact Cellname Match:
  "SITE001_L18_A1" == "SITE001_L18_A1" → Match!

Tier 2 — Site + Band + Sector Match:
  Site: SITE001, Band: L18, Sector: 1 → Match any cell with same combo

Tier 3 — Site + Sector Only Match:
  Site: SITE001, Sector: 1 → Match any cell in same sector (any band)
```

---

## Azimuth Logic Configuration JSON

```json
{
  "presets": {
    "A": {
      "count": 4,
      "offsets": [-42, -12, 12, 44],
      "bandwidth": 30
    },
    "B": {
      "count": 3,
      "offsets": [-60, 0, 60],
      "bandwidth": 60
    },
    "C": {
      "count": 2,
      "offsets": [-30, 30],
      "bandwidth": 60
    },
    "D": {
      "count": 1,
      "offsets": [0],
      "bandwidth": 120
    }
  },
  "custom_formulas": {
    "2": {"offsets": [-30, 30], "bandwidth": 60},
    "3": {"offsets": [-42, 0, 42], "bandwidth": 60}
  },
  "mode": "preset"
}
```
