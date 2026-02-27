# 📊 Adaptive Beam Scaling

Dokumentasi logic Adaptive Beam Scaling — fitur yang mensimulasikan propagasi RF realistis.

---

## Konsep

**Standard Mode:** Beamwidth konstan di semua jarak → tidak realistis.  
**Adaptive Mode:** Beamwidth menyempit seiring jarak bertambah → lebih realistis.

> **Prinsip Utama:**  
> - **Radius (TA) = tetap** — jarak tidak pernah di-scale, sesuai data aktual  
> - **Beamwidth = menyempit** — semakin jauh, beam semakin focused

### Mengapa Lebih Realistis?

1. **TA menunjukkan jarak aktual** — data ini harus akurat, tidak boleh diubah
2. **Sinyal RF menjadi focused di jarak jauh** — perilaku fisik gelombang radio
3. **Coverage area menyempit di jarak jauh** — beam narrow, area kecil, tapi jarak tetap

---

## Distance-Based Tier System

```
┌─────────────────────────────────────────────────────┐
│  Distance Range     │  Beamwidth Factor  │  Effect  │
├─────────────────────┼────────────────────┼──────────┤
│  0.0 - 1.0 km       │     100%           │  Full    │
│  1.0 - 2.0 km       │      85%           │  -15%    │
│  2.0 - 3.0 km       │      70%           │  -30%    │
│  3.0 - 999.0 km     │      50%           │  -50%    │
└─────────────────────────────────────────────────────┘
```

---

## Scaling Algorithm

```
Pseudocode:
FUNCTION get_beam_scaling_factor(distance_km, config):
    """
    Lookup beamwidth scaling factor berdasarkan jarak
    """
    FOR range IN config.beam_scaling_ranges:
        IF range.min_distance_km <= distance_km < range.max_distance_km:
            bw_factor = range.beamwidth_percentage / 100.0
            RETURN (bw_factor, 1.0)  # (beamwidth_factor, distance_factor=always 1.0)
    
    # Default: full beamwidth
    RETURN (1.0, 1.0)
```

```
Pseudocode:
FUNCTION apply_adaptive_beam_scaling(lat, lon, radius_km, azimuth, beamwidth, config):
    """
    Generate polygon dengan adaptive beamwidth scaling
    
    Step 1: Determine scaling factor berdasarkan TA distance
    Step 2: Scale beamwidth (SAJA, radius tetap)
    Step 3: Generate polygon points menggunakan ITU-R pattern
    """
    
    # Step 1: Get scaling factor
    (bw_factor, _) = get_beam_scaling_factor(radius_km, config)
    
    # Step 2: Apply scaling ke beamwidth
    effective_beamwidth = beamwidth × bw_factor
    effective_radius = radius_km  # TIDAK diskalakan!
    
    # Step 3: Generate polygon points
    points = [(lon, lat)]  # Start dari base station
    
    half_bw = effective_beamwidth / 2
    step = 1.0  # derajat
    
    FOR angle FROM (azimuth - half_bw) TO (azimuth + half_bw) STEP step:
        offset = angle - azimuth
        
        # ITU-R beam pattern
        factor = beam_pattern(ABS(offset), effective_beamwidth)
        
        # Jarak = radius × beam factor
        distance = effective_radius × factor
        
        # Hitung titik
        point = calculate_point(lat, lon, distance, angle)
        points.APPEND(point)
    
    # Close polygon
    points.APPEND((lon, lat))
    
    RETURN create_polygon(points)
```

---

## Contoh Perhitungan

### Input
- TA Value: **1.5 km**
- Base Beamwidth: **65°**
- Azimuth: **120°**

### Step-by-Step

```
1. Lookup Tier:
   → 1.5 km masuk range [1.0 - 2.0 km]
   → beamwidth_percentage = 85%

2. Apply Scaling:
   → Effective Beamwidth = 65° × 0.85 = 55.25°
   → Effective Radius = 1.5 km (tidak berubah!)

3. Polygon Points (contoh beberapa sudut):
   → Azimuth 120° (center):  1.5 km × 1.0 = 1.50 km
   → Azimuth 147° (edge):    1.5 km × 0.5 = 0.75 km
   → Azimuth 92.4° (edge):   1.5 km × 0.5 = 0.75 km
   → Attribute TA: 1.5 km (original value)
```

---

## Perbandingan Standard vs Adaptive

```
Standard Mode (TA = 1.5 km, BW = 65°):
                    
            ╱╲
          ╱    ╲
        ╱   65°  ╲      ← Beamwidth full
      ╱            ╲
    ╱                ╲
   │     1.5 km       │
   └──────────────────┘
   
Adaptive Mode (TA = 1.5 km, BW = 55.25°):
                    
             ╱╲
           ╱    ╲
         ╱ 55.25°╲     ← Beamwidth reduced (85%)
       ╱            ╲
     ╱                ╲
    │     1.5 km       │  ← Radius tetap sama!
    └──────────────────┘
```

| Aspek | Standard | Adaptive |
|-------|----------|----------|
| Radius (TA) | Sesuai TA | Sesuai TA (sama) |
| Beamwidth | Konstan (65°) | Variabel (sesuai jarak) |
| Coverage Area | Lebar konstan | Menyempit di jarak jauh |
| RF Realism | Basic | Realistic |

---

## Konfigurasi JSON

Tier system dapat dikustomisasi via file JSON:

```json
{
  "beam_scaling_ranges": [
    {
      "min_distance_km": 0.0,
      "max_distance_km": 1.0,
      "beamwidth_percentage": 100,
      "distance_percentage": 100
    },
    {
      "min_distance_km": 1.0,
      "max_distance_km": 2.0,
      "beamwidth_percentage": 85,
      "distance_percentage": 100
    },
    {
      "min_distance_km": 2.0,
      "max_distance_km": 3.0,
      "beamwidth_percentage": 70,
      "distance_percentage": 100
    },
    {
      "min_distance_km": 3.0,
      "max_distance_km": 999.0,
      "beamwidth_percentage": 50,
      "distance_percentage": 100
    }
  ]
}
```

> **Catatan:** `distance_percentage` selalu 100% dan tidak digunakan. Hanya `beamwidth_percentage` yang mempengaruhi polygon shape.
