# 319MB Power & Connectivity Specification

## Design Goals
- 24V system (optimal for RV loads, DC appliance compatibility)
- Off-grid capable with generator backup
- Remove factory ATS — let Quattro-II handle shore/gen switching
- Always-on connectivity for remote work

---

## Power System

### Inverter/Charger

| Item | Model | Price |
|------|-------|-------|
| **Victron Quattro-II** | 24/3000/70-2x120 | $1,308 |

**Why Quattro-II over MultiPlus-II:**
- Dual AC inputs: Shore → AC-IN-1, Generator → AC-IN-2
- Eliminates factory ATS (known issue: Tefe had intermittent disconnects with external ATS + generator)
- Clean, programmable switching with adjustable acceptance thresholds
- Handles generator waveform quirks better than cheap RV transfer switches
- $200 premium worth it for proven reliability

**Installation note:** Remove existing transfer switch, wire shore and generator directly to Quattro-II inputs.

### Battery Bank

| Item | Specs | Qty | Unit Price | Total |
|------|-------|-----|------------|-------|
| EG4 LifePower4 V2 | 24V 200Ah LiFePO4, Server Rack | 2 | $1,199 | $2,398 |

**Total capacity:** 400Ah @ 24V = 9.6kWh usable

### Monitoring/Control

| Item | Price | Notes |
|------|-------|-------|
| Victron Cerbo GX | ~$350 | System monitor, VRM remote access |
| Victron GX Touch 50 | ~$200 | 5" touchscreen display |

---

## Connectivity

### Router

| Item | Price | Notes |
|------|-------|-------|
| Peplink MAX BR1 Pro 5G | ~$1,100-1,200 | Dual SIM, 5G, SpeedFusion failover |

**Why Peplink:**
- Manages multiple WAN sources (Starlink + LTE)
- Automatic failover when Starlink drops
- SpeedFusion bonding if needed
- Remote management via InControl2
- Proper network segmentation/firewall

### Primary WAN: Starlink

| Item | Price | Notes |
|------|-------|-------|
| Starlink Mini | ~$399 hardware | Lower power draw (~40-60W) |
| Starlink Mobile Regional | $50/mo | Unlimited, mobile use in region |

**Setup:** Starlink ethernet → Peplink WAN port (primary)

**Why Starlink primary:**
- Reliable in remote/rural where cell fails
- Unlimited data, no throttling
- Lower ongoing cost than premium LTE plans

### Backup WAN: Prepaid LTE

| Option | Cost | Notes |
|--------|------|-------|
| Visible | $25-30/mo | Verizon network, cheap |
| US Mobile | $25-45/mo | Pick Verizon or T-Mobile |
| T-Mobile Prepaid | $50-60/mo | Unlimited |
| AT&T Prepaid | $50-65/mo | Best rural coverage |

**Setup:** Prepaid SIM → Peplink SIM slot (failover)

**Strategy:** Starlink handles 90%+ of connectivity. Peplink auto-fails to LTE when Starlink drops (tree cover, weather, outages).

**Monthly cost:**
| Item | Monthly |
|------|--------|
| Starlink Mobile Regional | $50 |
| Prepaid LTE (Visible) | $25-30 |
| **Total** | **$75-80** |

---

## Cost Summary

### Phase 1 — Core System

| Component | Cost |
|-----------|------|
| Victron Quattro-II 3kVA | $1,308 |
| 2x EG4 200Ah LiFePO4 | $2,398 |
| Victron Cerbo GX | $350 |
| Victron GX Touch 50 | $200 |
| Peplink MAX BR1 Pro 5G | $1,150 |
| Starlink Mini | $399 |
| Cables, bus bars, fuses, breakers | $400 |
| **Phase 1 Total** | **~$6,205** |

### Phase 2 — Future Additions

| Item | Est. Cost | Notes |
|------|-----------|-------|
| Roof solar (400-600W) | $400-800 | 319MB has good roof space |
| Victron SmartSolar MPPT 100/30 | $200-250 | Sized for ~400W panel array |
| 24V DC AC unit | $1,500-2,500 | Off-grid climate control |
| 3rd EG4 battery | $1,199 | Expand to 14.4kWh |
| External antennas (Peplink) | $100-200 | Roof-mount for better signal |

---

## Open Questions

- [ ] Battery mounting location in 319MB? (basement storage, interior cabinet?)
- [ ] Inverter mounting location? (typically near battery)
- [ ] Existing converter/charger — bypass or remove?
- [ ] Shore inlet amp rating? (30A vs 50A)
- [ ] Generator output rating?
- [ ] Starlink mounting location? (roof vs portable tripod)
- [ ] Data plan: pooled across both RVs or separate?

---

## Comparison to Tefe System

| Spec | Tefe (22HE) | 319MB (Planned) |
|------|-------------|-----------------|
| Inverter | Quattro-II 3kVA | Quattro-II 3kVA |
| Battery | 2x EG4 200Ah | 2x EG4 200Ah |
| Capacity | 9.6kWh | 9.6kWh |
| Monitor | Cerbo GX | Cerbo GX + Touch 50 |
| Solar | None | Phase 2 |
| DC AC | Yes (24V 10k BTU) | Phase 2 |
| Connectivity | ? | Peplink → Starlink + LTE failover |
| ATS | Factory (problematic) | Removed — Quattro handles |

---

*Created: January 2026*
