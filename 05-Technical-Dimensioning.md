# 5. Technical Dimensioning
## محاسبات فنی و ابعادگذاری

---

## 5.1 Bandwidth Calculation & Capacity Planning

### 5.1.1 Peak Bandwidth Formula

```
Formula: Total Peak Bandwidth = Concurrent Users × Per-User Bandwidth

Peak Day (Day 3) - Peak Hour:
  ┌──────────────────────────────────────────┐
  │ Concurrent Users:       170,000           │
  │ Per-User Bandwidth:     256 Kbps          │
  │ ──────────────────────────────────────────│
  │ Total Peak Demand:  170,000 × 256 Kbps   │
  │                   = 43,520,000 Kbps      │
  │                   = 43,520 Mbps          │
  │                   = 43.52 Gbps           │
  └──────────────────────────────────────────┘
```

### 5.1.2 Per-User Bandwidth Justification

```
Service Mix (% of data):
  WhatsApp/Telegram Messaging:    45%  →  ~50 Kbps
  Voice Messaging (audio):        25%  →  ~100 Kbps
  Voice Calls (VoIP codec):       20%  →  ~64 Kbps
  Protocol Overhead:              10%  →  ~42 Kbps
  ──────────────────────────────────────────
  Total per User:                 100% →  256 Kbps

Justification:
  ✓ Text/voice-only (no video)
  ✓ Intermittent usage (not continuous)
  ✓ Low bitrate codecs (G.729, Opus)
  ✓ Compression enabled (WhatsApp uses ~20 Kbps for voice)
  ✓ Industry standard for similar events
```

### 5.1.3 Network Total Capacity

```
GPON Standards (ITU-T G.984):
  ┌──────────────────────────────────────┐
  │ Per PON Port (Downstream):  2.5 Gbps │
  │ Per PON Port (Upstream):    1.25 Gbps│
  │ Max Split Ratio:            1:32     │
  │ Standard Max Distance:      20 km    │
  └──────────────────────────────────────┘

Network Calculation:
  Total OLTs:                 4 units
  PON Ports per OLT:          16 ports
  Total PON Ports:            4 × 16 = 64 ports
  
  Downstream Capacity:        64 × 2.5 Gbps = 160 Gbps
  Upstream Capacity:          64 × 1.25 Gbps = 80 Gbps
```

### 5.1.4 Utilization & Margin Analysis

```
Capacity Margin Calculation:
  ┌──────────────────────────────────────────────────────┐
  │ Available Network Capacity:     160 Gbps              │
  │ Peak Demand:                     43.52 Gbps          │
  │ ──────────────────────────────────────────────────────│
  │ Utilization:                43.52 ÷ 160 = 27.2%     │
  │ Capacity Margin:            160 ÷ 43.52 = 3.68×     │
  │ Status:                     ✓ EXCELLENT              │
  └──────────────────────────────────────────────────────┘

Margin Interpretation:
  ✓ 27.2% utilization = very comfortable (industry norm: 50-70%)
  ✓ 3.68× margin = can handle 3.68× growth
  ✓ Headroom for:
    - Future seasons (+10-20% growth)
    - Uneven traffic distribution
    - Transient spikes (2-3× peak)
    - Equipment redundancy
```

---

## 5.2 Per-OLT Dimensioning

### 5.2.1 Load Distribution Across OLTs

```
Assuming equal distribution:
  Total Peak Demand:          43.52 Gbps
  Number of OLTs:             4 units
  ──────────────────────────────────────────
  Per-OLT Allocation:         43.52 ÷ 4 = 10.88 Gbps

Per OLT Specifications:
  ┌──────────────────────────────────────────────────────┐
  │ OLT-1 (Col-1, km 10):                                │
  │   PON Ports:                16 ports                 │
  │   Total Capacity:           16 × 2.5 = 40 Gbps     │
  │   Allocated Load:           10.88 Gbps              │
  │   Utilization:              27.2%                    │
  │   Headroom:                 29.12 Gbps              │
  │                                                      │
  │ OLT-2, OLT-3, OLT-4: IDENTICAL                       │
  └──────────────────────────────────────────────────────┘
```

### 5.2.2 Traffic Distribution Scenarios

```
Scenario 1: Uniform Distribution (theoretical)
  Each OLT: 10.88 Gbps → 27.2% utilization ✓

Scenario 2: Peak at OLT-2 (hotspot concentration)
  OLT-1: 8.5 Gbps  (21.3% utilization)
  OLT-2: 15.0 Gbps (37.5% utilization) ← slight peak
  OLT-3: 10.5 Gbps (26.3% utilization)
  OLT-4: 9.5 Gbps  (23.8% utilization)
  Status: Still very comfortable ✓

Scenario 3: Extreme (worst case OLT overloaded)
  Single OLT peak: 20 Gbps
  Per-OLT capacity: 40 Gbps
  Utilization: 50%
  Status: Acceptable (though unlikely) ✓

Conclusion: No OLT will exceed 50% utilization even in worst case
```

---

## 5.3 Per-PON-Port Analysis

### 5.3.1 Average Load per PON Port

```
Calculation:
  Total Peak Demand:    43.52 Gbps
  Total PON Ports:      64 ports
  ──────────────────────────────────────
  Average per Port:     43.52 ÷ 64 = 0.68 Gbps = 680 Mbps
  Per-Port Capacity:    2.5 Gbps
  ──────────────────────────────────────
  Utilization:          680 ÷ 2,500 = 27.2%
  Available Headroom:   2.5 - 0.68 = 1.82 Gbps ✓
```

### 5.3.2 Splitter Impact on Bandwidth

```
Example 1: 1:4 Splitter (high-capacity FAT)
  ┌──────────────────────────────────────────┐
  │ PON Port Capacity:      2.5 Gbps          │
  │ Split Ratio:            1:4               │
  │ Per-FAT Bandwidth:      625 Mbps          │
  │ APs per FAT:            4 units           │
  │ Per-AP Bandwidth:       156 Mbps          │
  │                                           │
  │ User Demand (250 users × 256 Kbps):      │
  │                         64 Mbps           │
  │                                           │
  │ AP Utilization:         64 ÷ 156 = 41%  │
  │ Status:                 ✓ GOOD MARGIN    │
  └──────────────────────────────────────────┘

Example 2: 1:2 Splitter (medium-capacity FAT)
  ┌──────────────────────────────────────────┐
  │ PON Port Capacity:      2.5 Gbps          │
  │ Split Ratio:            1:2               │
  │ Per-FAT Bandwidth:      1.25 Gbps         │
  │ APs per FAT:            4 units           │
  │ Per-AP Bandwidth:       312 Mbps          │
  │                                           │
  │ AP Utilization:         64 ÷ 312 = 20%  │
  │ Status:                 ✓ EXCELLENT      │
  └──────────────────────────────────────────┘
```

---

## 5.4 FAT Distribution & Capacity

### 5.4.1 FAT Count & Spacing

```
FAT Distribution:
  ┌──────────────────────────────────────────┐
  │ OLT-1 (SrcCity → Col-2):     40 FATs    │
  │ OLT-2 (Col-2 → Col-4):       40 FATs    │
  │ OLT-3 (Col-4 → Col-6):       40 FATs    │
  │ OLT-4 (Col-6 → DestCity):    40 FATs    │
  │ ──────────────────────────────────────────│
  │ TOTAL:                       160 FATs    │
  └──────────────────────────────────────────┘

Spacing Verification:
  Total Route Distance:         80 km = 80,000 m
  Total FATs:                   160 units
  Average Spacing:              80,000 ÷ 160 = 500 m ✓
  Actual Spacing:               Every 500 m on poles
```

### 5.4.2 Load Distribution per FAT

```
Peak Users Distribution:
  Total Peak Concurrent:        170,000 users
  Total FATs:                   160 units
  ──────────────────────────────────────────
  Average per FAT:              170,000 ÷ 160 = 1,062.5 users

But Distribution is NOT Uniform:
  High-traffic FATs (hotspots):  2,000 users
  Medium-traffic FATs:           1,500 users
  Low-traffic FATs (roads):      500 users
  Empty FATs (night):            100 users

Capacity per FAT (worst case):
  FAT with 2,000 users:
    Bandwidth per user:         2.5 Gbps ÷ 2,000 = 1.25 Mbps
    Required per user:          256 Kbps
    Safety margin:              1.25 Mbps ÷ 0.256 Mbps = 4.9×✓
```

---

## 5.5 Wi-Fi Access Point Dimensioning

### 5.5.1 AP Capacity Requirements

```
Outdoor Wi-Fi 6 AP Specifications (typical):
  ┌──────────────────────────────────────────┐
  │ Standard:               802.11ax (Wi-Fi 6)│
  │ Frequency:              2.4 GHz + 5 GHz   │
  │ Real-World Throughput:  600-800 Mbps      │
  │ Max Concurrent Users:   250-300           │
  │ Coverage Radius:        100-150m outdoor  │
  │ Power Consumption:      60-90W (PoE++)    │
  │                                           │
  │ Recommended Models:                       │
  │  • Cisco Meraki MR74                      │
  │  • Ruckus ZoneFlex M510                   │
  │  • Ubiquiti UniFi 6 LR                    │
  │  • Extreme Networks WS-AP7562             │
  └──────────────────────────────────────────┘
```

### 5.5.2 AP Deployment Calculation

```
Capacity-Based Approach:
  Peak Concurrent Users:        170,000
  Max Users per AP:             250
  ──────────────────────────────────────────
  Minimum APs Required:         170,000 ÷ 250 = 680 APs

Actual Deployment:
  Base FATs:                    160 locations
  APs per FAT (regular):        4 units
  Base APs:                     160 × 4 = 640 APs
  
  Additional (hotspots):        40 APs
  (extra at rest areas, checkpoints, ritual sites)
  
  TOTAL APs:                    680 units ✓

Capacity Verification:
  Total APs:                    680
  Capacity per AP:              250 users
  Total Capacity:               680 × 250 = 170,000 users ✓
  Status:                       EXACTLY matches peak demand
```

### 5.5.3 AP Bandwidth per User

```
Path: Fiber → FAT → AP → User Device

Step 1: Fiber to FAT
  PON Downstream:               2.5 Gbps (shared among FATs on port)
  Example (1:4 splitter):       2.5 ÷ 4 = 625 Mbps per FAT

Step 2: FAT to AP
  FAT Bandwidth:                625 Mbps (per FAT)
  APs per FAT:                  4 units
  Per AP:                        625 ÷ 4 = 156 Mbps

Step 3: AP to User
  AP Capacity:                  156 Mbps
  Users per AP:                 250 (at peak)
  Per User:                     156 ÷ 250 = 624 Kbps
  
Step 4: QoS Verification
  User Demand:                  256 Kbps
  Available per User:           624 Kbps
  Margin:                       624 ÷ 256 = 2.44× ✓
  Status:                       GOOD (sufficient margin)
```

---

## 5.6 Power Budget Analysis

### 5.6.1 Optical Power Budget (GPON Path)

```
PON Transmission Path Analysis:

Transmit (OLT):
  OLT Output Power:             +3 dBm (typical for GPON)

Fiber Attenuation:
  Fiber Type:                   OS2 Single-Mode (SMF-28)
  Distance (per segment):       20 km (worst case)
  Attenuation Coefficient:      0.2 dB/km
  Total Fiber Loss:             20 × 0.2 = -4.0 dB

Active Components:
  Splitter Loss (1:4):          -7.0 dB
    (or 1:2 splitter = -3.5 dB, but more conservative)
  Connector Loss (×2, 0.3 dB):  -0.6 dB
  FAT/Cable Loss:               -0.5 dB

Design Margin (aging):          -2.0 dB

Total Path Loss:
  ┌──────────────────────────────────────────┐
  │ +3 (transmit) - 4.0 (fiber) - 7.0 (splitter)│
  │ - 0.6 (connectors) - 0.5 (FAT) - 2.0 (margin)│
  │ = -14.3 dB total path loss               │
  └──────────────────────────────────────────┘

Receiver Side:
  Receiver Sensitivity:         -28 dBm (typical ONT)
  Available Power Budget:       3 - (-28) = 31 dB

Headroom Calculation:
  ┌──────────────────────────────────────────┐
  │ Available Budget:           31 dB        │
  │ Used Budget:                14.3 dB      │
  │ ──────────────────────────────────────────│
  │ Headroom:                   16.7 dB      │
  │ Status:                     ✓ EXCELLENT  │
  └──────────────────────────────────────────┘

Interpretation:
  ✓ 16.7 dB headroom = can support:
    - Splitter upgrade (1:4 → 1:8 = -9 dB)
    - Future distance extension
    - Fiber aging (0.03 dB/km/year typical)
    - Additional splices/connectors
```

### 5.6.2 Power Consumption Calculation

```
Continuous Power Demand:

OLT Sites (4 locations):
  Per OLT:                      800 W
  Total (4 OLTs):               4 × 800 = 3,200 W = 3.2 kW

FAT/AP Distribution (160 FATs):
  Per FAT POE Injector:         ~35 W (active) + 25 W (loss) = 60 W
  4 APs per FAT:                4 × 75 W = 300 W
  Per FAT Total:                60 + 300 = 360 W
  Total (160 FATs):             160 × 360 = 57,600 W = 57.6 kW

Power Distribution & Losses:
  OLT Power Supply Loss:        ~20% = 640 W
  POE Injector Loss:            ~10% = 5.76 kW
  
  Total Continuous (with loss): 3.2 + 57.6 + 0.64 + 5.76 = 67.2 kW
  With 15% growth margin:       67.2 × 1.15 = 77.3 kW

Final Power Requirement:
  ┌──────────────────────────────────────────┐
  │ Total Continuous Load:      ~77 kW       │
  │ Peak Load (startup):        ~90 kW       │
  │ Recommended Utility Supply:  100+ kW     │
  └────────────────────���─────────────────────┘
```

---

## 5.7 Latency & Jitter Analysis

### 5.7.1 End-to-End Latency Breakdown

```
Latency Components:

1. Fiber Propagation (80 km round-trip):
   Distance:                     80 km × 2 (up+down) = 160 km
   Speed of light in fiber:      ~2/3 × c = 200,000 km/s
   Propagation time:             160 ÷ 200,000 = 0.8 ms
   BUT one-way:                  0.4 ms

2. OLT Processing:
   Buffer processing:            1-2 ms
   GPON MAC overhead:            1-2 ms
   Total OLT:                    2-4 ms

3. FAT (Passive - no delay):    0 ms

4. Wi-Fi AP Processing:
   Wireless medium access:       5-10 ms (CSMA/CA)
   Encryption/decryption:        1-2 ms
   Total AP:                     6-12 ms

5. User Device (smartphone):
   Application processing:       5-10 ms
   OS/Driver overhead:           2-5 ms
   Total Device:                 7-15 ms

6. Internet Edge/Content Server:
   Cloud processing:             10-20 ms

Total End-to-End:
  ┌──────────────────────────────────────────┐
  │ Best Case:                                │
  │  0.4 + 2 + 0 + 6 + 7 + 10 = 25.4 ms     │
  │                                           │
  │ Typical Case:                             │
  │  0.4 + 3 + 0 + 9 + 10 + 15 = 37.4 ms    │
  │                                           │
  │ Worst Case (peak load):                   │
  │  0.4 + 4 + 0 + 12 + 15 + 20 = 51.4 ms   │
  │                                           │
  │ Target Requirement:           < 150 ms   │
  │ Status:                       ✓ ACHIEVED │
  └──────────────────────────────────────────┘

Interpretation:
  ✓ 37-50 ms latency is EXCELLENT for messaging/voice
  ✓ VoIP quality acceptable up to 150 ms
  ✓ Text messaging requires < 500 ms (we're well under)
```

### 5.7.2 Jitter Analysis

```
Jitter (Latency Variation):

Expected Jitter:
  Fiber propagation jitter:     ~0.1 ms (minimal)
  OLT queueing:                 ~5 ms (with QoS)
  Wi-Fi MAC variation:          ~10 ms (wireless medium)
  ──────────────────────────────────────────
  Total Jitter:                 ~10-15 ms

VoIP Jitter Buffer:
  Typical smartphone buffer:    30-50 ms
  Our network jitter:           10-15 ms
  ──────────────────────────────────────────
  Safety Margin:                15-40 ms ✓ (good)

QoS Configuration:
  Voice traffic class:          Priority 1 (high)
  Buffering:                    Minimal (reduce jitter)
  Packet marking:               DSCP EF (Expedited Forwarding)
  Status:                       ✓ Good for voice calls
```

---

## 5.8 Packet Loss & Redundancy

### 5.8.1 Expected Packet Loss Rate

```
Packet Loss Sources:

1. Fiber Link (GPON):
   Optical layer FEC:           < 0.1% (error correction)
   Splitter insertion loss:     < 0.05%
   Total GPON:                  < 0.15%

2. Wi-Fi Radio:
   Typical outdoor Wi-Fi 6:     0.5-2% (environment-dependent)
   With QoS/retransmit:         < 1%

3. Network Congestion:
   At 27% utilization:          < 0.1%
   (very comfortable buffer)

Total Network Packet Loss:
  ┌──────────────────────────────────────────┐
  │ Best Case:                    < 0.5%     │
  │ Typical Case:                 0.5-1.0%   │
  │ Worst Case (peak):            1.0-2.0%   │
  │                                           │
  │ Target Requirement:           < 2%       │
  │ Status:                       ✓ MET      │
  └──────────────────────────────────────────┘

VoIP Quality Impact:
  MOS (Mean Opinion Score) vs Packet Loss:
    < 0.5%  → MOS 4.4 (Excellent)
    0.5-1%  → MOS 4.2 (Very Good)
    1-2%    → MOS 4.0 (Good)
    2-5%    → MOS 3.5 (Fair)
    > 5%    → MOS < 3 (Poor)
  
  Our Expected: MOS 4.0-4.4 ✓ (Excellent)
```

---

## 5.9 Availability Calculation

### 5.9.1 MTBF & MTTR Analysis

```
Reliability Components:

Fiber Infrastructure:
  MTBF (Mean Time Between Failures): 10-15 years typical
  MTTR (Mean Time To Repair):       4-8 hours (for 80 km)
  Annual Downtime Risk:             ~0.5% (minimal)

OLT Equipment:
  MTBF:                             5-7 years (carrier-grade)
  MTTR:                             2-4 hours (with hot-swap modules)
  Redundancy:                       Dual uplinks (continuous service)
  Annual Risk:                      ~0.3%

Wi-Fi APs:
  MTBF:                             3-5 years
  MTTR:                             30-60 minutes (field replacement)
  Redundancy:                       4 APs per FAT (can lose one)
  Annual Risk:                      ~1-2%

Power Supply:
  MTBF:                             10+ years (utility)
  UPS MTBF:                         5 years
  MTTR:                             1-2 hours (UPS)
  Annual Risk:                      ~0.5%
```

### 5.9.2 Network Availability Target

```
Availability Requirement:
  Target: 99.5% availability

Allowed Downtime (2-month operation):
  60 days × 24 hours = 1,440 hours
  99.5% availability = 99.5% uptime
  ──────────────────────────────────────────
  Allowed downtime:     1,440 × 0.5% = 7.2 hours

How to Achieve:
  ✓ Dual uplinks per OLT (automatic failover)
  ✓ Distributed UPS (4-6 hour autonomy)
  ✓ 24/7 monitoring (NOC)
  ✓ Spare equipment stock (OLT, APs, FATs)
  ✓ Vendor SLA (4-hour MTTR for critical failures)
  ✓ Preventive maintenance (weekly fiber testing)

Expected Achievement:
  With redundancy: 99.5% achievable ✓
  With generator backup: 99.7%+ possible
```

---

## 5.10 Network Summary Table

```
┌─────────────────────────────────────────────────────────────────┐
│ DIMENSIONING SUMMARY                                            │
├─────────────────────────────────────────────────────────────────┤
│ CAPACITY METRICS                                                │
│  Peak Demand:                43.52 Gbps                        │
│  Network Capacity:           160 Gbps                          │
│  Utilization:                27.2%                             │
│  Margin:                     3.68×                             │
│  Status:                     ✓ EXCELLENT                       │
├─────────────────────────────────────────────────────────────────┤
│ PER-OLT SPECS (×4)                                              │
│  PON Ports:                  16 per OLT                        │
│  Capacity:                   40 Gbps per OLT                   │
│  Allocated Load:             10.88 Gbps                        │
│  Utilization:                27.2%                             │
│  Status:                     ✓ GOOD                            │
├─────────────────────────────────────────────────────────────────┤
│ FAT & AP DEPLOYMENT                                             │
│  Total FATs:                 160 units                         │
│  Total APs:                  680 units                         │
│  User Capacity:              170,000 concurrent               │
│  Status:                     ✓ EXACT MATCH                    │
├─────────────────────────────────────────────────────────────────┤
│ PERFORMANCE METRICS                                             │
│  Latency (P95):              < 50 ms                           │
│  Target:                     < 150 ms                          │
│  Packet Loss:                0.5-2%                            │
│  Target:                     < 2%                              │
│  Availability:               99.5%                             │
│  Status:                     ✓ ALL MET                         │
├─────────────────────────────────────────────────────────────────┤
│ POWER REQUIREMENTS                                              │
│  Continuous Load:            77 kW                             │
│  Peak Load:                  90 kW                             │
│  UPS Backup Capacity:        52 kVA                            │
│  Autonomy:                   4-6 hours                         │
│  Status:                     ✓ ADEQUATE                        │
└─────────────────────────────────────────────────────────────────┘
```

---

**Next Section: [06-Device-Specifications.md](06-Device-Specifications.md)**
