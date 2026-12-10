---
layout: default
title: "D-SENG Smart Fan Monitoring System — Product Catalog"
---

# D-SENG Smart Fan Monitoring System — Product Catalog

![Digital twin – 3D fan model](../../assets/images/ui/twin-3d-hero.jpg)

**Every fan should reach its design life.**

D-SENG TECHNOLOGY CO., LTD. presents the **D-SENG Smart Fan Monitoring System**, an **AI early-warning system** built by a **fan manufacturer's own team**. Difficult fan problems almost always end up back at the manufacturer. When the manufacturer's AI system detects problems early, certified OEM technicians diagnose them accurately and the OEM team maintains the fan to factory standards, materials and quality match the factory condition — and fans last longer and use less energy.

### **Why D-SENG**

D-SENG was founded with investment from a team of major semiconductor supply-chain companies. With many years in the semiconductor and optoelectronics industries, it combines **facility engineering, equipment sales, materials sales, maintenance and AI monitoring**. As a fan manufacturer, D-SENG keeps a complete stock of spare parts and provides semiconductor fabs with full after-sales service and emergency repair.

#### Maximizing Equipment Life

Fans installed in semiconductor fabs often fall short of their design life (eight years). The bearing is rarely the problem; what matters is whether installation, lubrication, cleaning and maintenance after handover follow OEM standards:

| **Condition** | **How long the same blower bearing lasts** |
|---|---|
| Design life | 8 years |
| Standards not followed (poor grease, poor installation) | 6 months to 3 years — less than half the design life |
| Used per SKF guidelines (installation, lubrication, cleanliness) | Half of all bearings reach about 23 years |

Used correctly, 90% of bearings last at least 40,000 hours (rated life L10, about 5 years of 24/7 operation); half of them last five times as long, about 23 years (L50). Source: Aerovent.

#### Getting Every Step Right, Starting from OEM Design Data

According to Mobius Institute's Asset Reliability Transformation (ART), reliability depends on completing every step to standard, so that failures can be predicted, prevented and learned from:

**Design** (selection does not match operating conditions) → **Purchasing** (parts not to OEM spec) → **Installation** (alignment, belt tension) → **Operation** (outside design conditions) → **Lubrication** (wrong grease, quantity or interval) → **Maintenance** (not to standard) → **Repair** (not accepted to standard) → **Learning**: find the cause of every failure and feed it back into every step.

| **Parts data** | **Fan manufacturer** | **Typical system integrator** |
|---|---|---|
| Motor model | Factory record | Read the nameplate on site |
| Motor bearings | Factory bill of materials | Disassembly required |
| Coupling | Factory bill of materials | Shutdown required |
| Fan bearings | Factory bill of materials | Disassembly required |
| Blade count | Design drawings | Shutdown and opening required |
| Fan records, spare-parts stock | Complete OEM system | None |

Missing one item means a component cannot be identified.

#### Bringing Fans Back to the Design Sweet Spot

When the operating point leaves the sweet spot (BEP), efficiency drops and vibration rises. Common causes according to the OEM supply and exhaust fan maintenance manual:

| **Cause of drift** | **What the maintenance manual says** |
|---|---|
| Impeller fouling (crystallization) | Deposits on the impeller increase load and reduce efficiency |
| Belt too tight | Listed as a cause of motor overcurrent |
| Belt too loose | Slipping, listed as a cause of insufficient air flow |
| Lubricant | Wrong grease, too much or too little |
| Load | Too high or too low wastes energy and shortens life |

Cleaning the impeller and adjusting belt tension by the standard procedure brings the fan back to its sweet spot: highest efficiency, lowest energy use and lowest vibration.

### **Four Steps from Detection to Repair**

1. **OEM data**: Parts data and fan records
1. **Sensors + system diagnosis**: 6,400 Hz tri-axial Wi-Fi sensors, diagnosed on the server against OEM data
1. **Certified analyst verification**: A Mobius Institute certified vibration analyst confirms on site
1. **OEM team repair**: To OEM standards with OEM parts

Repair records flow back into the OEM data, so the next diagnosis is more accurate. Skip a step and equipment may fail early: without OEM records the part numbers cannot be found, without high-frequency sensors problems are found too late, without analyst verification misdiagnosis is likely, and fans not repaired to procedure soon fail again.

### **System Features**

✅ **OEM Equipment Records**: Every fan goes online with its factory production record, parts list and maintenance history from the manufacturer's ERP; spectra automatically mark defect frequencies from the OEM parts data (bearing models, pulleys, blade count).

✅ **High-Frequency Sensing for Early Detection**: The Agen Orlando 622 Wi-Fi sensor uploads full 10–6,400 Hz spectra, waveforms and envelope every time. Bearing damage becomes visible at stage 2 (about 1–2 months before failure) — enough time to order parts.

✅ **AI Prediction**: Health score, trend slope, remaining useful life (RUL), probabilities for 16 fault types and a 6-month failure probability matrix help schedule maintenance in advance.

✅ **Expert Diagnosis**: 16 fault rules evaluated per ISO 10816-3 / VDI 3834; every anomaly links to the expert knowledge base with identification, causes, consequences and repair methods.

✅ **Virtual Plant (Digital Twin)**: A 3D plant shows each fan's operating state, airflow and measuring points in real time; click a fan to open its monitoring panel.

✅ **Digital Dashboard**: Maintenance overview, health levels (Level 1–4), fleet vibration heat map and multi-channel trends — the whole fleet on one page.

✅ **Complete Maintenance Records**: Work orders, maintenance records, service teams and schedules. All records feed back into the OEM data so the next diagnosis is more accurate.

✅ **OEM Performance Curves**: Factory static-pressure and shaft-power curves alongside the design point and current operating point show whether a fan has drifted from its sweet spot.

✅ **Four-Level Alerts & Diagnosis Reports**: Alerts graded per ISO 10816-3 are pushed to **LINE groups** and **Email**, and monthly diagnosis reports are generated automatically.

### **System Architecture**

![System architecture](../../assets/images/ui/system-architecture-en.svg)

- **Sensors**: 3 Agen Orlando 622 tri-axial vibration + temperature sensors per fan (fan non-drive end, fan drive end, motor), measured in VAH orientation
- **Access points (AP)**: Wi-Fi 2.4 GHz, coverage radius about 37 m each, linked to the root node by wireless bridge
- **D-SENG server**: The root node is cabled directly to the server and **bypasses the plant network**; data is diagnosed on site
- **Interfaces**: The server outputs **OPC UA** to the plant SCADA and pushes alerts to LINE and Email

The number of access points is planned to the site size; coverage and paths are confirmed by on-site signal measurement.

### **Sensor Specifications: Agen Orlando 622**

![Agen Orlando 622](../../assets/images/proposal/sensor-agen-orlando-622.png)

| **Item** | **Specification** |
|---|---|
| Model | Agen Orlando 622 |
| Measurement | Tri-axial vibration (acceleration, velocity) + temperature |
| Sensing element | MEMS |
| Frequency range | 10–6,400 Hz |
| Sampling rate | 12,800 Hz |
| Waveform | 8,192 points per axis, approx. 0.63 s |
| Spectral resolution | Approx. 1.6 Hz (4,013 lines acceleration spectrum) |
| Update interval | Every 30 min or 1 h, uploaded right after measurement |
| Data per upload | Approx. 167 KB per sensor |
| Wireless | Wi-Fi 2.4 GHz, 150 m line of sight |
| Transmission module | 1 : 120 |
| Data output | OPC UA |
| Battery life | Approx. 1–1.5 years |
| Ingress protection | IP67 |
| Operating temperature | −40 to 85 °C |
| Certifications | CE, RCM, EMC 61326 |

Each upload contains 3 waveforms and 6 spectra, giving the server the full spectrum and envelope needed to identify which bearing component is damaged:

| **Item** | **Axis** | **Band / points** |
|---|---|---|
| Temperature | — | Surface temperature, one value per upload |
| Acceleration RMS | Z | 10–6,400 Hz |
| Velocity RMS | X, Y, Z | 10–1,000 Hz |
| Acceleration waveform | X, Y, Z | 8,192 points |
| Acceleration spectrum | Z | 10–6,400 Hz, 4,013 lines |
| Velocity spectrum | X, Y, Z | 10–5,000 Hz, 3,133 lines |
| Velocity spectrum (low frequency) | Z | 1–600 Hz, 3,009 lines |
| Acceleration envelope spectrum | Z | Filtered 1,000–6,400 Hz |
| Battery level | — | Reported once a day |

Transmission range and battery life vary with site conditions and upload frequency; actual values are confirmed on site.

### **Why Measure up to 6,400 Hz**

#### Bearing Damage Is Visible at Stage 2

![Natural wear of the bearing outer race](../../assets/images/proposal/bearing-outer-race-wear.jpg)

| **Stage** | **Time to failure (approx.)** | **What can be seen** |
|---|---|---|
| Stage 1 | 3–6 months | — |
| Stage 2 | 1–2 months | Small contact impacts produce high-frequency energy; the 6,400 Hz sensor picks up the signal |
| Stage 3 | 1 day to 1 month | Damage spreads; systems that only watch overall values see a clear rise only late in stage 3 |
| Stage 4 | 1–24 hours | Failure |

Stage durations are D-SENG estimates based on the remaining-life ratios per stage from Machinery Lubrication (Noria), converted with L10 = 40,000 hours of continuous operation. Bearings take 60–90 days by air freight, so critical fans that need parts ordered early benefit from detection at stage 2.

#### Case A: 80–96% of Vibration Energy Above 1 kHz

Test unit OC1605-0223 has natural wear on the outer race of the impeller-side bearing. The same data set was compared with and without content above 1 kHz:

![Case A acceleration spectrum up to 6.4 kHz](../../assets/images/proposal/case-a-acceleration-spectrum.jpg)

| **Item** | **Up to 1 kHz only** | **Up to 6.4 kHz + envelope** |
|---|---|---|
| Visible outer-race harmonics (x / y / z) | 2 / 1 / 2 (3 measurable) | 12 / 10 / 13 (15 measurable) |
| Envelope spectrum | None (envelope needs the band above 1 kHz) | x-axis 1st order 5.7× the baseline |
| Acceleration energy above 1 kHz | Not visible (80–96% of the total) | Visible |
| Probability of confirming outer-race damage | About 10% | Over 90% |

Outer-race damage (BPFO) leaves a signal across a whole series of harmonics, like a fingerprint. Up to 1 kHz only the first 3 orders remain, and a 2% speed error can confuse the bearing (266 Hz, 8.18× speed) with looseness (260 Hz, 8× speed). Up to 6,400 Hz, 13 of the first 15 orders are visible and speed and bearing are confirmed together. The 1st outer-race order is only 0.1–0.8% of the velocity energy below 1 kHz, so a velocity-RMS threshold would not trigger. Data: 2026-11-23, 29 measurement rounds.

### **Reference Project: TSMC Advanced Packaging Fab 3**

The rooftop fan system has 7 fans (GEX-01 to GEX-07), each with one Agen Orlando 622 sensor at the fan non-drive end, fan drive end and motor. Below are the OEM specifications stored in the system (Equipment Records › Specifications):

![Equipment specifications](../../assets/images/ui/fan-panel-spec.jpg)

| **Item** | **Specification** |
|---|---|
| Model | SAF-A-49, turbo type, direct coupling |
| Motor | 125 HP, 3φ, 6P, 60 Hz, 380 V |
| Air flow | 1,333 CMM (80,000 CMH) |
| Static pressure | 2,500 Pa (255 mmAq) |
| Impeller speed | 1,190 rpm |
| Fan efficiency | 80.8 % |
| Impeller | Airfoil, 12 blades, Ø 1,345 mm, SS400 |
| Bearings | SKF 22220EK × 2, housing SN520, grease + air cooled |
| Coupling | Steel flexible 1100T10 |
| Factory vibration | ≤ 1.8 mm/s (0-peak), balance grade G1 |
| Coating | C5I heavy-corrosion specification, 300 μm |
| Total weight | 3,350 kg |

### **Software Features**

#### **Map Mode**

All sites are shown on Google Maps, 3D satellite or Tencent Maps; pin colors indicate site status (anomaly / offline device / all normal). Select a site to see each fan's peak vibration and trend.

![Map mode](../../assets/images/ui/map-plant.jpg)

#### **Virtual Plant (Digital Twin)**

A 3D model of the rooftop fan system: particle flow shows air direction, speed and pressure, and each fan shows its VFD frequency, health score and vibration per measuring point. Zoom, rotate, walk through, or switch between solid and transparent views.

![Virtual plant](../../assets/images/ui/twin-3d-overview.jpg)

![Virtual plant close-up](../../assets/images/ui/twin-3d-closeup.jpg)

Three more views are available at the bottom right:

- **Walk**: Patrol the roof as an engineer, in first or third person. The inspection list on the left shows the fans due for inspection and their distance; follow the light beam and stand next to a fan to mark it inspected automatically. A sound level meter shows the dB value at your position, and with headphones you can hear where a sound comes from.

![Walk mode](../../assets/images/ui/twin-walk.jpg)

- **Acoustic map**: A sound cloud shows how far and how loud fan noise travels, up to 60 m beyond the building, with an adjustable boundary limit line (60 dB(A) by default). Click any point to see its noise level and the main contributing fan. Further tabs cover auscultation, complaint playback and unknown sources. dB values are estimates (microphones are not sound-pressure calibrated).

![Acoustic map](../../assets/images/ui/twin-acoustic.jpg)

- **Start tour**: Nine steps walk through the core functions: plant overview → camera flies to one fan → a simulated bearing fault is injected → expert diagnosis pinpoints the part → one-click work order → management KPIs → maintenance history → 12-month maintenance cost curve.

![Guided tour](../../assets/images/ui/twin-tour.jpg)

Click a fan to open its monitoring panel. The V/A/H directions of the three measuring points are marked on the 3D model, and spectra mark motor shaft, fan-side bearing, motor-side bearing, blade-pass and line frequencies from the OEM parts data.

![Monitoring panel](../../assets/images/ui/fan-panel-spectrum.jpg)

#### **Digital Dashboard**

The equipment board groups the fleet by ISO 10816-3 from Level 1 (stop immediately) to Level 4, lists the most likely faults by a vote of AI, audio and expert analysis, and opens a work order in one click.

![Equipment board](../../assets/images/ui/dash-devices.jpg)

Trends show a fleet overview, a fleet vibration heat map and multi-channel trends per fan; click a fan to change focus.

![Trends](../../assets/images/ui/dash-trends.jpg)

#### **Expert Diagnosis**

The expert system evaluates 16 fault rules (ISO 10816-3 / VDI 3834) for every fan, listing triggered rules, inspection methods and recommendations, and recording rule hits over time.

![Expert system](../../assets/images/ui/expert-system.jpg)

#### **Fault Knowledge Base**

Every anomaly opens the expert knowledge base: how to identify it, possible causes, consequences if left untreated, manual inspection, repair method and maintenance advice.

![Fault knowledge base](../../assets/images/ui/knowledge-base.jpg)

#### **AI Prediction**

A linear + residual model estimates health score, trend slope and remaining useful life (RUL); vibration, audio and rule fusion produce probabilities for 16 fault types and a 6-month failure probability matrix.

![AI prediction](../../assets/images/ui/ai-prediction.jpg)

#### **OEM Equipment Records**

Fan records come straight from the manufacturer's ERP: OC code, model, motor, production progress (painting, machining, assembly, factory test, stock, shipment), health status, latest repair and record count.

![OEM equipment records](../../assets/images/ui/equipment-record-detail.jpg)

#### **Complete Maintenance Records**

Work orders are managed by priority (Level 1 urgent, Level 2 scheduled, Level 3 planned) and move to maintenance records when completed; separate tabs cover service teams and work schedules.

![Maintenance](../../assets/images/ui/maintenance-workorders.jpg)

#### **OEM Performance Curves**

The factory static-pressure and shaft-power curves with the design point and current operating points show whether a fan has drifted from its designed sweet spot.

![OEM performance curve](../../assets/images/ui/performance-curve.jpg)

#### **Four-Level Alerts & Diagnosis Reports**

The more severe the warning, the more often data is reported and the higher the notification level. The following is an example; actual alarm values are set per fan model and vibration standard:

| **Level** | **Vibration RMS** | **or bearing temp.** | **Reporting** | **Notified** | **Recommended action** |
|---|---|---|---|---|---|
| Level 1 Emergency | ≥ 8.9 mm/s | ≥ 95 °C | Every 10 min | + Director / deputy director | Stop immediately; OEM technician on site repairs to the OEM standard work procedure |
| Level 2 Danger | ≥ 7.1 mm/s | ≥ 85 °C | Every 20 min | + Department manager | Spare parts ready, scheduled shutdown, replace bearing to the OEM standard work procedure |
| Level 3 Warning | ≥ 4.5 mm/s | ≥ 75 °C | Every 30 min | + Section supervisor | Site inspection, re-lubrication, schedule service |
| Level 4 Watch | ≥ 2.3 mm/s | ≥ 65 °C | Every 40 min | LINE push + facility duty engineer | Track trend; check lubricator and lubrication on rounds |
| Normal | < 2.3 mm/s | < 65 °C | Every 60 min | System log, trend tracking | Continue monitoring |

Diagnosis works in three layers: **system diagnosis** (expert rules and machine learning cross-check each other; either vibration or temperature reaching a limit escalates the level), **OEM online review** (OEM vibration analysts review spectra remotely) and **on-site precision measurement** (OEM staff confirm with a VibXpert II on site). Alerts go to **LINE groups** and **Email**. Each month the system compiles monitored devices, operating hours, alarms, velocity RMS trends, AI health prediction and expert recommendations into a printable diagnosis report.

![LINE notification group](../../assets/images/ui/line-notify.png){: width="320"}

Example LINE alert: each message lists the alert level, equipment, site, serial number, time, V/A/H vibration and temperature at the fan side S1 and motor side S2, and the evaluation criteria.

![Diagnosis report](../../assets/images/ui/report-overview.jpg)

### **OEM Service**

#### Mobius-Certified Vibration Analysts On Site

D-SENG has 3 Mobius Institute certified technicians: 1 Mobius authorized instructor (Vibration Analysis I–III, ARP A/L) and 2 Vibration Analysis CAT II (ISO 18436-2). After a system alert, a technician re-measures the same point with a handheld VIBXPERT II, confirms the component and location (outer race, inner race, rolling elements…) and rules out false alarms before handing over to the repair team.

#### Precision Fans Need Consistent OEM-Specified Grease

It is common for one bearing to receive several brands of grease — at delivery, customer top-ups, contractor maintenance and later top-ups. Mixed greases thin out and leak or harden and cake, and lubrication fails. D-SENG uses OEM-specified grease from delivery through every service. Per the OEM maintenance manual, grease-lubricated bearings are topped up monthly during operation, and old grease is removed during the annual shutdown, followed by re-testing and acceptance to the OEM's environment, tool, procedure and inspection requirements. Not too much, not too little, and never mixed.

#### OEM Repair Teams On Site

8 OEM service technicians — 4 in the north (Taoyuan) and 4 in the south (Kaohsiung); the southern team lead has 30 years of experience. Emergency response within 2–4 hours. Repair records flow back into the OEM data, so the next diagnosis is more accurate.

### **Future Extensions**

The same sensing, diagnosis and OEM service will extend from fans to other fab facility systems: MAU (make-up air units), PCW (process cooling water), and rotating equipment such as pumps and air compressors.

### **Installation & Maintenance Overview**

- 3 sensors per fan at the fan non-drive end, fan drive end and motor, installed per the **VAH orientation** standard
- Battery-powered sensors, no wiring; battery life about 1–1.5 years
- Access point (AP) positions planned per site, linked to the root node by wireless bridge
- The root node is cabled directly to the D-SENG server, bypassing the plant network; the server connects to SCADA via OPC UA
- Actual coverage and paths are confirmed by on-site signal measurement

### **Contact Information**

📞 D-SENG Technical Support: 03-5550718

📠 Fax: 03-5550918

📍 Address: 3F., No. 68, Ln. 269, Sec. 1, Huanbei Rd., Zhubei City, Hsinchu County 302, Taiwan

🌐 Official Website: [https://d-seng.com.tw](https://d-seng.com.tw/){:target="_blank" rel="noopener noreferrer"}

📩 Email: service@d-seng.com.tw

**Copyright Notice**

© <span class="js-year">{{ site.time | date: '%Y' }}</span> D-SENG TECHNOLOGY CO., LTD. All rights reserved. Unauthorized reproduction or redistribution is prohibited.
