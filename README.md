<img width="1782" height="3366" alt="image" src="https://github.com/user-attachments/assets/1e7bf7e4-0597-4871-8e71-5721b6e299ac" /># ElectricalDistributionSim
A complete design and implementation guide to simulate an electrical distribution network in CODESYS: an 11 kV incoming substation, step-down transformer to 440 V (three-phase commercial) and 240 V (single-phase residential) feeders, breakers, loads, protection logic and HMI/visualization. For education, testing and validation of automation logic.


[11kV Source] --(HV CB)--> [Transformer 11kV/0.44kV] --> [LV Bus]
|--> Feeder A (Commercial, 440V 3ph via CB)
|--> Feeder B (Residential, 240V single-phase via CB + single-phase transformer/droppers)


| **Test** | **Action** | **Expected Behaviour** | **Variable to Monitor** |
|-----------|-------------|------------------------|--------------------------|
| Normal operation | Close HV CB and both LV feeders | LV voltage ~440 V; loads consume power |  |
| Overload trip | Increase `Load_Commercial.P_kW` until `Prot_Commercial.TripReq` = TRUE | `CB_Commercial` trips (`Tripped = TRUE`) |  |
| Transformer tap change | Adjust `Trafo.TapPos` between −10 … +10 | LV voltage changes ±5 % |  |
| Power failure | Open HV CB | LV bus voltage → 0, all loads off |  |
| Auto-reclose logic | Implement later in `FB_Breaker` | CB recloses after time delay |  |
| Normal steady-state | Ensure HV breaker (`CB_HV`) closed. Set transformer tap to nominal (`TapPos = 0`). Keep loads at normal (Commercial = 100 kW, Residential = 50 kW). | System stable. No shedding. All feeders ON. | `V_lv ≈ 440 V`; `I_lv` below thresholds; `Req_Shed_* = FALSE`; `Is_Shedding = FALSE` |
| Undervoltage shed – Stage 1 (Residential) | Gradually lower HV input or transformer tap so LV bus < 410 V for > 1 s. | After ~1 s, `FB_LoadShedding` declares UNDERVOLTAGE. Residential feeder opens (`Req_Shed_Residential = TRUE`). Commercial feeder remains ON. | `Active_TripReason = 'UNDERVOLTAGE'`; Residential breaker status = OPEN |
| Undervoltage shed – Stage 2 (Commercial) | Further reduce HV so even after residential shed, `V_lv` remains < 410 V for > 1 s. | Commercial feeder now sheds (`Req_Shed_Commercial = TRUE`). Both feeders OFF. LV bus current drops near zero. | `CB_Commercial.Closed = FALSE`; `Is_Shedding = TRUE`; total load current near zero |
| Undervoltage recovery / restore | Return HV voltage or transformer tap so LV bus ≥ 425 V and stable for > 10 s. | After `RestoreDelay` (10 s) and each feeder’s `MinShedTime` (30 s) expires, residential feeder auto-restores first, then commercial. | `Req_Shed_Residential` and `Req_Shed_Commercial` turn FALSE sequentially; breakers auto-close |
| Overload shed – Stage 1 (Residential) | Increase load setpoints: e.g., `Load_Commercial.P_kW = 500`, `Load_Residential.P_kW = 300` so transformer current > 800 A for > 1 s. | FB detects OVERLOAD → sheds residential feeder first. LV current drops below 800 A. | `Active_TripReason = 'OVERLOAD'`; `Req_Shed_Residential = TRUE`; Residential breaker opens |
| Overload persists – Stage 2 (Commercial) | Keep current > 800 A even after residential shed (e.g., raise commercial load). | After 1 s more, commercial feeder also sheds. | Both `Req_Shed_* = TRUE`; `I_lv` drops sharply |
| Overload recovery / restore | Reduce load or raise transformer capacity so `I_lv ≤ 700 A` for > 10 s. | After `RestoreDelay` and `MinShedTime`, both feeders auto-restore sequentially. | `Req_Shed_* = FALSE`; breakers reclose |
| Minimum shed time enforcement | Trigger undervoltage or overload to shed a feeder, then quickly restore voltage (e.g., within 5 s). | Even though voltage restored, feeder remains shed until `MinShedTime` (30 s) expires — no premature re-close. | `Req_Shed_Residential = TRUE` remains for 30 s; then auto-restore |
| Hysteresis check | Oscillate voltage around thresholds (410–425 V). | No chattering or repeated shed/restore. FB maintains stable state due to hysteresis. | `Req_Shed_*` and breaker states stay stable |
| Manual override during auto-shed | From HMI, set `AutoEnable = FALSE` (if implemented) or manually close breaker during active shed. | Manual close overrides automatic logic only while auto disabled. When `AutoEnable` re-enabled, FB logic resumes control. | Manual command holds; when auto re-enabled, FB reasserts proper shed state |
| Simultaneous undervoltage + overload | Combine both conditions (e.g., drop voltage and raise load). | FB detects one active reason (whichever occurs first). Both feeders may shed depending on persistence. | `Active_TripReason` shows dominant cause; feeders open as per priority |
| Reset and re-init | Stop PLC, then perform *Online → Reset Warm*. | System re-starts with feeders closed (no retained shed state unless RETAIN used). | `Req_Shed_* = FALSE`; breakers re-close |
