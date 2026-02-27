# 🏗️ Architecture Overview

Dokumentasi arsitektur plugin TA-Beam Visualization — modular design dengan separation of concerns.

---

## Module Dependency Graph

```mermaid
graph TD
    A[TaBeamPlugin.py<br/>Main Entry Point] --> B[modules/dialogs.py<br/>GUI Dialogs]
    A --> C[modules/visualization.py<br/>Visualization Engine]
    A --> D[modules/auth.py<br/>Authentication]
    A --> E[modules/cache.py<br/>Cache Manager]
    A --> F[modules/beam_scaling.py<br/>Adaptive Beam]
    
    C --> G[modules/database.py<br/>Data Layer]
    C --> H[modules/utils.py<br/>Utilities]
    C --> F
    
    G --> H
    B --> H
    
    style A fill:#e74c3c,color:#fff
    style C fill:#3498db,color:#fff
    style G fill:#2ecc71,color:#fff
    style B fill:#f39c12,color:#fff
    style F fill:#9b59b6,color:#fff
    style H fill:#1abc9c,color:#fff
```

---

## Module Responsibilities

### 1. `TaBeamPlugin.py` — Main Plugin (Orchestrator)
**Tanggung Jawab:**
- Entry point plugin QGIS (via `classFactory()` di `__init__.py`)
- Membuat dan mengelola tabbed dialog (4 tabs: Input, Parameters, Azimuth, About/Log)
- Menerima input dari user dan meneruskan ke processing engine
- Dual entry mode: Standard Mode & Adaptive Beam Scaling Mode
- Orchestration seluruh proses: input validation → data fetch → processing → visualization

**Key Components:**
- `initGui()` — Register plugin di QGIS menu & toolbar
- `show_ta_dialog()` — Build dan tampilkan dialog utama (Standard Mode)
- `show_adaptive_dialog()` — Build dialog Adaptive Beam Scaling Mode
- `on_process(dlg)` — Orchestrate pipeline processing dari dialog inputs
- Login flow & trial management

### 2. `modules/database.py` — Data Retrieval Layer
**Tanggung Jawab:**
- Koneksi ke MySQL database via QGIS QSqlDatabase driver
- Query builder untuk 4G (`4g_daily_ioh`) dan 5G (`5g_daily_ioh`)
- Membaca file CSV lokal sebagai alternatif database
- Perhitungan KPI aggregation (SUM numerator / SUM denominator)
- **TA Distribution calculation** dari pmTaInit2Distr array
- HOS Type detection berdasarkan pattern cellname
- Band availability check

**Key Functions:**
- `get_all_kpi_data_optimized()` — Single optimized query untuk semua KPI 4G
- `get_5g_kpi_data_optimized()` — Optimized query untuk KPI 5G
- `calculate_ta_distribution_from_pmta()` — Hitung TA dari pmTaInit2Distr
- `parse_pmta_init2distr()` — Parse string array menjadi 12 integers
- `calculate_percentile_from_counts()` — Percentile calculation logic
- `extract_sector_from_device_name()` — Extract sector dari device name

### 3. `modules/visualization.py` — Core Visualization Engine
**Tanggung Jawab:**
- Membuat QGIS memory layer (polygon)
- Generate beam polygon menggunakan ITU-R antenna pattern
- Feature attribute builder (KPI values, labels, styling info)
- Layer grouping dan ordering di QGIS Layer Panel
- QML style application berdasarkan KPI yang dipilih
- **3-tier cellname matching** untuk mapping data
- Site CSV caching system

**Key Functions:**
- `process_csv()` — Main orchestrator: site data → KPI data → layer generation
- `add_feature_sector()` — Generate 1 beam polygon (ITU-R model)
- `create_memory_layer()` — Buat QGIS VectorLayer (Polygon, EPSG:4326)
- `apply_kpi_qml_style()` — Terapkan QML color coding per KPI
- `match_cellname_to_csv()` — 3-tier matching algorithm
- `build_feature_label()` — Bangun label text untuk setiap feature
- `process_sector_azimuth_hos_type()` — Hitung azimuth berdasarkan HOS Type

### 4. `modules/dialogs.py` — GUI Dialog Components
**Tanggung Jawab:**
- Semua dialog box yang interaktif
- Widget building dan layout management

**Dialog Classes:**
- `SectorAzimuthDialog` — Input azimuth per sector (simple)
- `ManualSectorDialog` — Tabel input azimuth & bandwidth (load/save JSON)
- `AzimuthLogicEditorDialog` — Editor preset/custom/direct mode (3 tabs)
- `BandFilterDialog` — Multi-select checkbox list untuk band filtering
- Donate dialog & login dialog

### 5. `modules/utils.py` — Utility Functions
**Tanggung Jawab:**
- Fungsi-fungsi matematika & geometri
- Color mapping per KPI
- Azimuth calculation engine

**Key Functions:**
- `calculate_point()` — Geodesic point calculation (lat, lon, distance, bearing)
- `beam_pattern()` — ITU-R horizontal antenna pattern model
- `get_color_by_*()` — Color mapping untuk PRB, CQI, EUT, TA
- `calculate_azimuth_with_logic()` — Apply azimuth logic (preset/custom/direct)
- `parse_custom_azimuth_formula()` — Parse user formula string
- `haversine_distance()` — Haversine jarak antara 2 titik

### 6. `modules/beam_scaling.py` — Adaptive Beam Scaling Engine
**Tanggung Jawab:**
- Load/save scaling configuration dari JSON
- Menghitung scaling factor berdasarkan jarak TA
- Generate polygon dengan distance-based beamwidth scaling

**Key Functions:**
- `apply_adaptive_beam_scaling()` — Generate polygon dengan adaptive beamwidth
- `get_beam_scaling_factor()` — Lookup scaling factor berdasarkan distance range
- `load_beam_scaling_config()` / `save_beam_scaling_config()` — Config I/O

### 7. `modules/auth.py` — Authentication Module
**Tanggung Jawab:**
- Verifikasi user identity
- Session management via QSettings

### 8. `modules/cache.py` — Caching Utilities
**Tanggung Jawab:**
- JSON-based persistent cache di home directory
- Timestamp-based cache expiry

---

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Plugin as TaBeamPlugin
    participant DB as database.py
    participant Viz as visualization.py
    participant Utils as utils.py
    participant QGIS as QGIS Canvas

    User->>Plugin: Input Site ID, Parameters
    Plugin->>Plugin: Validate inputs
    Plugin->>Viz: process_csv(site_id, params...)
    
    alt Database Mode
        Viz->>DB: get_all_kpi_data_optimized()
        DB-->>Viz: KPI Data Dictionary
    else CSV Mode
        Viz->>DB: read_csv_file()
        DB-->>Viz: CSV Data List
    end
    
    loop For each sector/cell
        Viz->>Utils: calculate_point() + beam_pattern()
        Utils-->>Viz: Polygon Points
        Viz->>Viz: add_feature_sector()
    end
    
    Viz->>Viz: create_memory_layer()
    Viz->>Viz: apply_kpi_qml_style()
    Viz->>QGIS: Add layers to group
    QGIS-->>User: Rendered visualization
```

---

## Design Patterns

1. **Dual Mode Strategy** — Database dan CSV sebagai data source yang interchangeable
2. **Modular Architecture** — Setiap concern di modul terpisah
3. **PyQt5/6 Compatibility** — Try/except import pattern untuk forward compatibility
4. **Configuration-Driven** — Azimuth logic & beam scaling via JSON config
5. **Caching** — Site data di-cache ke disk untuk mengurangi network calls
6. **Batch Processing** — Single optimized query untuk semua KPI, bukan per-field
