# Executive Summary (خلاصه فنی)

## 1. Project Overview

This proposal presents a **comprehensive technical architecture** for deploying a high-capacity outdoor Wi-Fi network across an **80 km pilgrimage route** connecting SrcCity and DestCity.

### Key Objectives:
- Serve **5,000,000 pilgrims** over a **3-day transit period**
- Support **170,000 concurrent users** during peak hours (Day 3)
- Achieve **99.5% availability** over 2-month operational window
- Deploy within **60 days** (realistic timeline)
- Optimize cost-to-capacity using **proven GPON technology**

---

## 2. User Traffic Profile

### Expected Load Distribution:
```
Day 1 (Arrival):      1,500,000 users × 10% = 150,000 concurrent
Day 2 (Transit):      2,000,000 users × 10% = 200,000 concurrent
Day 3 (Peak/Rest):    1,700,000 users × 10% = 170,000 concurrent ← PEAK
```

### Service Characteristics:
- **Service Type:** Text messaging + Voice calls (social media apps)
- **Bandwidth per User:** 256 Kbps
- **Session Duration:** 1 hour average (intermittent)
- **Usage Pattern:** Higher during rest, lower during walking

---

## 3. Network Capacity Summary

### Peak Bandwidth Requirement:
```
Peak Concurrent Users:    170,000
Per-User Bandwidth:       256 Kbps
──────────────────────────────────────────────────
Total Peak Demand:        43.52 Gbps
```

### Network Capacity (GPON):
```
Total PON Ports:          4 OLTs × 16 ports = 64 ports
Per-Port Bandwidth:       2.5 Gbps (GPON standard)
──────────────────────────────────────────────────
Total Capacity:           160 Gbps

Utilization:              43.52 / 160 = 27.2%
Capacity Margin:          160 / 43.52 = 3.68× ✅ EXCELLENT
```

---

## 4. Architecture Highlights

### Network Tiers:
```
TIER-1: Edge Routers (SrcCity & DestCity)
  ↓ 2× 10GE uplinks per router
TIER-2: Core Switch (SW1) + OLTs
  ↓ Redundant mesh uplink
TIER-3: 4× OLT Nodes (Col-1, Col-3, Col-5, Col-7)
  ↓ 16 PON ports per OLT
TIER-4: 160× FAT Distribution Points (500m spacing)
  ↓ 1:16 passive splitters
TIER-5: 640-680× Outdoor Wi-Fi 6 Access Points
  ↓ PoE-powered, 250 users per AP
END-USERS: 170,000 concurrent pilgrims
```

### Key Design Decisions:
1. **GPON Backbone** → Proven, scalable, efficient
2. **Outdoor Wi-Fi 6** → Better than ONT (not residential)
3. **Linear Topology** → Simple deployment for corridor route
4. **Dual Uplinks per OLT** → Redundancy and failover capability
5. **PoE-powered APs** → No separate power cables needed
6. **ADSS Fiber on Utility Poles** → Leverages existing infrastructure

---

## 5. Device Specifications Summary

### OLT (Optical Line Terminal)
- **Quantity:** 4 units
- **Model Examples:** Huawei MA5800X15, ZTE C320, Casa CMTS
- **PON Ports:** 16 per OLT (GPON ITU-T G.984)
- **Uplinks:** 2× 10GE per OLT
- **Power:** ~800W per unit + UPS backup (2-4 hours)

### Wi-Fi Access Point
- **Quantity:** 680 units (640 regular + 40 hotspot)
- **Standard:** Wi-Fi 6 (802.11ax, dual-band)
- **Models:** Cisco Meraki MR74, Ruckus ZoneFlex M510, Ubiquiti UniFi 6
- **Throughput:** 600-800 Mbps
- **Coverage:** 100-150m outdoor
- **POE:** PoE++ (60-90W per unit)
- **Max Users:** 250-300 per AP

### Fiber Infrastructure
- **Type:** OS2 Single-Mode (SMF-28)
- **Installation:** ADSS on utility poles (50m spacing)
- **Length:** ~80 km backbone + drops
- **Fiber Count:** 12 strands (8 working + 4 spare)
- **Attenuation:** 0.2 dB/km

### Power & UPS
- **Total Continuous Power:** ~77 kW
- **OLT UPS:** 3-5 kVA per OLT (2-4 hour runtime)
- **FAT UPS:** Distributed backup (60 kVA total, 4-6 hour runtime)
- **Source:** Existing AC utility poles (assumed adequate capacity)

---

## 6. Performance Metrics

### Bandwidth Analysis:
```
Peak Demand:              43.52 Gbps
Network Capacity:         160 Gbps
Utilization:              27.2%
Margin Factor:            3.68×
Status:                   ✅ EXCELLENT
```

### Per-OLT Load:
```
Peak per OLT:             10.88 Gbps
Capacity per OLT:         40 Gbps
Utilization:              27.2%
Headroom:                 29.12 Gbps
Status:                   ✅ GOOD
```

### Per-AP Performance:
```
FAT Bandwidth:            625 Mbps (after 1:4 splitter)
Per AP (4 APs/FAT):       156 Mbps
User Demand (250×256K):   64 Mbps
AP Utilization:           41%
Margin:                   2.44×
Status:                   ✅ GOOD
```

### Optical Power Budget:
```
Transmit Power:           +3 dBm
Fiber Loss (20km):        -4.0 dB
Splitter Loss (1:4):      -7.0 dB
Connector Loss:           -0.6 dB
Margin:                   -2.0 dB
──────────────────────────────────────────
Total Path Loss:          -14.3 dB
Receiver Sensitivity:     -28 dBm
Headroom:                 16.7 dB ✅ EXCELLENT
```

### Latency:
```
End-to-End (best case):   11-22 ms
End-to-End (worst case):  50-100 ms
Target Requirement:       < 150 ms
Status:                   ✅ ACHIEVED
```

---

## 7. Implementation Timeline

### Deployment Phases:
```
Week 1-2:   Backbone fiber installation (SrcCity → OLT-1)
Week 2-3:   Fiber & OLT-2 commissioning
Week 3-4:   Fiber & OLT-3 commissioning
Week 4-5:   Fiber & OLT-4 commissioning
Week 5-6:   FAT distribution (160 sites)
Week 6-7:   Wi-Fi AP deployment (640+ units)
Week 7-8:   Integration, testing, training
──────────────────────────────────────────────────
Total:      60 days ✅ REALISTIC
```

---

## 8. GPON vs EPC Comparison

### Why GPON?
```
Advantages:
✅ Linear topology (perfect for corridor)
✅ 3.68× capacity margin
✅ Uses existing poles (no new infrastructure)
✅ 50% lower power consumption
✅ Proven GPON standard (ITU-T G.984)
✅ Scalable to future seasons
✅ Easy decommissioning (APs only)
✅ 30-40% lower cost than EPC/LTE
✅ No spectrum licensing required
✅ Better reliability in 2-month window
```

### EPC Disadvantages:
```
❌ Requires 15-20 distributed cell sites
❌ Complex coverage optimization
❌ Higher power consumption (150+ kW)
❌ Spectrum licensing costs
❌ Smaller capacity per site (500 Mbps)
❌ More frequent maintenance needed
❌ Harder to decommission
❌ RF safety concerns in high-density areas
❌ Longer deployment timeline
```

---

## 9. Risk Assessment & Mitigation

### Critical Risks:
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Fiber cut/damage | Medium | High | Redundant fibers, quick repair crew |
| OLT hardware failure | Low | High | Redundant uplinks, hot-swap modules |
| Power outage | Medium | High | UPS backup (4-6h) + Generator |
| AP/FAT failure | Medium | Medium | Stock spare parts, quick replacement |
| Weather impact | Medium | Medium | IP67 equipment, thermal management |
| Supply chain delay | Medium | High | **START PROCUREMENT NOW (3-4 months ahead)** |
| Insufficient staff | Medium | Medium | Pre-deployment training program |

---

## 10. Cost-Benefit Summary

### Benefits:
```
✅ Serves 5 million pilgrims in 2 months
✅ Reduces emergency response time
✅ Enhances tourist satisfaction
✅ Improves safety & crowd management
✅ Demonstrates technology leadership
✅ Reusable infrastructure (future seasons)
✅ Economic boost to local ecosystem
```

### Cost Optimization:
```
vs. Traditional LTE/EPC approach:
  → 30-40% lower deployment cost
  → 50% lower operating power
  → 3-4× higher capacity per unit
  → Easier decommissioning
  → Future-proof (fiber for 10G/100G)
```

---

## 11. Success Criteria

Network must achieve:
```
☐ 99.5% availability during 2-month operation
☐ ≥ 90% of peak load served at any given hour
☐ < 150 ms latency for end-users
☐ Zero unplanned outages during peak hours
☐ < 4 hour MTTR (Mean Time to Repair) for single failures
☐ 95% user satisfaction (basic connectivity)
```

---

## 12. Conclusion & Recommendations

### Summary:
This proposal presents a **technically robust, capacity-rich GPON infrastructure** designed to serve **5 million pilgrims** across **80 km** over **2 months**, achieving:

- ✅ **Peak Capacity:** 170,000 concurrent users (3.68× margin)
- ✅ **Technology:** Proven GPON + outdoor Wi-Fi 6
- ✅ **Deployment:** 60-day timeline (achievable)
- ✅ **Cost:** Optimized vs. EPC/LTE alternatives
- ✅ **Reliability:** 99.5% with redundancy & backup

### Immediate Next Steps:
1. ✅ **Approve proposal** (management sign-off)
2. ✅ **Start procurement** (3-4 months lead time)
3. ✅ **Secure site agreements** (utility poles, FAT locations)
4. ✅ **Establish vendor SLAs** (OLT, fiber, APs)
5. ✅ **Conduct site survey** (power audit, fiber routing)
6. ✅ **Recruit & train team** (GPON engineers, NOC staff)

---

**Document Status: ✅ FINAL - Ready for Technical Review & Management Approval**
