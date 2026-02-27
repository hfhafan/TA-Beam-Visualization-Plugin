# 📡 Visualization Engine

Dokumentasi engine visualisasi beam pattern — dari perhitungan geometri hingga rendering di QGIS canvas.

---

## ITU-R Antenna Beam Pattern

Plugin menggunakan **ITU-R horizontal antenna radiation pattern** untuk menghasilkan bentuk beam sektor yang realistis.

### Formula Beam Pattern

```
Pseudocode:
FUNCTION beam_pattern(offset_deg, beamwidth):
    """
    ITU-R antenna pattern model
    
    Args:
        offset_deg: Sudut offset dari center beam (derajat)
        beamwidth: 3dB beamwidth antena (derajat)
    
    Returns:
        gain_factor: 0.0 - 1.0 (1.0 = maximum gain di center)
    """
    
    IF beamwidth <= 0:
        RETURN 0.0
    
    # Normalized angle ratio
    ratio = offset_deg / beamwidth
    
    # Attenuation (dB) berdasarkan ITU-R model
    attenuation_db = 12 × (ratio)²
    
    # Cap attenuation at maximum (e.g., 30 dB)
    attenuation_db = MIN(attenuation_db, 30.0)
    
    # Convert dB to linear gain factor
    gain_factor = 10 ^ (-attenuation_db / 20)
    
    RETURN gain_factor
```

### Visualisasi Beam Pattern

```
                    Center (gain = 1.0)
                         ↑
                    ┌────┼────┐
                  ╱      │      ╲
               ╱         │         ╲
             ╱            │            ╲
           ╱   gain=0.7   │   gain=0.7   ╲
          │               │               │
         │    gain=0.5    │    gain=0.5    │
         │                │                │
          ╲   gain=0.3   │   gain=0.3   ╱
           ╲              │              ╱
             ╲            │            ╱
               ╲         │         ╱
                  ╲      │      ╱
                    └────┼────┘
                   -BW/2   +BW/2
                         
    ←── beamwidth (3dB) ──→
```

---

## Polygon Generation

### Geodesic Point Calculation

```
Pseudocode:
FUNCTION calculate_point(lat, lon, distance_km, azimuth_deg):
    """
    Hitung titik baru berdasarkan posisi asal, jarak, dan bearing
    Menggunakan formula forward geodesic (spherical approx.)
    
    Returns: (new_longitude, new_latitude)
    """
    R = 6371.0  # Radius bumi (km)
    
    lat_rad = radians(lat)
    lon_rad = radians(lon)
    az_rad = radians(azimuth_deg)
    d_ratio = distance_km / R
    
    new_lat = asin(
        sin(lat_rad) × cos(d_ratio) + 
        cos(lat_rad) × sin(d_ratio) × cos(az_rad)
    )
    
    new_lon = lon_rad + atan2(
        sin(az_rad) × sin(d_ratio) × cos(lat_rad),
        cos(d_ratio) - sin(lat_rad) × sin(new_lat)
    )
    
    RETURN (degrees(new_lon), degrees(new_lat))
```

### Beam Polygon Builder

```
Pseudocode:
FUNCTION generate_beam_polygon(lat, lon, radius_km, azimuth, beamwidth):
    """
    Generate polygon points yang membentuk beam pattern sektor
    """
    points = []
    
    # Start dari base station
    points.APPEND(QgsPointXY(lon, lat))
    
    # Generate titik-titik sepanjang beam arc
    half_bw = beamwidth / 2
    step = 1.0  # Step 1 derajat
    
    FOR angle FROM (azimuth - half_bw) TO (azimuth + half_bw) STEP step:
        offset = angle - azimuth
        
        # Hitung gain factor (ITU-R)
        factor = beam_pattern(ABS(offset), beamwidth)
        
        # Jarak aktual = radius × gain factor
        actual_distance = radius_km × factor
        
        # Hitung titik pada sudut ini
        point = calculate_point(lat, lon, actual_distance, angle)
        points.APPEND(point)
    
    # Close polygon kembali ke base station
    points.APPEND(QgsPointXY(lon, lat))
    
    RETURN QgsGeometry.fromPolygonXY([points])
```

---

## Feature Attribute Structure

Setiap polygon feature memiliki attributes berikut:

| Field | Type | Deskripsi |
|-------|------|-----------|
| `label` | String | Text label pada peta |
| `TA` | Float | Timing Advance (km) |
| `PRB` | Float | PRB Utilization (%) |
| `CQI` | Float | Channel Quality Indicator |
| `EUT` | Float | End User Throughput (Mbps) |
| `DL_USER_THP` | Float | DL User Throughput (Mbps) |
| `Band` | String | Band identifier (L1800, L2100, etc.) |
| `Azimuth` | Float | Azimuth (derajat) |
| `Beamwidth` | Float | Beamwidth (derajat) |
| `DateRange` | String | Range tanggal data |
| `RET_Tilt` | String | Remote Electrical Tilt info |
| `CellParams` | String | Cell parameter info |

---

## Layer Management

### Memory Layer Creation
```
Pseudocode:
FUNCTION create_memory_layer(layer_name):
    # Membuat vector layer in-memory (tidak disimpan ke disk)
    uri = "Polygon?crs=epsg:4326"
    layer = QgsVectorLayer(uri, layer_name, "memory")
    
    # Tambahkan fields/attributes
    layer.addAttribute("label", String)
    layer.addAttribute("TA", Float)
    layer.addAttribute("PRB", Float)
    layer.addAttribute("CQI", Float)
    layer.addAttribute("EUT", Float)
    layer.addAttribute("DL_USER_THP", Float)
    layer.addAttribute("Band", String)
    layer.addAttribute("Azimuth", Float)
    layer.addAttribute("Beamwidth", Float)
    ...
    
    RETURN layer
```

### Layer Grouping
```
Pseudocode:
FUNCTION add_layers_to_group(layers_dict, group_name, kpi_type):
    # Buat/cari group di QGIS layer tree
    root = QgsProject.instance().layerTreeRoot()
    group = root.addGroup(group_name)
    
    # Sort layers: angka ascending (Sec1, Sec2, Sec3...)
    sorted_layers = sort_by_sector_number(layers_dict)
    
    # Tambahkan setiap layer ke group
    FOR layer_name, layer IN sorted_layers:
        QgsProject.instance().addMapLayer(layer, False)
        group.addLayer(layer)
        
        # Apply QML style berdasarkan KPI
        apply_kpi_qml_style(layer, kpi_type)
```

---

## QML Style System

Plugin menggunakan **QML (QGIS Map Layer Style)** files untuk color coding per KPI:

```
Pseudocode:
FUNCTION apply_kpi_qml_style(layer, kpi_key):
    # Mapping KPI ke file QML
    style_map = {
        "PRB": "prb.qml",
        "TA":  "ta.qml",
        "CQI": "cqi.qml",
        "EUT": "eut.qml",
        "DL_USER_THP": "dl_user_thp.qml"
    }
    
    qml_file = style_map.get(kpi_key)
    IF qml_file:
        full_path = PLUGIN_DIR / "styles" / qml_file
        layer.loadNamedStyle(full_path)
        layer.triggerRepaint()
```

### QML Style Logic
Setiap QML file mendefinisikan:
1. **Graduated symbology** — Color ramp berdasarkan attribute value
2. **Label rules** — Format dan posisi label
3. **Opacity/transparency** — Semi-transparent fill untuk overlap visibility
4. **Outline** — Border polygon

---

## Label Building Logic

```
Pseudocode:
FUNCTION build_feature_label(feature, label_options):
    """
    Format: Sec{number}{class}\nKPI values
    """
    label = ""
    
    # Header: Sector info
    sector = feature["Sector"]
    class_cell = feature["Class"]
    label += f"Sec{sector}{class_cell}"
    
    # KPI values (sesuai pilihan user)
    IF label_options.show_ta:
        label += f"\nTA: {feature['TA']}m"
    
    IF label_options.show_prb:
        label += f"\nPRB: {feature['PRB']}%"
    
    IF label_options.show_cqi:
        label += f"\nCQI: {feature['CQI']}"
    
    IF label_options.show_eut:
        label += f"\nEUT: {feature['EUT']}"
    
    RETURN label
```

### Label Modes
1. **Full Labels** — Menampilkan semua KPI yang dipilih
2. **Sector Class Only** — Hanya `Sec1A`, `Sec2B`, dll
3. **No Labels** — Tanpa label (clean visualization)

---

## Color Assignment Logic

```
Pseudocode:
FUNCTION get_color_by_utilization(value):
    """PRB Utilization color coding"""
    IF value >= 90:  RETURN QColor(220, 20, 20)     # Red (Kritis)
    IF value >= 70:  RETURN QColor(255, 165, 0)     # Orange (Tinggi)
    IF value >= 50:  RETURN QColor(255, 255, 0)     # Yellow (Sedang)
    IF value >= 30:  RETURN QColor(0, 200, 0)       # Green (Rendah)
    RETURN QColor(30, 144, 255)                      # Blue (Sangat Rendah)

FUNCTION get_color_by_cqi(value):
    IF value >= 12: RETURN Blue (Excellent)
    IF value >= 10: RETURN Green (Good)
    IF value >= 8:  RETURN Yellow (Medium)
    IF value >= 6:  RETURN Orange (Low)
    RETURN Red (Bad)

FUNCTION get_color_by_eut(value):
    IF value >= 30: RETURN Blue (Excellent)
    IF value >= 15: RETURN Green (Good)
    IF value >= 5:  RETURN Yellow (Medium)
    IF value >= 3:  RETURN Orange (Low)
    RETURN Red (Bad)

FUNCTION get_color_by_ta(value_km):
    IF value >= 2.0: RETURN Red (High)
    IF value >= 1.5: RETURN Orange (Medium High)
    IF value >= 1.0: RETURN Yellow (Medium)
    IF value >= 0.5: RETURN Green (Low)
    RETURN Blue (Very Low)
```
