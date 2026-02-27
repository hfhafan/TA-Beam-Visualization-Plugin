<p align="center">
  <img src="screenshots/logo.png" alt="TA-Beam Visualization Logo" width="120"/>
</p>

<h1 align="center">🛰️ TA-Beam Visualization Plugin</h1>

<p align="center">
  <strong>QGIS Plugin for RF Sector Beam Visualization with KPI-Based Color Coding</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/QGIS-3.0%2B-green?logo=qgis&logoColor=white" alt="QGIS 3.0+"/>
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python 3"/>
  <img src="https://img.shields.io/badge/PyQt-5%2F6-orange" alt="PyQt5/6"/>
  <img src="https://img.shields.io/badge/Technology-4G%20%7C%205G-blueviolet" alt="4G | 5G"/>
  <img src="https://img.shields.io/badge/License-MIT-brightgreen" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Version-5.0.4-blue" alt="Version"/>
</p>

<p align="center">
  <em>Plugin QGIS untuk visualisasi beam sektor base station menggunakan ITU-R antenna pattern model, <br/>
  dengan dukungan multi-KPI color coding (PRB, TA, CQI, EUT) dan adaptive beam scaling.</em>
</p>

---

> **📌 Catatan Penting**  
> Repository ini berisi **dokumentasi arsitektur, logic, dan desain** dari plugin TA-Beam Visualization.  
> **Source code tidak disertakan** — tujuan repository ini adalah sebagai **portfolio** dan referensi bagi developer  
> yang ingin membangun plugin serupa dari nol.

---

## 📸 Hasil Visualisasi (Output)

### EUT (End User Throughput) Visualization
<p align="center">
  <img src="screenshots/eut_visualization.png" alt="EUT Visualization Output" width="100%"/>
</p>

> **EUT Visualization** — Setiap beam polygon merepresentasikan cakupan RF sektor. Warna menunjukkan kualitas throughput pengguna akhir masing-masing sektor. Label menampilkan sector class dan nilai TA dalam meter. Legend menunjukkan klasifikasi: Excellent (≥30 Mbps), Good (15-30), Medium (5-15), Low (3-5), Bad (<3).

---

### PRB Utilization Visualization  
<p align="center">
  <img src="screenshots/prb_visualization.png" alt="PRB Visualization Output" width="100%"/>
</p>

> **PRB Utilization Visualization** — Visualisasi multi-site dengan beam pattern per sektor. Warna menunjukkan tingkat utilisasi Physical Resource Block (PRB). Sektor bersama site tetangga terlihat dalam konteks yang sama, memudahkan analisis coverage overlap dan identifikasi area congested.

---

## 🖥️ User Interface

<table>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/main_menu_input.png" alt="Input Mode Tab" width="100%"/>
      <br/><strong>Tab 1: Input Mode & Basic Settings</strong>
      <br/><em>Pilih mode Database (IOH) atau Universal (CSV), <br/>atur Site ID, Days Interval, dan Aggregation Level</em>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/parameter_menu.png" alt="Visualization Parameters Tab" width="100%"/>
      <br/><strong>Tab 2: Visualization Parameters</strong>
      <br/><em>Pilih teknologi 4G/5G, sumber TA radius, <br/>KPI color coding, dan band filter</em>
    </td>
  </tr>
</table>

---

## 🎯 Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| 🔄 **Dual Mode Input** | Database MySQL langsung (IOH) atau Local CSV untuk fleksibilitas |
| 📡 **ITU-R Beam Pattern** | Model antena ITU-R untuk bentuk beam sektor yang realistis |
| 🎨 **Multi-KPI Color Coding** | PRB Utilization, TA Distribution, CQI, EUT, DL User Throughput |
| 📊 **Adaptive Beam Scaling** | Beamwidth menyempit di jarak jauh — simulasi RF yang realistis |
| 🔢 **pmTaInit2Distr Calculation** | Perhitungan TA Distribution dari array histogram 12-index |
| 🧮 **Custom Azimuth Logic** | Preset A/B/C/D, custom formula, atau direct mode |
| 📶 **4G & 5G Support** | Switching antara 4G LTE dan 5G NR |
| 🏷️ **Flexible Labeling** | Full KPI labels, sector class only, atau no labels |
| 🎚️ **Band Filter** | Multi-select band filtering (L700, L900, L1800, L2100, N2600, dll) |
| 📐 **Sector & Cellname Level** | Agregasi di level sektor atau per cell individual |

---

## 🏗️ Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                    QGIS Desktop Application                 │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              TA-Beam Visualization Plugin              │  │
│  │                                                       │  │
│  │  ┌──────────┐  ┌──────────────┐  ┌────────────────┐  │  │
│  │  │   GUI    │  │  Processing  │  │ Visualization  │  │  │
│  │  │ (PyQt)   │──│   Engine     │──│    Engine       │  │  │
│  │  └──────────┘  └──────┬───────┘  └───────┬────────┘  │  │
│  │                       │                  │            │  │
│  │  ┌──────────┐  ┌──────┴───────┐  ┌───────┴────────┐  │  │
│  │  │  Auth    │  │  Data Layer  │  │  Beam Scaling  │  │  │
│  │  │ Module   │  │  (DB / CSV)  │  │    Engine      │  │  │
│  │  └──────────┘  └──────────────┘  └────────────────┘  │  │
│  │                                                       │  │
│  │  ┌─────────────────────┐  ┌────────────────────────┐  │  │
│  │  │  Utility Functions  │  │  Cache & Config (JSON) │  │  │
│  │  └─────────────────────┘  └────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │ Memory Layer │  │  QML Style  │  │   Map Canvas     │   │
│  │  (Polygon)   │  │   Engine    │  │   Rendering      │   │
│  └──────────────┘  └─────────────┘  └──────────────────┘   │
└─────────────────────────────────────────────────────────────┘
         │                                      │
    ┌────┴─────┐                          ┌─────┴──────┐
    │  MySQL   │                          │ Local CSV  │
    │ Database │                          │   Files    │
    └──────────┘                          └────────────┘
```

---

## 📁 Struktur Modul

```
TA_Beam_Visualization_Plugin/
├── TaBeamPlugin.py           # Main plugin entry point (~2400 baris)
│                              # ├─ Tabbed dialog UI (4 tabs)
│                              # ├─ Processing orchestration  
│                              # └─ Dual mode entry (Standard & Adaptive)
│
├── modules/
│   ├── database.py            # Data retrieval layer (~1600 baris)
│   │                          # ├─ MySQL connection & query builder
│   │                          # ├─ CSV file reader
│   │                          # ├─ pmTaInit2Distr parser & calculator
│   │                          # ├─ KPI aggregation engine
│   │                          # └─ HOS type detection (4G/5G patterns)
│   │
│   ├── visualization.py       # Core visualization engine (~2100 baris)
│   │                          # ├─ Polygon generation (beam pattern)
│   │                          # ├─ Feature/attribute builder
│   │                          # ├─ Layer management & grouping
│   │                          # ├─ QML style applicator
│   │                          # ├─ 3-tier cellname matching
│   │                          # └─ Main process_csv() orchestrator
│   │
│   ├── dialogs.py             # GUI dialog components (~1160 baris)
│   │                          # ├─ SectorAzimuthDialog
│   │                          # ├─ ManualSectorDialog
│   │                          # ├─ AzimuthLogicEditorDialog
│   │                          # ├─ BandFilterDialog
│   │                          # └─ DonateDialog  
│   │
│   ├── utils.py               # Utility functions (~420 baris)
│   │                          # ├─ Geodesic calculation (Haversine)
│   │                          # ├─ ITU-R beam pattern function
│   │                          # ├─ KPI color mapping
│   │                          # ├─ Cell info extraction
│   │                          # └─ Azimuth logic engine
│   │
│   ├── beam_scaling.py        # Adaptive beam scaling (~270 baris)
│   │                          # ├─ Config load/save (JSON)
│   │                          # ├─ Distance-based scaling factor
│   │                          # └─ Scaled polygon generator
│   │
│   ├── auth.py                # Authentication module
│   │                          # └─ User verification
│   │
│   └── cache.py               # Caching utilities
│                              # └─ JSON-based persistent cache
│
├── styles/                    # QML style definitions
│   ├── prb.qml                # PRB Utilization color scheme
│   ├── ta.qml                 # TA Distribution color scheme
│   ├── cqi.qml                # CQI color scheme
│   ├── eut.qml                # EUT color scheme
│   └── dl_user_thp.qml        # DL User Throughput color scheme
│
├── templates/                 # CSV template files
│   ├── template_kpi_data.csv  # Format data KPI input
│   └── template_site_data.csv # Format data site input
│
└── configs/                   # JSON configuration
    ├── azimuth_logic.json     # Azimuth preset & custom logic
    └── beam_scaling.json      # Adaptive beam scaling ranges
```

---

## 🧠 Core Logic Overview

Dokumentasi lengkap logic setiap komponen tersedia di folder [`docs/`](docs/):

| Dokumen | Isi |
|---------|-----|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arsitektur modul, dependency graph, data flow |
| [CORE_LOGIC.md](docs/CORE_LOGIC.md) | Pipeline processing, dual mode, aggregation |
| [VISUALIZATION_ENGINE.md](docs/VISUALIZATION_ENGINE.md) | Beam pattern, polygon, color coding, layer management |
| [ADAPTIVE_BEAM_SCALING.md](docs/ADAPTIVE_BEAM_SCALING.md) | Distance-based beam scaling, tier system |
| [TA_DISTRIBUTION.md](docs/TA_DISTRIBUTION.md) | pmTaInit2Distr, percentile, TA index mapping |
| [AZIMUTH_SYSTEM.md](docs/AZIMUTH_SYSTEM.md) | Preset, custom formula, HOS type, cellname matching |
| [GUI_DESIGN.md](docs/GUI_DESIGN.md) | UI/UX design, tabbed interface, dialog hierarchy |
| [DATA_MODEL.md](docs/DATA_MODEL.md) | Data schema, CSV format, JSON config structure |

---

## 🎨 KPI Color Coding Reference

### PRB Utilization
| Range | Color | Status |
|-------|-------|--------|
| ≥ 90% | 🔴 Red | Kritis |
| 70-90% | 🟠 Orange | Tinggi |
| 50-70% | 🟡 Yellow | Sedang |
| 30-50% | 🟢 Green | Rendah |
| < 30% | 🔵 Blue | Sangat Rendah |

### CQI (Channel Quality Indicator)
| Range | Color | Status |
|-------|-------|--------|
| ≥ 12 | 🔵 Blue | Excellent |
| 10-12 | 🟢 Green | Good |
| 8-10 | 🟡 Yellow | Medium |
| 6-8 | 🟠 Orange | Low |
| < 6 | 🔴 Red | Bad |

### EUT (End User Throughput - Mbps)
| Range | Color | Status |
|-------|-------|--------|
| ≥ 30 | 🔵 Blue | Excellent |
| 15-30 | 🟢 Green | Good |
| 5-15 | 🟡 Yellow | Medium |
| 3-5 | 🟠 Orange | Low |
| < 3 | 🔴 Red | Bad |

### TA Distribution (km)
| Range | Color | Status |
|-------|-------|--------|
| ≥ 2.0 | 🔴 Red | High |
| 1.5-2.0 | 🟠 Orange | Medium High |
| 1.0-1.5 | 🟡 Yellow | Medium |
| 0.5-1.0 | 🟢 Green | Low |
| < 0.5 | 🔵 Blue | Very Low |

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| **Platform** | QGIS 3.0+ Desktop |
| **Bahasa** | Python 3.x |
| **GUI Framework** | PyQt5 / PyQt6 (auto-detection) |
| **Database** | MySQL (via QGIS QSqlDatabase driver) |
| **Mapping** | QGIS Core API (QgsVectorLayer, QgsGeometry, dll.) |
| **Beam Model** | ITU-R Antenna Radiation Pattern |
| **Geodesic** | Haversine Formula |
| **Styling** | QML (QGIS Map Layer Style) |
| **Config** | JSON |
| **Data Format** | CSV |
| **SSL** | Amazon RDS global-bundle.pem |

---

## 📐 Contoh Konfigurasi

### Azimuth Logic Preset (A/B/C/D)
```json
{
  "presets": {
    "A": { "count": 4, "offsets": [-42, -12, 12, 44], "bandwidth": 30 },
    "B": { "count": 3, "offsets": [-60, 0, 60], "bandwidth": 60 },
    "C": { "count": 2, "offsets": [-30, 30], "bandwidth": 60 },
    "D": { "count": 1, "offsets": [0], "bandwidth": 120 }
  },
  "mode": "preset"
}
```

### Adaptive Beam Scaling Configuration
```json
{
  "beam_scaling_ranges": [
    { "min_distance_km": 0.0, "max_distance_km": 1.0, "beamwidth_percentage": 100 },
    { "min_distance_km": 1.0, "max_distance_km": 2.0, "beamwidth_percentage": 85 },
    { "min_distance_km": 2.0, "max_distance_km": 3.0, "beamwidth_percentage": 70 },
    { "min_distance_km": 3.0, "max_distance_km": 999.0, "beamwidth_percentage": 50 }
  ]
}
```

### Template CSV: KPI Data
```csv
Cellname,TA,PRB,CQI,EUT,Band
SITE001_L18_A1,500,75.5,12,25.3,L1800
SITE001_L21_A2,650,80.2,11,22.1,L2100
SITE001_L18_B1,450,65.3,13,28.5,L1800
```

### Template CSV: Site Data
```csv
Site_ID,EUtranCell,Latitude,Longitude,Azimuth,Ant_BW,Sector,Class_Cell
SITE001,SITE001_CELL001_L18_A1,-6.2088,106.8456,0,65,1,L18_A1
SITE001,SITE001_CELL002_L21_A2,-6.2088,106.8456,120,65,2,L21_A2
```

---

## 👤 Author

<table>
  <tr>
    <td>
      <strong>Hadi Fauzan Hanif</strong><br/>
      RF Engineer & Plugin Developer<br/><br/>
      📧 hadifauzanhanif@gmail.com<br/>
      🌐 <a href="https://github.com/hfhafan">github.com/hfhafan</a>
    </td>
  </tr>
</table>

---

## 📄 License

This project documentation is licensed under the [MIT License](LICENSE).

---

<p align="center">
  <strong>⭐ Jika repositori ini bermanfaat, mohon berikan bintang!</strong><br/>
  <em>Built with ❤️ for the Telecommunications & GIS Community</em>
</p>
