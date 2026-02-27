# 🖥️ GUI Design

Dokumentasi desain user interface plugin — tabbed dialog, dialog hierarchy, dan user flow.

---

## Tabbed Interface

Plugin menggunakan **tabbed dialog** dengan 5 tabs:

```
┌─────────────────────────────────────────────────────────┐
│  TA-Beam Visualization v5.0.x                       [X] │
├──────────┬──────────────────┬─────────────┬──────┬──────┤
│ Input    │ Visualization    │ Azimuth_    │About │ Log  │
│ Mode_    │ Parameters       │ Labeling    │      │      │
│ Basic    │                  │             │      │      │
├──────────┴──────────────────┴─────────────┴──────┴──────┤
│                                                         │
│  [Tab Content Area]                                     │
│                                                         │
│                                                         │
│                                                         │
│                                                         │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                                    [ RUN ]  [ Cancel ]  │
└─────────────────────────────────────────────────────────┘
```

---

## Tab 1: Input Mode & Basic Settings

```
┌─ Input Mode ──────────────────────────────────────────┐
│ Mode: Database (IOH) / Universal Input (Local CSV)    │
└───────────────────────────────────────────────────────┘

┌─ Database Mode Settings ──────────────────────────────┐
│ Site ID: [________________]                           │
│ DB Credentials: Configured (automatic)                │
└───────────────────────────────────────────────────────┘

┌─ Common Settings ─────────────────────────────────────┐
│ Days Interval: [  7  ]                                │
│                                                       │
│ Date Mode:                                            │
│ (●) Use Days Interval  ( ) Use Custom Date Range      │
│ Custom Range: [________] to [________]                │
│                                                       │
│ Aggregation Level:                                    │
│ (●) Sector Level  ( ) Cellname Level                  │
│                                                       │
│ Site Data Cache: [______] [Clear Site Cache]           │
└───────────────────────────────────────────────────────┘
```

### Logic
- **Database Mode**: Menampilkan field Site ID dan DB Credentials status
- **CSV Mode**: Menampilkan file browser untuk KPI CSV dan site CSV
- **Date Mode Toggle**: Switch antara Days Interval dan Custom Date Range
- **Aggregation Level**: Radio buttons, mempengaruhi grouping key

---

## Tab 2: Visualization Parameters

```
┌─ Technology ──────────────────────────────────────────┐
│ (●) 4G LTE  ( ) 5G NR                                │
└───────────────────────────────────────────────────────┘

┌─ TA Radius Source ────────────────────────────────────┐
│ (●) TA Average (from KPI)                             │
│ ( ) TA from pmTaInit2Distr (calculated)               │
│ Percentile: [80th ▼]                                  │
└───────────────────────────────────────────────────────┘

┌─ KPI Visualization (Color Based On) ─────────────────┐
│ (●) PRB Utilization                                   │
│ ( ) TA Distribution                                   │
│ ( ) CQI                                               │
│ ( ) EUT                                               │
│                                                       │
│ Selected Bands: None  [Band Filter...]                │
└───────────────────────────────────────────────────────┘
```

### Logic
- **Technology Toggle**: Mengubah tabel database yang di-query (4g/5g)
- **TA Radius Source**: Menentukan metode perhitungan TA
- **KPI Visualization**: Mengubah QML style yang di-apply ke layer
- **Band Filter**: Membuka BandFilterDialog dengan checkbox list

---

## Tab 3: Azimuth & Labeling

```
┌─ Azimuth Mode ────────────────────────────────────────┐
│ (●) From Database with Logic                          │
│ ( ) Manual Input                                      │
│ ( ) Direct from CSV                                   │
│                                                       │
│ [Edit Azimuth Logic...]  [Manual Config...]           │
└───────────────────────────────────────────────────────┘

┌─ Label Options ───────────────────────────────────────┐
│ Label Mode:                                           │
│ (●) Full Labels  ( ) Sector Class Only  ( ) No Labels │
│                                                       │
│ ☑ Show TA    ☑ Show PRB                               │
│ ☑ Show CQI   ☑ Show EUT                              │
└───────────────────────────────────────────────────────┘
```

---

## Tab 4 & 5: About & Log

```
Tab 4 - About:
┌───────────────────────────────────────────────────────┐
│ TA-Beam Visualization Plugin v5.0.x                   │
│ Author: Hadi Fauzan Hanif                             │
│ QGIS: 3.0+                                           │
│ [Donate]  [Check Version]                             │
└───────────────────────────────────────────────────────┘

Tab 5 - Log:
┌───────────────────────────────────────────────────────┐
│ [Real-time processing log output]                     │
│ > Fetching site data...                               │
│ > Querying KPI data for SITE001...                    │
│ > Processing sector 1, class A...                     │
│ > Layer created: Sec1A                                │
│                                          [Clear Log]  │
└───────────────────────────────────────────────────────┘
```

---

## Dialog Hierarchy

```mermaid
graph TD
    A[Main Plugin Dialog<br/>Tabbed Interface] --> B[AzimuthLogicEditorDialog<br/>3 sub-tabs]
    A --> C[ManualSectorDialog<br/>Table Input]
    A --> D[BandFilterDialog<br/>Checkbox List]
    A --> E[SectorAzimuthDialog<br/>Simple Input]
    
    B --> B1[Preset Tab<br/>A/B/C/D Config]
    B --> B2[Custom Tab<br/>Formula Editor]
    B --> B3[Mode Tab<br/>Mode Selection]
    
    F[Login Dialog] --> A
    F --> G[Donate Dialog]
    G --> H[Receipt Verification]
    
    style A fill:#e74c3c,color:#fff
    style B fill:#3498db,color:#fff
    style F fill:#95a5a6,color:#fff
```

---

## User Flow

```mermaid
flowchart TD
    Start([Plugin Start]) --> Login{Already<br/>Logged In?}
    Login -->|Yes| Main[Show Main Dialog]
    Login -->|No| LoginDialog[Login Dialog]
    LoginDialog --> Verify{Credentials<br/>Valid?}
    Verify -->|Yes| Main
    Verify -->|No| LoginDialog
    
    Main --> Tab1[Tab 1: Set Input Mode & Site ID]
    Tab1 --> Tab2[Tab 2: Set Technology & KPI]
    Tab2 --> Tab3[Tab 3: Set Azimuth & Labels]
    Tab3 --> Run[Click RUN]
    
    Run --> Validate{Input<br/>Valid?}
    Validate -->|No| Error[Show Error Message]
    Error --> Tab1
    
    Validate -->|Yes| Process[Processing Pipeline]
    Process --> Fetch[Fetch Site & KPI Data]
    Fetch --> Generate[Generate Beam Polygons]
    Generate --> Style[Apply QML Styles]
    Style --> Render[Render on QGIS Canvas]
    Render --> Done([Visualization Complete])
```
