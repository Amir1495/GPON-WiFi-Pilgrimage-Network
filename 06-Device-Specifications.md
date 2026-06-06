# 6. Device Specifications
## مشخصات تجهیزات و دستگاه‌ها

---

## 6.1 Optical Line Terminal (OLT)

### 6.1.1 OLT Overview

```
Purpose:        Optical-to-Electrical conversion & GPON port management
Quantity:       4 units (one per location: Col-1, Col-3, Col-5, Col-7)
Locations:      Active nodes at 20 km intervals
Function:       PON port aggregation, traffic routing, management
```

### 6.1.2 Typical OLT Models

```
Model Option 1: Huawei MA5800X15
  ┌──────────────────────────────────────────┐
  │ Ports:                      16 PON ports  │
  │ Uplinks:                    2× 10GE       │
  │ Throughput:                 40 Gbps       │
  │ Split Ratio Support:        1:4 to 1:64  │
  │ Distance:                   20 km         │
  │ Power Consumption:          700-800W      │
  │ Availability (MTBF):        5-7 years    │
  │ Cost:                       ~$15,000      │
  └──────────────────────────────────────────┘

Model Option 2: ZTE C320
  ┌──────────────────────────────────────────┐
  │ Ports:                      16 PON ports  │
  │ Uplinks:                    2× 10GE       │
  │ Throughput:                 40 Gbps       │
  │ Max Users:                  640 per OLT   │
  │ Power:                      750W          │
  │ MTBF:                       6-8 years     │
  │ Cost:                       ~$14,000      │
  └──────────────────────────────────────────┘

Model Option 3: Casa CMTS (alternative)
  ┌──────────────────────────────────────────┐
  │ Ports:                      12-16 PON     │
  │ Uplinks:                    2× 10GE       │
  │ Architecture:               Flexible      │
  │ Cost:                       ~$12,000      │
  │ Note:                       More scalable │
  └──────────────────────────────────────────┘

RECOMMENDED: Huawei MA5800X15 (proven in Middle East)
```

### 6.1.3 OLT Specifications Detail

```
Physical:
  Dimensions:                   1U rackmount (19 inch)
  Weight:                       15-20 kg
  Operational Temp:            0-45°C (extended: -5 to 60°C)
  Storage Temp:                -40 to 70°C
  Humidity:                    10-90% (non-condensing)

Electrical:
  Input Power:                 AC 220V / 380V (selectable)
  Power Consumption:           800W nominal (operating)
  Redundant PSU:               Yes (N+1)
  Protection:                  Surge, brownout protection
  Backups:                     UPS required (3-5 kVA per OLT)

Networking:
  PON Ports:                   16× G.984 GPON (2.5 Gbps each)
  Uplink Ports:                2× 10GbE (SFP+)
  Management Port:             1× Ethernet (for CLI/GUI)
  
GPON Features:
  Downstream:                  2.488 Gbps per port
  Upstream:                    1.244 Gbps per port
  Max Split Ratio:             1:32 standard, 1:64 extended
  Encryption:                  AES-128 (optional)
  QoS:                         8 priority queues per port
  OMCI Support:                Yes (standard management)

Redundancy:
  Dual Uplinks:                2× 10GE per OLT (automatic failover)
  Hot-swappable Modules:       Yes (PSU, fan)
  Backup Uplink Path:          Via Core Switch (SW1)
  Recovery Time:               < 100 ms (fast reroute)

Management:
  Management Interface:         CLI, WEB, SNMP v3
  Monitoring:                  CPU, memory, temperature
  Alarms:                      Critical, major, minor, warning
  Logging:                     Syslog support
  NMS Integration:             Yes (vendor-specific)
```

### 6.1.4 OLT Deployment at Each Node

```
OLT-1 (Col-1, km 10):
  Primary Uplink:              Src_Router.P1 (10GE)
  Backup Uplink:               SW1.P7 (10GE)
  Coverage Area:               km 0-20 (20 km segment)
  FATs Served:                 40 locations (20L + 20R)
  Expected Load:               10.88 Gbps
  UPS Capacity:                3 kVA (2-4 hour runtime)
  Housed In:                   Utility hut at Column-1
  Power Supply:                AC from utility pole + battery backup

OLT-2 (Col-3, km 30):
  Primary Uplink:              Src_Router.P2 (10GE)
  Backup Uplink:               SW1.P8 (10GE)
  Coverage Area:               km 20-40
  FATs Served:                 40 locations (20L + 20R)
  Expected Load:               10.88 Gbps
  UPS Capacity:                3 kVA (2-4 hour runtime)
  Housed In:                   Utility hut at Column-3
  Power Supply:                AC from utility pole + battery backup

OLT-3 (Col-5, km 50):
  Primary Uplink:              Dest_Router.P2 (10GE)
  Backup Uplink:               SW1.P5 (10GE)
  Coverage Area:               km 40-60
  FATs Served:                 40 locations (20L + 20R)
  Expected Load:               10.88 Gbps
  UPS Capacity:                3 kVA (2-4 hour runtime)
  Housed In:                   Utility hut at Column-5
  Power Supply:                AC from utility pole + battery backup

OLT-4 (Col-7, km 70):
  Primary Uplink:              Dest_Router.P1 (10GE)
  Backup Uplink:               SW1.P6 (10GE)
  Coverage Area:               km 60-80
  FATs Served:                 40 locations (20L + 20R)
  Expected Load:               10.88 Gbps
  UPS Capacity:                3 kVA (2-4 hour runtime)
  Housed In:                   Utility hut at Column-7
  Power Supply:                AC from utility pole + battery backup

Total OLT Investment:
  Hardware Cost:               4 × $15,000 = $60,000
  Installation:                4 × $2,000 = $8,000
  UPS/Power:                   4 × $3,000 = $12,000
  ───────────────────────────────────────
  Total OLT Subsystem:         ~$80,000
```

---

## 6.2 Wi-Fi Access Point (AP)

### 6.2.1 AP Requirements Summary

```
Deployment Strategy:
  Total APs:                   680 units (640 base + 40 hotspot)
  Average per FAT:             4 APs (at 500m intervals)
  Peak Concurrent Users:       170,000
  Max Users per AP:            250
  Coverage Model:              Overlapping (seamless roaming)
```

### 6.2.2 Recommended AP Models

```
PRIMARY MODEL: Cisco Meraki MR74
  ┌──────────────────────────────────────────┐
  │ Standard:                   Wi-Fi 6 (802.11ax)      │
  │ Frequency Bands:            2.4 GHz + 5 GHz        │
  │ Channel Bandwidth:          20/40/80/160 MHz       │
  │ Throughput (rated):         2.4 Gbps               │
  │ Throughput (real-world):    800 Mbps               │
  │ Max Concurrent Users:       300                    │
  │ Coverage (outdoor):         100-150m               │
  │ PoE Consumption:            85W (PoE++)            │
  │ Operating Temp:             -10°C to +60°C         │
  │ Weather Rating:             IP67 (dust/water)      │
  │ MTBF:                       3-5 years              │
  │ Cost per AP:                ~$600-800              │
  │ Cloud Management:           Meraki Dashboard        │
  └──────────────────────────────────────────┘

ALTERNATIVE 1: Ruckus ZoneFlex M510
  ┌──────────────────────────────────────────┐
  │ Standard:                   Wi-Fi 6 (802.11ax)      │
  │ Throughput:                 600-800 Mbps           │
  │ Max Users:                  250-300                │
  │ PoE Consumption:            75W (PoE+)             │
  │ Coverage:                   100-150m outdoor       │
  │ IP67 Rating:                Yes                    │
  │ Robust Signal Processing:   Yes (Ruckus AI)        │
  │ Cost:                       ~$500-700              │
  │ Advantage:                  Great for crowded areas │
  └──────────────────────────────────────────┘

ALTERNATIVE 2: Ubiquiti UniFi 6 LR
  ┌──────────────────────────────────────────┐
  │ Standard:                   Wi-Fi 6 (802.11ax)      │
  │ Throughput:                 600 Mbps               │
  │ Max Users:                  250                    │
  │ PoE Consumption:            70W (PoE+)             │
  │ Coverage:                   140m (excellent)       │
  │ IP67 Rating:                Yes                    │
  │ Power over Ethernet:        60W average            │
  │ Cost:                       ~$300-400              │
  │ Advantage:                  Budget-friendly        │
  └──────────────────────────────────────────┘

RECOMMENDATION: Cisco Meraki MR74 (proven, cloud-managed, reliable)
BACKUP: Ruckus ZoneFlex M510 (better RF, good for crowded routes)
```

### 6.2.3 AP Technical Specifications (Detailed)

```
Physical & Environmental:
  Dimensions:                   260mm × 260mm × 30mm
  Weight:                       500-700g
  Mounting:                     Pole-mount kit included
  Weather Sealing:              IP67 (IP66+ minimum)
  Operating Temperature:        -10°C to +60°C
  Storage Temperature:          -40°C to +80°C
  Humidity:                     5-95% non-condensing
  Lightning Protection:         Grounding required

Wi-Fi 6 Specifications:
  Standard:                     IEEE 802.11ax
  Frequency Bands:              2.4 GHz + 5 GHz (dual-band)
  2.4 GHz Channels:             1-13 (depending on region)
  5 GHz Channels:               UNII-1,2,3,4 (depending on region)
  Channel Width:                20/40/80/160 MHz (automatic)
  Modulation:                   1024-QAM (maximum)
  Data Rates:                   11 Mbps to 2400 Mbps
  Max Real-World Throughput:    600-800 Mbps

Antenna:
  Type:                         Integrated omnidirectional
  Gain:                         3-5 dBi (2.4 GHz)
                                5-7 dBi (5 GHz)
  Polarization:                 Linear (can be swapped)
  MIMO:                         4×4 (2.4 GHz), 4×4 (5 GHz)
  Beamforming:                  Yes (MU-MIMO, downlink/uplink)

Radio Features:
  Transmit Power:               +20-24 dBm (typical)
  Sensitivity:                  -82 dBm @ 11Mbps (2.4GHz)
                                -72 dBm @ 1200Mbps (5GHz)
  Band Steering:                Yes (2.4G ↔ 5G automatic)
  Fast Roaming:                 802.11k/v/w support
  WPA3 Security:                Yes (latest encryption)

Power Specifications:
  Input Voltage:                PoE++ (95-240V AC injector)
  PoE Consumption:              70-90W (depending on load)
  Power Management:             Dynamic (auto-sleep at night)
  UPS Backed:                   Yes (via FAT cluster UPS)

User Experience:
  Max Concurrent Users:         250-300 per AP
  QoS Support:                  WMM, DiffServ, custom classes
  Airtime Fairness:             Yes (prevents slow clients)
  Load Balancing:               Yes (auto-distribute users)
  Roaming Optimization:         Yes (seamless handoff)

Management:
  Cloud Dashboard:              Vendor-specific (Meraki/UniFi/Ruckus)
  SSH/Telnet:                   Yes (CLI access)
  SNMP:                         Yes (monitoring)
  Syslog:                       Yes (troubleshooting)
  LED Indicators:               Power, Wi-Fi, PoE status

Reliability:
  MTBF (Mean Time Before Fail): 3-5 years typical
  Hardware Warranty:            1-3 years (vendor-dependent)
  Support Response:             24/7 available
  Replacement Parts:            Readily available
```

### 6.2.4 AP Deployment at FATs

```
Typical FAT Installation (at each 500m pole):

  Utility Pole (6-8m height)
  ├─ FAT Enclosure (weather-sealed)
  │  ├─ PoE Injector/Switch (8-16 port)
  │  ├─ UPS Battery Backup (1 kVA cluster)
  │  └─ Surge Protection
  │
  └─ 4 Outdoor Wi-Fi 6 APs (mounted on same/adjacent poles)
     ├─ AP-1: Oriented South (main coverage)
     ├─ AP-2: Oriented North (redundancy)
     ├─ AP-3: Oriented East (side coverage)
     └─ AP-4: Oriented West (load distribution)

  Cabling:
    ├─ PoE Cat6A Ethernet to each AP (~30-50m runs)
    ├─ Shielded, UV-resistant jacket
    ├─ Conduit protection (exposed runs)
    └─ Grounding conductors (lightning protection)

  Power Delivery:
    ├─ PoE++ from injector: 90W per port
    ├─ Actual AP consumption: 70-85W
    ├─ Safety margin: 5-20W per AP
    └─ UPS battery backup: 4-6 hour runtime

Cost per FAT Installation:
  FAT Enclosure:                $500
  PoE Injector (8-port):        $800
  4× Outdoor APs:               4 × $700 = $2,800
  UPS (1 kVA):                  $1,500
  Cabling & Installation:       $1,000
  ───────────────────────────────
  Total per FAT:                ~$6,600
  ×160 FATs:                    $1,056,000

Including 40 hotspot APs:
  40 × $1,650 (AP hardware):    $66,000
  ───────────────────────────────
  Total AP Subsystem:           ~$1,122,000
```

---

## 6.3 Fiber Infrastructure

### 6.3.1 Backbone Fiber Cable

```
Type:                    OS2 Single-Mode (ITU-T G.652.D)
Manufacturer Examples:   Corning SMF-28, Draka MetroCor

Physical Properties:
  Fiber Diameter:        8-10 μm (core) / 125 μm (cladding)
  Jacket:                PVC or polyamide outer jacket
  Attenuation:           0.19 dB/km @ 1550nm
                         0.35 dB/km @ 1310nm
  Dispersion:            17 ps/(nm·km) @ 1550nm
  Cut-off Wavelength:    < 1260 nm

Installation Type:       ADSS (All-Dielectric Self-Supporting)
  Design:                No metallic components
  Self-Supporting:       Can span 40-80m without additional strength members
  Tensile Strength:      > 50 kN (for 80m spans)
  Wind Loading:          Rated for 120+ km/h winds
  Ice Loading:           Support for up to 25mm ice accretion
  Temperature Range:     -40°C to +70°C (operational)

Cable Assembly:
  Number of Fibers:      12 strands minimum
  Active Fibers:         8 (used for network)
  Spare Fibers:          4 (reserved for future expansion)
  Buffer Tubes:          Loose tube construction (for future access)
  Strength Members:      Aramid yarn (Kevlar)
  Outer Diameter:        ~16-18mm
  Cable Weight:          ~200-250 kg/km (for aerial installation)

Splicing Requirements:
  Method:                Fusion splicing (preferred)
  Splice Loss:           < 0.2 dB typical
  Interval:              At each column (10 km segments)
  Expected Splices:      8 major splices + field repairs
  Backup Method:         Mechanical splicing (if needed, temporary)

Connectorization:
  Connector Type:        LC/APC (Angled Physical Contact)
  Insertion Loss:        < 0.3 dB per connector
  Return Loss:           > 55 dB (for APC connectors)
  Locations:             OLT entry/exit, FAT distribution points
```

### 6.3.2 Drop Fiber (FAT to AP)

```
Type Options:
  
Option 1: OS2 Single-Mode (preferred for long runs)
  Advantages:          Better for 50-100m drops
  Attenuation:         0.2 dB/km (same as backbone)
  Cost:                ~$0.50/m

Option 2: OM3 Multimode (alternative for short runs < 50m)
  Advantages:          Cheaper, easier to handle
  Attenuation:         0.35 dB/km @ 1550nm
  Cost:                ~$0.25/m

RECOMMENDATION: Use OS2 for consistency and future-proofing

Drop Fiber Specifications:
  Typical Length:       50-100m per FAT (to nearby APs)
  Cable Type:           Outdoor-rated (UV resistant)
  Jacket Color:        Yellow (single-mode convention)
  Protection:          Corrugated conduit or armored tubing
  Connectors:          LC/APC (field installable)
  Splicing:            Field splice @ FAT, connector @ AP
  Expected Loss:       < 0.5 dB per 100m run

Fiber Cost Summary:
  80 km backbone @ $200/km:         $16,000
  160 × 100m drops @ $100 per:      $16,000
  Splicing (200 splices):           $5,000
  Connectors (320 pieces):          $3,200
  Installation labor:               $10,000
  ────────────────────────────────────────
  Total Fiber Subsystem:            ~$50,200
```

---

## 6.4 POE Power Infrastructure

### 6.4.1 POE Injector/Switch

```
Function:        AC-to-PoE conversion, Ethernet switching
Quantity:        160 units (one per FAT, or clustered)
Power Source:    AC 220V from utility pole
Output:          PoE++ (95-240V input, 60-90W per port)

Typical Model: Ubiquiti PoE+ Pro 48-Port
  ┌──────────────────────────────────────────┐
  │ Ports:                      48 × PoE+     │
  │ Power Consumption:          960W input    │
  │ Per-Port Output:            60W (high)   │
  │ AC Input:                   220V (1.5Ø)  │
  │ Redundant PSU:              Yes (N+1)    │
  │ Managed Switching:          Gigabit      │
  │ SNMP Monitoring:            Yes          │
  │ Cost:                       ~$800        │
  │ Advantage:                  Scalable      │
  └──────────────────────────────────────────┘

Alternative: Cisco Catalyst POE Injector
  Ports:                        8 × PoE++
  Power Output:                 90W per port
  Managed:                      Yes
  Cost:                         ~$500 per unit
  Best for:                     Individual FAT clusters

Recommendation:
  Use Ubiquiti for high density (multiple FATs)
  Use Cisco for individual FAT redundancy
```

### 6.4.2 UPS Backup System

```
Deployment Strategy: Distributed backup for resilience

OLT-Level UPS (4 units):
  Capacity:                     3-5 kVA each
  Battery Type:                 Lithium-ion (preferred) or sealed lead-acid
  Runtime:                      2-4 hours @ full load
  Automatic Switchover:         < 4 ms
  Management:                   SNMP, email alerts
  Cost per Unit:                $3,000
  Total OLT UPS:                $12,000

FAT-Level UPS (distributed):
  Deployment:                   40 clusters (4 FATs per cluster)
  Capacity per Cluster:         1-1.5 kVA
  Battery Type:                 Lithium-ion preferred
  Runtime:                      4-6 hours @ typical load
  Automatic Switchover:         Immediate (no interruption)
  Management:                   Local LED indicators
  Cost per Unit:                $1,500
  Total FAT UPS (40 units):     $60,000

Total UPS Investment:
  OLT backup:                   $12,000
  FAT backup:                   $60,000
  Installation & cabling:       $10,000
  ───────────────────────────────────────
  Total UPS Subsystem:          ~$82,000

UPS Capacity Breakdown:
  Total UPS Capacity:           52 kVA
  Peak Load:                    77 kW (continuous)
  Autonomy @ peak:              ~40 minutes (UPS alone)
  Generator integration:        Extends to indefinite
  Practical scenario:           4-6 hour autonomy sufficient
```

---

## 6.5 Equipment Procurement Summary

```
┌─────────────────────────────────────────────────────────┐
│ TOTAL EQUIPMENT COST ESTIMATE                           │
├─────────────────────────────────────────────────────────┤
│ OLT Hardware (4 units)           $60,000               │
│ OLT Installation & Power          $20,000              │
├─────────────────────────────────────────────────────────┤
│ Wi-Fi APs (680 units)             $450,000             │
│ AP Mounting & Integration         $100,000             │
├─────────────────────────────────────────────────────────┤
│ FAT Enclosures (160 units)        $80,000              │
│ PoE Injectors (160 units)         $130,000             │
├─────────────────────────────────────────────────────────┤
│ Fiber Backbone (80 km)            $16,000              │
│ Drop Fibers (16 km total)         $16,000              │
│ Splicing & Connectorization       $8,200               │
├─────────────────────────────────────────────────────────┤
│ UPS Systems (OLT + FAT)           $82,000              │
├─────────────────────────────────────────────────────────┤
│ Installation Labor (80 km route)  $200,000             │
│ System Integration & Testing      $100,000             │
├─────────────────────────────────────────────────────────┤
│ Contingency (10%)                 $127,240              │
├─────────────────────────────────────────────────────────┤
│ TOTAL EQUIPMENT + INSTALLATION    $1,390,440           │
│ ESTIMATED COST RANGE              $1.2M - $1.5M        │
└─────────────────────────────────────────────────────────┘
```

---

**Next Section: [07-Power-Infrastructure.md](07-Power-Infrastructure.md)**
