# 4. Network Architecture
## معماری شبکه

---

## 4.1 Overall Network Topology

### Three-Tier Architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│ TIER-1: EDGE ROUTERS (Entry/Exit Points)                       │
│ ┌──────────────────┐                    ┌──────────────────┐   │
│ │  Src_Router      │                    │  Dest_Router     │   │
│ │  (SrcCity)       │                    │  (DestCity)      │   │
│ │  P1-P4: 10GE     │                    │  P1-P4: 10GE     │   │
│ └────────┬─────────┘                    └────────┬─────────┘   │
│          │                                       │              │
│          └───────────────┬───────────────────────┘              │
│                          │                                      │
│ TIER-2: CORE SWITCH (Redundancy & Load Balancing)             │
│                    ┌──────┴──────┐                             │
│                    │    SW1      │                             │
│                    │  8× 10GE    │                             │
│                    └──────┬──────┘                             │
│                          │                                      │
│                   ┌──────┴──────┐                              │
└───────────────────┼─────────────┼──────────────────────────────┘
                    │             │
       ┌────────────┴─┬───────────┴────────────┐
       │              │                        │
┌──────▼────────┐ ┌──▼──────────┐ ┌──────────▼──┐ ┌──────────┐
│ OLT-1 (Col-1) │ │ OLT-2(Col-3)│ │OLT-3(Col-5) │ │OLT-4    │
│    10-20km    │ │   30-40km   │ │   50-60km   │ │70-80km  │
│  16 PON ports │ │ 16 PON port │ │ 16 PON port │ │(Col-7)  │
│  2× 10GE UL   │ │ 2× 10GE UL  │ │ 2× 10GE UL  │ │2×10GE UL│
└──────┬────────┘ └──┬──────────┘ └──────┬──────┘ └────┬─────┘
       │             │                    │             │
    GPON SPLITTERS (PON Distribution)
       │             │                    │             │
  ┌────┴─────┐  ┌───┴──────┐  ┌─────────┴──┐  ┌───────┴───┐
  │ 40 FATs  │  │ 40 FATs  │  │  40 FATs   │  │ 40 FATs   │
  │(500m sp) │  │(500m sp) │  │ (500m sp)  │  │(500m sp)  │
  │(Col1-2)  │  │(Col3-4)  │  │ (Col5-6)   │  │(Col7-8)   │
  └────┬─────┘  └───┬──────┘  └─────────┬──┘  └───────┬───┘
       │             │                    │             │
   WI-FI APs (Access Layer)
       │             │                    │             │
   ┌───┴─────┐   ┌───┴──────┐   ┌────────┴──┐   ┌──────┴───┐
   │170 APs  │   │170 APs   │   │ 170 APs   │   │170 APs   │
   │(4/FAT)  │   │(4/FAT)   │   │(4/FAT)    │   │(4/FAT)   │
   │+10 spot │   │+10 spot  │   │+10 spot   │   │+10 spot  │
   └────┬────┘   └───┬──────┘   └────┬──────┘   └──────┬───┘
        │             │                │               │
   END-USERS (170,000 concurrent pilgrims)
```

---

## 4.2 Geographic Distribution

### Route Segments:
```
Segment        Location              Distance   Type
─────────────────────────────────────────────────────────────
1              SrcCity → Col-1       0-10 km    Active OLT-1
2              Col-1 → Col-2         10-20 km   Passive (splice)
3              Col-2 → Col-3         20-30 km   Active OLT-2
4              Col-3 → Col-4         30-40 km   Passive (splice)
5              Col-4 → Col-5         40-50 km   Active OLT-3
6              Col-5 → Col-6         50-60 km   Passive (splice)
7              Col-6 → Col-7         60-70 km   Active OLT-4
8              Col-7 → DestCity      70-80 km   Exit point

Total Backbone Fiber:                80 km
FAT Distribution Points:              160 locations
FAT Spacing:                          500 meters
OLT Spacing:                          20 km
Utility Pole Spacing:                 50 meters
```

---

## 4.3 Uplink Redundancy

### Primary + Backup Uplinks:

```
OLT-1 (Col-1, km 10):
  Primary:    Src_Router.P1 (10GE) ──→ OLT-1.P1
  Backup:     SW1.P7 (10GE) ──→ OLT-1.P2
  Status:     Dual uplinks (5 Gbps each)

OLT-2 (Col-3, km 30):
  Primary:    Src_Router.P2 (10GE) ──→ OLT-2.P1
  Backup:     SW1.P8 (10GE) ──→ OLT-2.P2
  Status:     Dual uplinks (5 Gbps each)

OLT-3 (Col-5, km 50):
  Primary:    Dest_Router.P2 (10GE) ──→ OLT-3.P1
  Backup:     SW1.P5 (10GE) ──→ OLT-3.P2
  Status:     Dual uplinks (5 Gbps each)

OLT-4 (Col-7, km 70):
  Primary:    Dest_Router.P1 (10GE) ──→ OLT-4.P1
  Backup:     SW1.P6 (10GE) ──→ OLT-4.P2
  Status:     Dual uplinks (5 Gbps each)
```

### Redundancy Benefits:
```
If primary link fails → automatic failover to backup
If entire OLT fails → traffic redistributes to other OLTs
If edge router fails → SW1 can feed all OLTs
No single point of failure affecting entire network
```

---

## 4.4 PON Distribution Architecture

### Per-OLT PON Configuration:

```
Each OLT has 16 PON Ports

Port Allocation (Left Side: 8 ports):
  PON-1, PON-2:    1:4 splitter    → serves 4 FATs each (8 FATs)
  PON-3 to PON-8:  1:2 splitter    → serves 2 FATs each (12 FATs)
  ────────────────────────────────────────────────
  Total (Left):    20 FATs

Port Allocation (Right Side: 8 ports):
  PON-9, PON-10:   1:4 splitter    → serves 4 FATs each (8 FATs)
  PON-11 to PON-16:1:2 splitter    → serves 2 FATs each (12 FATs)
  ────────────────────────────────────────────────
  Total (Right):   20 FATs

Total per OLT:     40 FATs × 4 OLTs = 160 FATs ✓
```

### Splitter Ratios Explained:

```
1:4 Splitter (used for high-traffic areas):
  PON Port Capacity:     2.5 Gbps
  Each FAT receives:     2.5 ÷ 4 = 625 Mbps
  Typical users/FAT:     1,000-1,500 (at hotspots)
  
1:2 Splitter (used for medium-traffic areas):
  PON Port Capacity:     2.5 Gbps
  Each FAT receives:     2.5 ÷ 2 = 1.25 Gbps
  Typical users/FAT:     500-800 (regular areas)

Rationale:
  → Higher split ratio (1:4) for hotspots (rest areas)
  → Lower split ratio (1:2) for regular segments
  → Balances capacity distribution across route
```

---

## 4.5 Fiber Distribution

### Backbone Fiber Path:

```
SrcCity Edge Router
        │
        ├─ OS2 SMF-28 (ADSS)
        ├─ 10 km on utility poles
        ├─ 50m pole spacing
        ├─ 12 fiber strands (8 active + 4 spare)
        │
Col-1 (OLT-1) ─── Primary active node
        │
        ├─ Fiber continues (10 km)
        │
Col-2 ─── Passive splice point (no equipment)
        │
        ├─ Fiber continues (10 km)
        │
Col-3 (OLT-2) ─── Primary active node
        │
        ├─ Fiber continues (10 km)
        │
Col-4 ─── Passive splice point (no equipment)
        │
        ├─ Fiber continues (10 km)
        │
Col-5 (OLT-3) ─── Primary active node
        │
        ├─ Fiber continues (10 km)
        │
Col-6 ─── Passive splice point (no equipment)
        │
        ├─ Fiber continues (10 km)
        │
Col-7 (OLT-4) ─── Primary active node
        │
        ├─ Fiber continues (10 km)
        │
DestCity Edge Router
```

### Drop Fiber Installation:

```
FAT Location (Utility Pole, 500m intervals):
  ├─ Main fiber arrives from splitter
  ├─ Passive 1:16 splitter mounted in FAT enclosure
  ├─ 16 drop fibers exit (one per AP group)
  ├─ OS2 or OM3/OM4 fiber type
  ├─ 50-100m runs to individual APs
  ├─ Protected in corrugated conduit
  └─ LC/APC connectors at both ends

Typical FAT Capacity:
  PON Input:         625 Mbps or 1.25 Gbps (depending on splitter)
  Output per AP:     156 Mbps (625÷4) or 312 Mbps (1.25÷4)
  Typical APs/FAT:   4 units
  Total users/FAT:   1,000-2,000 (concurrent, at peak)
```

---

## 4.6 Access Layer (Wi-Fi)

### AP Deployment Pattern:

```
For each FAT location:

  FAT (pole-mounted, 6-8m height)
  ├─ POE Injector/Switch (8-16 port)
  ├─ UPS backup (local or cluster)
  │
  └─ 4 Outdoor Wi-Fi 6 APs (typical)
     ├─ AP-1: Horizontal coverage (main road)
     ├─ AP-2: Secondary coverage (side areas)
     ├─ AP-3: Redundancy/overlap
     └─ AP-4: Peak load relief

Mounting:
  ├─ Height: 6-8 meters above ground
  ├─ Pole: Same utility pole as FAT
  ├─ Orientation: Omnidirectional or directional
  ├─ Protection: Grounding + lightning protection
  └─ Spacing: 500m between FATs (each with 4 APs)
       ⟹ AP density: ~8 APs per km
       ⟹ Coverage overlap: ~30% (ensures seamless roaming)
```

### Service Area per AP:

```
Outdoor Wi-Fi 6 AP Specifications:
  ├─ Coverage Radius: 100-150m
  ├─ Max Users: 250-300 per AP
  ├─ Throughput: 600-800 Mbps (real-world)
  └─ POE Power: 60-90W

Typical Service Pattern:
  ├─ At rest area (hotspot): 200-250 users per AP
  ├─ On regular route: 100-150 users per AP
  └─ Overlap area: Automatic band-steering (2.4G ↔ 5G)

User Capacity Calculation:
  160 FATs × 4 APs = 640 APs
  640 × 250 users = 160,000 (at regular density)
  +40 extra APs at hotspots = 680 total
  680 × 250 = 170,000 ✓ (covers peak)
```

---

## 4.7 Power Distribution Architecture

### AC Power Path:

```
Utility Substation
       │
       ├─ 220V/380V 3-phase power lines (on poles)
       │
  FAT Locations (160 sites, 500m spacing)
       │
       ├─ Breaker box mounted on pole
       ├─ AC input: 220V single-phase (available)
       │
       └─ POE Injector/Switch
          ├─ Input: AC 220V, 10-20A typical
          ├─ Output: 16× POE++ ports
          ├─ Per-port power: 60-90W
          ├─ UPS input: Connected for backup
          │
          └─ To 4 Outdoor APs
             ├─ PoE Ethernet cable Cat6A (90m max)
             ├─ Power over Ethernet: 75W per AP
             └─ Auto power adjustment (PoE negotiation)

OLT Sites (4 locations):
       │
       ├─ AC 220V/380V 3-phase power
       ├─ OLT consumption: ~800W per unit
       ├─ UPS battery backup: 3-5 kVA per OLT
       │  └─ Runtime: 2-4 hours at full load
       │
       └─ Optional Generator (recommended)
          └─ 50 kVA (covers all 4 OLTs + FATs)
```

### UPS Backup Distribution:

```
Strategy: Distributed backup for resilience

OLT-level UPS:
  ├─ OLT-1: 3 kVA UPS (runtime: 2 hours)
  ├─ OLT-2: 3 kVA UPS (runtime: 2 hours)
  ├─ OLT-3: 3 kVA UPS (runtime: 2 hours)
  └─ OLT-4: 3 kVA UPS (runtime: 2 hours)
     Total OLT backup: 12 kVA

FAT-level UPS:
  ├─ Cluster 1 (FAT 1-4): 1 kVA UPS
  ├─ Cluster 2 (FAT 5-8): 1 kVA UPS
  ├─ ... (40 clusters of 4 FATs each)
  └─ Total FAT backup: ~40 kVA
     Covers ~160 APs with 4-6 hour autonomy

Total UPS Capacity: ~52 kVA
Coverage:
  ├─ Critical infrastructure (OLTs): 100% backup
  ├─ Regional (FAT clusters): 100% backup
  └─ Worst-case: 4-6 hour autonomy before generator needed
```

---

## 4.8 Network Management & Monitoring

### NOC (Network Operations Center) Architecture:

```
NOC Location: SrcCity (edge router location)

Functions:
  ├─ 24/7 monitoring (staffed)
  ├─ Performance tracking (automated)
  ├─ Alarm management (automated + manual)
  ├─ Traffic analysis (real-time)
  └─ Incident response (rapid)

Tools:
  ├─ SNMP monitoring (OLT, switches)
  ├─ Wi-Fi site survey (AP health)
  ├─ Fiber OTDR testing (weekly)
  ├─ Power monitoring (UPS status)
  └─ User analytics (traffic patterns)

Alerting:
  ├─ Critical: CPU > 80%, Link down → 5 min response
  ├─ Major: Utilization > 70% → 30 min response
  ├─ Minor: Temperature > 45°C → 2 hour response
  └─ Auto-escalation if unresolved
```

---

## 4.9 Redundancy & Failover Strategy

### Single-Point Failure Recovery:

```
Scenario 1: OLT-2 Hardware Failure
  ├─ Traffic: Shifts to OLT-1, OLT-3, OLT-4
  ├─ New per-OLT load: 10.88 + 10.88/3 = 14.5 Gbps
  ├─ Capacity available: 40 Gbps per OLT
  ├─ Impact: Service continues (elevated latency)
  └─ Recovery: 24-48 hours (replacement)

Scenario 2: Fiber Cut (backbone)
  ├─ Affected: All OLTs downstream of cut
  ├─ Impact: 40% users lose connectivity (40 FATs)
  ├─ Duration: 4-8 hours (splice repair + testing)
  └─ Mitigation: Pre-install dual fiber for critical spans

Scenario 3: Power Loss (multiple FATs)
  ├─ UPS provides: 4-6 hour autonomy
  ├─ Generator can extend: Indefinitely
  ├─ User impact: Limited to offline period
  └─ Recovery: Automatic (AC restoration)

Scenario 4: Extreme Weather
  ├─ ADSS fiber: Designed for outdoor use
  ├─ APs: IP67 rated (weather resistant)
  ├─ Expected impact: Minimal (tested design)
  └─ Recovery: Inspection + repairs as needed
```

---

## 4.10 Scaling & Future Expansion

### Growth Capacity (if repeated seasons):

```
Year 1 (Proposed):     170,000 concurrent users
                       43.52 Gbps demand
                       27.2% utilization
                       Margin: 116.48 Gbps available

Year 2 (Growth +10%):  187,000 concurrent users
                       47.87 Gbps demand
                       29.9% utilization
                       Margin: 112.13 Gbps available

Year 3 (Growth +18%):  200,000 concurrent users
                       51.2 Gbps demand
                       32% utilization
                       Margin: 108.8 Gbps available

Capacity Headroom: Can support 3-4× growth before needing:
  ├─ Additional OLTs (add 5th & 6th OLT)
  ├─ Upgrade to 10G-PON (future technology)
  └─ Parallel backbone installation
```

---

**Next Section: [05-Technical-Dimensioning.md](05-Technical-Dimensioning.md)**
