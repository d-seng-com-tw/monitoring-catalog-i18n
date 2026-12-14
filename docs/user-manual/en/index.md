---
layout: default
title: "D-SENG Smart Fan Monitoring System — User Manual"
---

# D-SENG Smart Fan Monitoring System — User Manual

## Cover

![D-SENG Smart Fan Monitoring System User Manual](../../assets/images/manual-cover.jpg)

### **Table of Contents** {#toc}

1. [Introduction](#intro)
1. [Safety Instructions](#safety)
1. [Product Overview](#overview)
1. [Installation Guide](#installation)
1. [Software Operation Guide](#software-guide)
1. [Software Troubleshooting](#troubleshooting)
1. [Technical Support & Contact Information](#support)

### 1. Introduction {#intro}

Welcome to the **D-SENG Smart Fan Monitoring System**. Built by a fan manufacturer's own team, its goal is that **every fan reaches its design life**. It starts from the **OEM design data** of every fan (bearing models, pulleys, blade count, factory performance curves) and combines high-frequency tri-axial vibration sensors, on-site server diagnostics, verification by Mobius-certified vibration analysts and an OEM repair team — from early detection and accurate diagnosis to repairs done to factory standards — so that every fan keeps running at its best operating point.

The system consists of **hardware** and a **software platform**. On the hardware side, each fan carries 3 **D-SENG accelerometers** (wireless Wi-Fi tri-axial vibration + temperature sensors) that upload full 10–6,400 Hz spectra, waveforms and envelope each time. The sensors connect through UniFi Wi-Fi access points, a PoE switch and a gateway to an on-site **PC Station server**; the whole network bypasses the plant network, and the server can connect to the plant SCADA via OPC UA.

The software platform provides **Map Mode**, **Virtual Plant (Digital Twin)**, **Digital Dashboard**, **Expert Diagnosis**, **Fault Knowledge Base**, **AI Prediction**, **OEM Equipment Records**, **Complete Maintenance Records** and **OEM Performance Curves**. Anomalies are graded in four levels per **ISO 10816-3** and pushed to **LINE groups** and **Email**, and a diagnosis report is generated every month.

The interface is available in Traditional Chinese, Simplified Chinese, English and German and runs in the browser on computers, tablets and phones.

## 2. **Safety Instructions** {#safety}

To ensure safe and effective operation of the D-SENG Smart Fan Monitoring System, please read the following safety instructions carefully. The system involves rotating machinery, high-voltage equipment and data transmission; follow the relevant procedures to prevent accidents or equipment damage.

---

#### 2.1 Power Supply & Installation Safety

- **Independent power supply**: Supply the PC Station, switch and gateway from an independent 110V/220V source that complies with local electrical safety regulations; the access points are powered by the PoE switch.
- **High-voltage wiring warning**: Connections to motor high-voltage supplies (380V/440V) must be made by a licensed electrician. Never wire or service live equipment.
- **Grounding**: All equipment must be properly grounded to prevent static interference and electric shock.
- **Rotating machinery**: Before installing or removing sensors, make sure the fan is stopped and locked out / tagged out (LOTO); keep clear of rotating couplings, belts and impellers.

---

### 2.2 Equipment Operation Safety

- **Water and dust protection**: Sensors are rated IP67. Do not damage the seals during installation to keep moisture and dust out.
- **Hazardous areas**: The D-SENG accelerometer is not Ex-certified and must not be installed in hazardous areas.
- **Operating temperature**: The sensor operates from −40 to 85 °C; do not mount it on parts that exceed this range.

---

### 2.3 Communication & Data Security

- **Separate network**: Sensors, access points, switch, gateway and PC Station form a separate network segment that bypasses the plant network, managed centrally by the UCG-Ultra.
- **Hidden SSID**: The dedicated sensor SSID does not broadcast, reducing discovery by unauthorized devices.
- **MAC whitelist**: Only pre-registered sensor and device MAC addresses may connect.
- **Encryption**: Wi-Fi must use WPA2-PSK (AES) or WPA3; weak protocols such as WEP and WPA-TKIP are not allowed.
- **Account management**: Do not share accounts. When staff change, disable their accounts and reset passwords (User menu › Reset password).
- **Firmware updates**: Obtain update files only through official channels.

---

### 2.4 Maintenance & Inspection Notes

- **Power off before service**: Always switch off and fully isolate the power before any maintenance or inspection.
- **No unauthorized modifications**: Do not modify hardware or software; this may cause faults or safety hazards and may affect the warranty.
- **Regular checks**: Regularly check sensor mounting and battery level (sensors report battery level once a day; battery life about 1–1.5 years).

---

### 2.5 Emergency Procedures

- **Equipment anomaly**: When the system detects an anomaly (e.g. vibration above limits, temperature anomaly, sensor offline), it sends an alert to the designated LINE group or email address. Inspect or shut down as recommended.
- **Level 1 — stop immediately**: Fans listed as Level 1 on the equipment board must not be operated; arrange a shutdown immediately and have an OEM technician repair them to the OEM standard work procedure.
- **Fire or electric shock**: If equipment smokes, overheats or smells burnt, cut the power immediately and leave the area. Do not attempt repairs yourself; contact qualified maintenance personnel.

---

### 2.6 Additional Notes

- **Training**: Only trained operators may use the system to avoid risks from unauthorized operation.
- **Environment & recycling**: Dispose of scrapped equipment and batteries according to local environmental regulations.

---

Please observe these safety instructions to ensure safe operation and stable equipment performance. For questions, contact D-SENG customer service or technical support.

## 3. Product Overview {#overview}

### 3.1 System Architecture

![System architecture](../../assets/images/ui/system-architecture-en.svg)

Data travels from the D-SENG accelerometers over Wi-Fi to the UniFi U7 Outdoor access points, then through the USW-Ultra-210W PoE switch and the UCG-Ultra gateway to the on-site PC Station. The PC Station diagnoses on site and sends results to the platform, LINE / Email and the plant SCADA (OPC UA).

Inspection and repair follow four steps: **OEM data** (parts data, fan records) → **sensors + system diagnosis** → **certified analyst verification** (Mobius Institute) → **OEM team repair** (OEM standards, OEM parts). Repair records flow back into the OEM data, so the next diagnosis is more accurate.

![Four-step flow](../../assets/images/ui/flow-four-steps-en.svg)

### 3.2 Main Components

| **Component** | **Function** |
|---|---|
| D-SENG accelerometer | Wireless Wi-Fi tri-axial vibration + temperature sensor, 10–6,400 Hz; uploads 3 waveforms, 6 spectra and envelope each time |
| Wi-Fi access point: [UniFi U7 Outdoor](https://tw.store.ui.com/tw/zh-tw/products/u7-outdoor){:target="_blank" rel="noopener noreferrer"} | Outdoor Wi-Fi 7 access point (IPX6, −30 to 60 °C) receiving sensor data; PoE+ powered |
| PoE switch: [UniFi USW-Ultra-210W](https://techspecs.ui.com/unifi/switching/usw-ultra-210w){:target="_blank" rel="noopener noreferrer"} | 8-port GbE with 7 PoE+ outputs, connecting and powering the access points |
| Gateway and controller: [UniFi Cloud Gateway Ultra (UCG-Ultra)](https://techspecs.ui.com/unifi/cloud-gateways/ucg-ultra){:target="_blank" rel="noopener noreferrer"} | Runs UniFi Network to manage access points and switch; firewall and MAC whitelist |
| PC Station (on-site server) | Receives and stores sensor data, runs expert rules and AI diagnosis on site; OPC UA output to SCADA |
| D-SENG platform | Map, virtual plant, digital dashboard, expert diagnosis, AI prediction, OEM records, maintenance, diagnosis reports |

### 3.3 Product Specifications

![D-SENG accelerometer](../../assets/images/proposal/sensor-dseng-accelerometer.png)

| **Item** | **Specification** |
|---|---|
| Product | D-SENG accelerometer, wireless Wi-Fi tri-axial vibration + temperature sensor |
| Measurement | Simultaneous tri-axial vibration (acceleration, velocity) + temperature |
| Measuring range | ±32 g |
| Frequency range | From 0.1 Hz, upper limit configurable 50–6,400 Hz (this system: 10–6,400 Hz) |
| Sampling rate | Configurable 100–25,600 Hz (this system: 12,800 Hz) |
| Waveform length | Configurable 2,048–16,384 points (this system: 8,192 points per axis, approx. 0.63 s) |
| Spectrum | Up to 8,192 lines (this system: approx. 1.6 Hz acceleration spectrum resolution) |
| Measurement trigger | Scheduled (this system: every 30 min or 1 h); automatic wake-up when vibration or temperature exceeds a threshold |
| Data output | Time waveform, spectrum (FFT), band RMS, temperature |
| Internal storage | Buffers approx. 3 months of data |
| Data per upload | Approx. 167 KB per sensor |
| Wireless | Wi-Fi 2.4 GHz (802.11b/g/n), approx. 150 m line of sight |
| Battery | Field-replaceable battery pack; up to approx. 5 years depending on upload interval (this system: approx. 1–1.5 years) |
| Ingress protection | IP67 |
| Operating temperature | −40 to 85 °C |
| Size / weight | 43 × 72 mm, 130 g |
| Certifications | CE, RCM, EMC 61326 |

See the product catalog for the content of each upload. Transmission range and battery life vary with site conditions and upload interval; on-site measurement prevails.

### 3.4 Why Measure up to 6,400 Hz

At stage 2 of bearing damage (about 1–2 months before failure), small contact impacts produce high-frequency energy that a 6,400 Hz sensor can already see. Systems that only watch overall values see a clear rise only late in stage 3 (about 1 day to 1 month before failure). Bearings take 60–90 days by air freight, so detection at stage 2 leaves enough time to order parts. In a field case, 80–96% of the vibration energy of a bearing with outer-race damage was above 1 kHz.

## 4. Installation Guide {#installation}

### 4.1 Hardware Installation

- **PC Station, gateway and switch**: Install the PC Station, UCG-Ultra and USW-Ultra-210W in a server room or rack on an independent 110V/220V supply; wiring by a licensed electrician where required.
- **Access points**: Mount the U7 Outdoor units on walls or poles as planned and cable them to the USW-Ultra-210W (PoE+ powered); locations without cabling can use wireless mesh uplink. Number and positions depend on the site size and on-site signal measurement.
- **Network setup**: On the UCG-Ultra, create a hidden SSID dedicated to the sensors with WPA2-PSK (AES) or higher and a MAC whitelist, then add the sensors to the network.

### 4.2 Sensor Installation (Position & Mounting)

![Sensor positions](../../assets/images/ui/en/fan-panel-spectrum.jpg)

The monitoring panel in the virtual plant marks each fan's 3 measuring points and V/A/H directions on the 3D model — use it as a reference during installation and maintenance.

#### 4.2.1 Installation Positions

Each fan carries 3 D-SENG accelerometers:

1. **Fan non-drive end**: Bearing housing on the impeller side away from the coupling.
1. **Fan drive end**: Bearing housing on the impeller side next to the coupling.
1. **Motor**: Motor drive-end bearing housing.

#### 4.2.2 Orientation Reference (VAH)

Sensors must be positioned according to **VAH (Vertical V, Axial A, Horizontal H)** orientation to ensure accurate and comparable data.

- **V axis (vertical):** Points vertically to detect up-down vibration.
- **A axis (axial):** Parallel to the motor shaft to monitor axial vibration, especially shaft alignment.
- **H axis (horizontal):** Parallel to the horizontal plane and perpendicular to the A axis to detect lateral vibration.

#### 4.2.3 Mounting Methods

Use professional mounting methods to ensure accurate data and long-term stability, avoiding looseness or displacement. High-frequency measurement is particularly sensitive to mounting, so screw mounting is preferred.

1. **Screw mounting (recommended):** Drill and tap the bearing housing and screw the sensor on — the most accurate option for high-frequency measurement.
1. **Magnetic base (removable):** No machining — for temporary monitoring or where drilling is not possible.

#### 4.2.4 Installation Precautions

- Clean the surface of oil and dirt before installation to avoid unstable mounting or distorted data.
- Do not mount sensors on weld seams, covers or uneven surfaces.
- After installation, confirm on the platform that all 3 measuring points deliver data and that the V/A/H directions match the 3D model.

## 5. Software Operation Guide {#software-guide}

### 5.1 Interface Overview

After logging in, the user menu at the top right offers: Alarm management, Notification event management, Diagnosis report, Vibration standards, Data supply status, Reset password, Product catalog, User manual, Join LINE notification group, light / dark theme, and the language switch (Traditional Chinese, Simplified Chinese, English, German). The bell icon opens the notification center with the latest alerts.

Inside a site, switch between **Virtual Plant (3D · LIVE)** and **Digital Dashboard (DATA)** at the top. The dashboard tabs are Overview, Equipment board, Trends, AI prediction, Expert system, Audio analysis, Fan records, Maintenance, Inventory and Budget analysis.

### 5.2 Map Mode

![Map mode](../../assets/images/ui/en/map-plant.jpg)

1. The site list on the left shows all sites and their fan count; use the search box to filter.
1. Switch between **Google Maps**, **3D satellite** and **Tencent Maps** at the top right; "Show labels" displays site names.
1. Pin colors indicate site status: red = anomaly, grey = offline device, green = all normal; the number is the fan count.
1. Select a site to see each fan's peak vibration and trend in the card below; click ➤ to enter the site.

### 5.3 Virtual Plant (Digital Twin)

![Virtual plant](../../assets/images/ui/en/twin-3d-overview.jpg)

The virtual plant shows the rooftop fan system in 3D:

- **Fan bar at the top**: Health score and VFD frequency of each fan, color-coded by status; "Start all / Stop all" and solid / transparent view.
- **Airflow particles**: Direction = air direction, speed and tail length = air speed, color = pressure (blue = suction, grey = atmospheric, red = pressure); particle density and cross-section labels = flow (CMM).
- **Navigation**: Mouse wheel to zoom, drag to rotate; for "Walk", "Acoustic map" and "Start tour" at the bottom right, see 5.3.1–5.3.3.

![Virtual plant close-up](../../assets/images/ui/en/twin-3d-closeup.jpg)

When zoomed in, each fan shows its VFD panel: running frequency, shaft speed, ON/OFF and V/A/H vibration and temperature per measuring point.

![Virtual plant side view](../../assets/images/ui/en/twin-3d-side.jpg)

Click "Monitoring panel" to open the single-fan panel; the camera moves to that fan:

![Monitoring panel](../../assets/images/ui/en/fan-panel-spectrum.jpg)

- **Live diagnosis**: Spectrum, audio analysis, AI prediction, expert diagnosis, vote, forecast, trend.
- **Equipment records**: Specifications, OEM performance, vibration history, maintenance, spare parts, cost ROI, alarms.
- **Spectrum**: 9 charts for 3 measuring points × V/A/H; switch the band (10–500 Hz / full range) and data type (VELFFT_HIGH, VELFFT_LOW, ACCFFT, DEMODACC, WAVEFORM). Motor shaft, fan-side bearing, motor-side bearing, blade-pass and line frequencies are marked from the OEM parts data.
- **Work order**: Open a work order for this fan from the top right of the panel.

#### 5.3.1 Walk

![Walk mode](../../assets/images/ui/en/twin-walk.jpg)

Click "Walk" at the bottom right to patrol the roof as an engineer; click "Exit walk" at the top right or press Esc to finish.

- **Movement**: W/S or ↑/↓ forward and back, A/D or ←/→ turn, Q/E strafe, hold Shift to run; click VFD panels and buttons directly with the mouse.
- **View**: Press V or use the buttons at the top right to switch between first and third person; sound and readings refer to the engineer's position.
- **Inspection list**: The list on the left shows fans due for inspection with health score, frequency and distance. Select one as the target and follow the light beam; standing next to the fan for 3 seconds marks it inspected.
- **Sound level meter**: Shows the noise level (dB) at the current position; with headphones you can hear the direction of a sound.
- **CFD trails / sound cloud**: Overlay airflow trails or the sound distribution while walking.
- **Mini map**: The top view at the top right shows your position and the fan numbers.

#### 5.3.2 Acoustic Map

![Acoustic map](../../assets/images/ui/en/twin-acoustic.jpg)

Click "Acoustic map" at the bottom right to open the "Hear the roof" panel with four tabs: sound map, auscultation, complaint playback and unknown sources.

- **Sound cloud**: The cloud shows how far and how loud sound travels, up to 60 m beyond the building; colors cover 40–90 dB(A). Switch between "bearing noise" and "boundary noise".
- **Limit**: The magenta line is the limit line, 60 dB(A) by default and adjustable with the slider; the cloud only appears above the limit.
- **Building perimeter**: Lists the maximum per side 1 m outside the wall at roof height, the distance at which the level falls below the limit and the main contributing fan; ground-level maxima (ear height) at 10 / 25 / 50 / 100 m are listed separately.
- **Point measurement**: When enabled, click the roof, a wall, a pipe or the ground outside the building to read the level there, like holding a sound level meter 1.5 m above the ground.
- **Listen**: Play the array microphone (between the two bearings) and the single microphone (stack outlet), and compare all seven fans.

> The microphones are not sound-pressure calibrated; dB values are estimates and the panel marks them "uncalibrated / indicative".

#### 5.3.3 Start Tour

![Guided tour](../../assets/images/ui/en/twin-tour.jpg)

Click "Start tour" at the bottom right for a 9-step automatic demonstration of the core functions. Use "Back", "Next" or "Skip tour" at any time:

| Step | Content |
| --- | --- |
| 1 | Plant overview: all 7 fans on one screen |
| 2 | Select a fan; the camera flies to it and opens the monitoring panel |
| 3 | A simulated bearing fault is injected; AI prediction shows the health score dropping and the anomaly signal |
| 4 | Expert diagnosis pinpoints the bearing; the camera moves to the part and gives a recommendation |
| 5 | One-click work order with equipment, fault type and recommended action filled in |
| 6 | Digital dashboard: availability, maintenance cost this month, open work orders, mean time to repair |
| 7 | Maintenance records: work orders linked to diagnosis, parts, labor and staff |
| 8 | 12-month maintenance cost curve |
| 9 | End of tour; replay available |

The fault in the tour is simulated; going back a step restores normal status.

### 5.4 Digital Dashboard

#### 5.4.1 Overview

![Overview](../../assets/images/ui/en/dash-overview.jpg)

The maintenance overview shows pending work orders, inventory alerts, maintenance cost this month and fans with low health, plus the maintenance cost curve of the past 12 months. "ERP sync" at the top right synchronizes the manufacturer's ERP data on demand.

#### 5.4.2 Equipment Board

![Equipment board](../../assets/images/ui/en/dash-devices.jpg)

Fans are grouped by ISO 10816-3 into Level 1 (stop immediately, > 7.1 mm/s), Level 2 (schedule repair, 4.5–7.1 mm/s), Level 3 and Level 4. Each card shows health score, vibration, frequency and the top three faults from a vote of AI, audio and expert analysis; click "Work order" to dispatch. Drag a card to another level to reclassify it manually.

#### 5.4.3 Trends

![Trends](../../assets/images/ui/en/dash-trends.jpg)

1. **Find hot spots**: Look for orange-red rows in the fleet vibration heat map — the darker, the more severe the ISO 10816-3 level.
1. **Select a fan**: Click a row or a fleet card to change focus; the charts below update.
1. **Interpret and dispatch**: Compare multi-channel trends (which point, which direction) with the AI weighted vote to decide on the work order.

![Trend details](../../assets/images/ui/en/dash-trends-detail.jpg)

Single-fan trends can be viewed as "Vibration mm/s" or "AI interpretation"; red dashed lines mark corrective events.

### 5.5 Expert Diagnosis

![Expert system](../../assets/images/ui/en/expert-system.jpg)

The expert system evaluates 16 fault rules (ISO 10816-3 / VDI 3834) for every fan. The cards at the top show each fan's zone and number of triggered rules. Select a fan to see triggered rules with category, inspection method, recommendation and trigger log on the left, and rule hits over the past 16 weeks on the right.

The monitoring panel in the virtual plant also has an "Expert diagnosis" tab listing the status of all 16 rules:

![Expert diagnosis in the monitoring panel](../../assets/images/ui/en/fan-panel-expert.jpg)

### 5.6 Fault Knowledge Base

![Fault knowledge base](../../assets/images/ui/en/knowledge-base.jpg)

Click "View issue" on an anomaly in the expert diagnosis to open the expert knowledge base on the right:

- **How to identify**: Characteristics in the spectrum or phase.
- **Possible causes**: e.g. dust on blades, corrosion or wear, foreign matter.
- **Consequences if untreated**: e.g. accelerated bearing wear, impeller failure.
- **Manual inspection**: How to confirm on site with a vibration analyzer and visual checks.
- **Repair method** and **maintenance advice**.

The 3D model highlights the relevant component at the same time.

### 5.7 AI Prediction

![AI prediction](../../assets/images/ui/en/ai-prediction.jpg)

- **Health score**: 0–100, higher is healthier (≥ 85 healthy, 50–85 watch, < 50 danger).
- **Trend slope**: Linear regression over the last 13 weeks.
- **Remaining useful life (RUL)**: Time until the health score is extrapolated to reach ≤ 50; the shaded band is the 80% confidence interval.

![Fault probability analysis](../../assets/images/ui/en/ai-fault-probability.jpg)

- **Fault probability analysis**: Vibration, audio and rule fusion give probabilities for 16 faults (≥ 60% high risk, 30–60% attention, < 30% normal).
- **AI model confidence over time**: A CNN + residual network estimates daily confidence for 22 anomaly classes; the top 6 are shown.
- **6-month failure probability matrix**: Probability that each fan's health score drops below 50 within the next 6 months.

The "AI prediction" tab of the monitoring panel shows fault probabilities for a single fan:

![AI prediction in the monitoring panel](../../assets/images/ui/en/fan-panel-ai.jpg)

### 5.8 OEM Equipment Records

![Fan records](../../assets/images/ui/en/equipment-history.jpg)

Fan records come from the manufacturer's ERP and list OC code, fan ID, model, motor, production progress, health status, latest repair, scheduled repair and record count. Click an OC code to open the fan record:

![Fan record](../../assets/images/ui/en/equipment-record-detail.jpg)

The fan record shows health score, tri-color light, live multi-channel vibration, **production progress · factory record** (painting, machining, assembly, factory test, stock, shipment), power, poles / frequency, flow, static pressure, impeller diameter, material, drive type and 28 months of vibration history.

The "Specifications" tab of the monitoring panel lists the full OEM specification (motor, performance, impeller, casing, shaft, bearings, drive, base, coating, accessories and factory test):

![OEM specifications](../../assets/images/ui/en/fan-panel-spec.jpg)

### 5.9 Complete Maintenance Records

![Work orders](../../assets/images/ui/en/maintenance-workorders.jpg)

The "Maintenance" tab has four sub-tabs:

- **Work orders**: Columns for Level 1 urgent (within 24 h), Level 2 scheduled (within 7 days) and Level 3 planned; add, edit, delete and print; drag cards to change priority; status updates automatically with the work-order flow.
- **Maintenance records**: Completed work orders with order number, customer, fan ID, type, service date, service unit and status.
- **Service teams** and **Work schedule**.

![Maintenance records](../../assets/images/ui/en/maintenance-records.jpg)

The fan record also shows scheduled preventive replacements with planned cost and the complete maintenance history of the fan:

![Fan maintenance history](../../assets/images/ui/en/equipment-record-maintenance.jpg)

### 5.10 OEM Performance Curves

![OEM performance curve](../../assets/images/ui/en/fan-panel-performance.jpg)

Click "OEM performance" in the monitoring panel to see the factory static-pressure (Pa) and shaft-power (kW) curves with:

- **Design point** (red): e.g. 1,333.33 CMM / 2,500 Pa (1,190 rpm).
- **Current operating point** (green): estimated from the current speed.

When the operating point moves away from the sweet spot around the design point, efficiency drops and vibration rises. Common causes include dust on the impeller, belts too tight or too loose, improper lubrication and load changes. The curve is the OEM selection curve, not a field measurement.

### 5.11 Notification & Alert Settings

#### Four-Level Alerts

The more severe the warning, the more often data is reported and the higher the notification level. The following is an example; actual alarm values are set per fan model and vibration standard (see "Vibration standards" below):

| **Level** | **Vibration RMS** | **or bearing temp.** | **Reporting** | **Notified** | **Recommended action** |
|---|---|---|---|---|---|
| Level 1 Emergency | ≥ 8.9 mm/s | ≥ 95 °C | Every 10 min | + Director / deputy director | Stop immediately; OEM technician on site repairs to the OEM standard work procedure |
| Level 2 Danger | ≥ 7.1 mm/s | ≥ 85 °C | Every 20 min | + Department manager | Spare parts ready, scheduled shutdown, replace bearing to the OEM standard work procedure |
| Level 3 Warning | ≥ 4.5 mm/s | ≥ 75 °C | Every 30 min | + Section supervisor | Site inspection, re-lubrication, schedule service |
| Level 4 Watch | ≥ 2.3 mm/s | ≥ 65 °C | Every 40 min | LINE push + facility duty engineer | Track trend; check lubricator and lubrication on rounds |
| Normal | < 2.3 mm/s | < 65 °C | Every 60 min | System log, trend tracking | Continue monitoring |

Diagnosis works in three layers:

1. **System diagnosis**: Expert rules and machine learning cross-check each other; either vibration or temperature reaching a limit escalates the level.
1. **OEM online review**: OEM vibration analysts review the spectra remotely.
1. **On-site precision measurement**: After an anomaly is confirmed online, OEM staff measure on site with a VibXpert II before handing over to the repair team.

![Three diagnosis layers](../../assets/images/ui/flow-diagnosis-layers-en.svg)

#### Alarm Management & Notification Settings

![Alarm management](../../assets/images/ui/en/alarm-management.jpg)

- **Alarm management**: Each fan shows its vibration limit (ISO 10816-3 class and range) and temperature scheme. Events are classified as watch, warning, danger, shutdown, temperature anomaly, offline and earthquake; expand an event to see vibration values per measuring point and the status change.
- **Notification event management**: Filter notification events by device ID, type, category, status and date, set whether email is sent, and delete in batches.
- **Join LINE notification group**: Select "Join Line notification group" in the user menu and follow the on-screen instructions to receive tiered alerts.

![LINE notification group](../../assets/images/ui/line-notify.png){: width="320"}

Each alert contains the alert level, equipment name, customer (site), serial number, time of the anomaly, V/A/H vibration (mm/s) and temperature (°C) at the fan side S1 and motor side S2, and the vibration and temperature criteria (e.g. ISO 10816-3 Class II, ≥ 65 °C).

![Vibration standards](../../assets/images/ui/en/vibration-standards.jpg)

- **Vibration standards**: Thresholds are managed as schemes. Changes take effect immediately and affect the status display and alerts of all devices using the scheme; add schemes or import them from an external API.

| **Scheme** | **Normal** | **Watch** | **Warning** | **Danger** |
|---|---|---|---|---|
| ISO_10816_3_I | 0–1.4 | 1.4–2.8 | 2.8–4.5 | ≥ 4.5 |
| ISO_10816_3_II | 0–2.3 | 2.3–4.5 | 4.5–7.1 | ≥ 7.1 |
| ISO_10816_3_III | 0–3.5 | 3.5–7.1 | 7.1–11 | ≥ 11 |

Values in mm/s. Default temperature scheme: normal < 65 °C, watch 65–75 °C, warning 75–85 °C, danger 85–95 °C, emergency ≥ 95 °C.

- **Data supply status**: Lists the data source and last data time of every sensor. Green = last value within 10 minutes, yellow = 10–60 minutes ago, red = no data for more than 60 minutes or none within 30 days; the backend checks every 5 minutes.

### 5.12 Diagnosis Report

![Diagnosis report](../../assets/images/ui/en/report-overview.jpg)

Select "Diagnosis report" in the user menu, choose company, site, year and month to generate the monthly report: monitored devices, total operating hours, alarms this month, and velocity RMS and data source per fan. "Vibration data source" at the top right switches the source; "Print report" exports a PDF.

![Diagnosis report trends](../../assets/images/ui/en/report-trend.jpg)

The report also contains the monthly velocity RMS trend, alarm statistics, AI health prediction, expert system results and recommended maintenance actions.

---

## 6. Software Troubleshooting {#troubleshooting}

#### 6.1 Unable to Log In

- **Network problem**: Make sure the computer or phone can reach the platform address.
- **Wrong account or password**: Ask your administrator to reset the password.
- **Maintenance or server problem**: Try again later or contact technical support.

---

#### 6.2 Data Update Delays or Anomalies

- **Sensor offline**: Check the sensor's last upload on the "Data supply status" page; check battery level and mounting.
- **Poor signal**: Make sure nothing blocks the path between sensor and access point (line of sight within 150 m).
- **Server or network problem**: Check the cables between the PC Station, UCG-Ultra and switch, and confirm in UniFi Network that the access points are online.

---

#### 6.3 Virtual Plant Loads Slowly

- The 3D model is downloaded on first use; wait until "Loading plant model" finishes.
- Use the latest Chrome or Edge with hardware acceleration enabled.

---

#### 6.4 No LINE Notifications

- Make sure you have joined the LINE notification group from the user menu.
- Check recipients and event settings in "Notification event management".

## 7. Technical Support & Contact Information {#support}

📞 D-SENG Technical Support: 03-5550718

📠 Fax: 03-5550918

📍 Address: 3F., No. 68, Ln. 269, Sec. 1, Huanbei Rd., Zhubei City, Hsinchu County 302, Taiwan

🌐 Official Website: [https://d-seng.com.tw](https://d-seng.com.tw/){:target="_blank" rel="noopener noreferrer"}

📩 Email: service@d-seng.com.tw
