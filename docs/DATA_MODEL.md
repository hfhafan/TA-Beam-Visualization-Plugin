# 📦 Data Model

Dokumentasi struktur data, format CSV, dan konfigurasi JSON.

---

## Database Schema (Konseptual)

> **Catatan:** Detail koneksi (host, credentials, dll) tidak disertakan. Ini hanya schema konseptual.

### Tabel 4G KPI (`4g_daily_ioh`)

| Column | Type | Deskripsi |
|--------|------|-----------|
| `date` | DATE | Tanggal pengumpulan data |
| `cellname` | VARCHAR | Nama cell (e.g., `SITE001_L18_A1`) |
| `site_id` | VARCHAR | Site identifier |
| `prb_num` | FLOAT | PRB Utilization numerator |
| `prb_den` | FLOAT | PRB Utilization denominator |
| `cqi_num` | FLOAT | CQI numerator |
| `cqi_den` | FLOAT | CQI denominator |
| `eut_num` | FLOAT | EUT numerator |
| `eut_den` | FLOAT | EUT denominator |
| `avg_ta_num` | FLOAT | Average TA numerator |
| `avg_ta_den` | FLOAT | Average TA denominator |
| `dl_user_thp_num` | FLOAT | DL User Throughput numerator |
| `dl_user_thp_den` | FLOAT | DL User Throughput denominator |

### Tabel TA Distribution (`ta_daily_ioh`)

| Column | Type | Deskripsi |
|--------|------|-----------|
| `date` | DATE | Tanggal |
| `cellname` | VARCHAR | Nama cell |
| `pmTaInit2Distr` | TEXT | Array string `"[n0,n1,...,n11]"` |
| `Distr80` | FLOAT | Pre-calculated 80th percentile TA (m) |
| `Distr90` | FLOAT | Pre-calculated 90th percentile TA (m) |

### Tabel 5G KPI (`5g_daily_ioh`)

Schema mirip 4G dengan kolom KPI yang setara untuk teknologi 5G NR.

---

## CSV Format

### Site Data CSV

```csv
Site_ID,EUtranCell,Latitude,Longitude,Azimuth,Ant_BW,Sector,Class_Cell
SITE001,SITE001_CELL001_L18_A1,-6.2088,106.8456,0,65,1,L18_A1
SITE001,SITE001_CELL002_L21_A2,-6.2088,106.8456,120,65,2,L21_A2
SITE002,SITE002_CELL001_L18_B1,-6.1944,106.8229,240,65,3,L18_B1
```

| Column | Type | Wajib | Deskripsi |
|--------|------|-------|-----------|
| `Site_ID` | String | ✅ | Identifier site |
| `EUtranCell` | String | ✅ | Nama cell lengkap |
| `Latitude` | Float | ✅ | Latitude (WGS84) |
| `Longitude` | Float | ✅ | Longitude (WGS84) |
| `Azimuth` | Integer | ✅ | Azimuth antena (0-359°) |
| `Ant_BW` | Integer | ✅ | Antenna beamwidth (°) |
| `Sector` | Integer | ✅ | Nomor sektor (1-6) |
| `Class_Cell` | String | ✅ | Class identifier (L18_A1, L21_B2, dll) |

### KPI Data CSV (Universal Mode)

```csv
Cellname,TA,PRB,CQI,EUT,Band
SITE001_L18_A1,500,75.5,12,25.3,L1800
SITE001_L21_A2,650,80.2,11,22.1,L2100
SITE001_L18_B1,450,65.3,13,28.5,L1800
```

| Column | Type | Wajib | Deskripsi |
|--------|------|-------|-----------|
| `Cellname` | String | ✅ | Nama cell (match dengan EUtranCell di site CSV) |
| `TA` | Float | ✅ | Timing Advance dalam **meter** |
| `PRB` | Float | ✅ | PRB Utilization (0-100%) |
| `CQI` | Float | ✅ | Channel Quality Indicator (1-15) |
| `EUT` | Float | ✅ | End User Throughput (Mbps) |
| `Band` | String | ⬜ | Band identifier (L1800, L2100, N2600) |

---

## JSON Configuration

### Azimuth Logic Config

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
  "custom_formulas": {},
  "mode": "preset"
}
```

| Field | Type | Deskripsi |
|-------|------|-----------|
| `presets` | Object | Preset konfigurasi per class (A/B/C/D) |
| `presets.X.count` | Integer | Jumlah beam dalam class X |
| `presets.X.offsets` | Array[Int] | Offset derajat dari base azimuth |
| `presets.X.bandwidth` | Integer | Beamwidth per beam (derajat) |
| `custom_formulas` | Object | User-defined formula (per sector count) |
| `mode` | String | `"preset"`, `"custom"`, atau `"direct"` |

### Beam Scaling Config

```json
{
  "beam_scaling_ranges": [
    {
      "min_distance_km": 0.0,
      "max_distance_km": 1.0,
      "beamwidth_percentage": 100,
      "distance_percentage": 100
    }
  ]
}
```

| Field | Type | Deskripsi |
|-------|------|-----------|
| `beam_scaling_ranges` | Array | List tier konfigurasi |
| `min_distance_km` | Float | Batas bawah range (km) |
| `max_distance_km` | Float | Batas atas range (km) |
| `beamwidth_percentage` | Integer | Persentase beamwidth (100 = full) |
| `distance_percentage` | Integer | Tidak digunakan (selalu 100) |

---

## Internal Data Structures

### KPI Data Dictionary
```
{
    "sector_key": {
        "ta": float,      # TA dalam km
        "prb": float,     # PRB Utilization (0-100%)
        "cqi": float,     # CQI value
        "eut": float,     # EUT dalam Mbps
        "dl_user_thp": float,
        "band": string,   # Band identifier
        "cellname": string
    },
    ...
}
```

### Site Data Row
```
{
    "site_id": string,
    "eutran_cell": string,
    "latitude": float,
    "longitude": float,
    "azimuth": int,
    "ant_bw": int,
    "sector": int,
    "class_cell": string
}
```

### Processing Parameters
```
{
    "site_id": string,
    "days_interval": int,
    "technology": "4G" | "5G",
    "ta_source": "average" | "distr80" | "distr90" | "pmta",
    "percentile": 80 | 90,
    "kpi_visualization": "PRB" | "TA" | "CQI" | "EUT" | "DL_USER_THP",
    "azimuth_mode": "logic" | "manual" | "direct",
    "aggregation_level": "sector" | "cellname",
    "selected_bands": ["L1800", "L2100"] | null,
    "label_options": {
        "mode": "full" | "class_only" | "none",
        "show_ta": bool,
        "show_prb": bool,
        "show_cqi": bool,
        "show_eut": bool
    }
}
```
