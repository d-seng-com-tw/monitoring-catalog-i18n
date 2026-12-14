---
layout: default
title: "D-SENG Intelligentes Ventilator-Überwachungssystem — Produktkatalog"
---

# D-SENG Intelligentes Ventilator-Überwachungssystem — Produktkatalog

![Digitaler Zwilling – 3D-Ventilatormodell](../../assets/images/ui/twin-3d-hero.jpg)

**Jeder Ventilator soll seine Auslegungslebensdauer erreichen.**

Die D-SENG TECHNOLOGY CO., LTD. präsentiert das **D-SENG Intelligente Ventilator-Überwachungssystem** — ein **KI-Frühwarnsystem**, entwickelt vom **Team eines Ventilatorherstellers**. Schwierige Ventilatorprobleme landen am Ende fast immer beim Hersteller. Erkennt das KI-System des Herstellers Probleme früh, diagnostizieren zertifizierte Techniker sie genau und wartet das Herstellerteam nach Werksstandard, entsprechen Material und Qualität dem Auslieferungszustand — die Ventilatoren halten länger und verbrauchen weniger Energie.

### **Inhalt** {#toc}

1. [Warum D-SENG](#why)
1. [Vier Schritte von der Erkennung bis zur Reparatur](#four-steps)
1. [Systemmerkmale](#features)
1. [Systemarchitektur](#architecture)
1. [Sensorspezifikation: D-SENG-Beschleunigungssensor](#sensor-spec)
1. [Warum bis 6.400 Hz messen](#why-6400hz)
1. [Referenzprojekt: Halbleiterwerk](#reference)
1. [Softwarefunktionen](#software)
1. [Herstellerservice](#oem-service)
1. [Ausblick](#future)
1. [Installation & Wartung im Überblick](#installation)
1. [Kontaktinformationen](#contact)

### **Warum D-SENG** {#why}

D-SENG wurde mit Investitionen eines Teams großer Unternehmen der Halbleiter-Lieferkette gegründet. Mit langjähriger Erfahrung in der Halbleiter- und Optoelektronikindustrie vereint das Unternehmen **Anlagentechnik, Anlagenvertrieb, Materialvertrieb, Instandhaltung und KI-Überwachung**. Als Ventilatorhersteller hält D-SENG ein vollständiges Ersatzteillager und bietet Halbleiterwerken umfassenden Kundendienst und Notfallreparaturen.

#### Maximale Lebensdauer der Anlagen

Ventilatoren in Halbleiterwerken erreichen ihre Auslegungslebensdauer (acht Jahre) häufig nicht. Selten liegt es am Lager; entscheidend ist, ob Montage, Schmierung, Reinigung und Wartung nach der Übergabe den Herstellervorgaben folgen:

| **Situation** | **Lebensdauer desselben Gebläselagers** |
|---|---|
| Auslegungslebensdauer | 8 Jahre |
| Vorgaben nicht eingehalten (schlechtes Fett, mangelhafte Montage) | 6 Monate bis 3 Jahre — weniger als die Hälfte |
| Nach SKF-Vorgaben (Montage, Schmierung, Sauberkeit) | Die Hälfte der Lager erreicht ca. 23 Jahre |

Bei korrekter Nutzung erreichen 90 % der Lager mindestens 40.000 Stunden (nominelle Lebensdauer L10, ca. 5 Jahre Dauerbetrieb); die Hälfte erreicht das Fünffache, ca. 23 Jahre (L50). Quelle: Aerovent.

#### Jeder Schritt richtig — beginnend mit den Herstellerdaten

Nach der Asset Reliability Transformation (ART) des Mobius Institute hängt die Zuverlässigkeit davon ab, dass jeder Schritt nach Standard erfolgt, damit Ausfälle vorhergesagt, verhindert und ausgewertet werden können:

![Glieder der Zuverlässigkeit](../../assets/images/ui/flow-art-chain-de.svg)

| **Teiledaten** | **Ventilatorhersteller** | **Üblicher Systemintegrator** |
|---|---|---|
| Motortyp | Werksdokumentation | Typenschild vor Ort ablesen |
| Motorlager | Werksstückliste | Demontage nötig |
| Kupplung | Werksstückliste | Stillstand nötig |
| Ventilatorlager | Werksstückliste | Demontage nötig |
| Schaufelzahl | Konstruktionszeichnung | Stillstand und Öffnen nötig |
| Ventilatorakte, Ersatzteillager | Vollständiges Herstellersystem | Keine |

Fehlt eine Angabe, lässt sich ein Bauteil nicht bestimmen.

#### Zurück in den optimalen Betriebspunkt

Verlässt der Betriebspunkt den optimalen Bereich (BEP), sinkt der Wirkungsgrad und die Schwingung steigt. Häufige Ursachen laut Wartungshandbuch des Herstellers für Zu- und Abluftventilatoren:

| **Ursache** | **Was das Wartungshandbuch sagt** |
|---|---|
| Laufradverschmutzung (Kristallisation) | Ablagerungen erhöhen die Last und senken den Wirkungsgrad |
| Riemen zu straff | Als Ursache für Motorüberstrom genannt |
| Riemen zu locker | Schlupf, als Ursache für zu geringen Volumenstrom genannt |
| Schmierstoff | Falsches Fett, zu viel oder zu wenig |
| Last | Zu hohe oder zu niedrige Last verschwendet Energie und verkürzt die Lebensdauer |

Laufrad nach Standardverfahren reinigen und Riemenspannung einstellen bringt den Ventilator zurück in den optimalen Bereich: höchster Wirkungsgrad, geringster Energieverbrauch und niedrigste Schwingung.

### **Vier Schritte von der Erkennung bis zur Reparatur** {#four-steps}

![Vier Schritte](../../assets/images/ui/flow-four-steps-de.svg)

Reparaturprotokolle fließen in die Herstellerdaten zurück und verbessern die nächste Diagnose. Fehlt ein Schritt, kann die Anlage vorzeitig ausfallen: Ohne Herstellerakte keine Teilenummern, ohne hochfrequente Sensoren zu späte Erkennung, ohne Analystenprüfung Fehldiagnosen, ohne Reparatur nach Verfahren baldiger erneuter Ausfall.

### **Systemmerkmale** {#features}

✅ **Herstellerakte**: Jeder Ventilator geht mit Fertigungsdaten, Stückliste und Wartungshistorie aus dem ERP des Herstellers online; Spektren markieren Schadensfrequenzen automatisch anhand der Herstellerdaten (Lagertypen, Riemenscheiben, Schaufelzahl).

✅ **Hochfrequente Sensorik für die Früherkennung**: Der D-SENG-Beschleunigungssensor (WLAN, dreiachsige Schwingung + Temperatur) überträgt bei jeder Messung volle Spektren von 10–6.400 Hz, Zeitsignale und Hüllkurve. Lagerschäden sind ab Stufe 2 sichtbar (ca. 1–2 Monate vor dem Ausfall) — genug Zeit, um Ersatzteile zu beschaffen.

✅ **KI-Vorhersage**: Gesundheitswert, Trendsteigung, Restlebensdauer (RUL), Wahrscheinlichkeiten für 16 Fehlerarten und eine 6-Monats-Ausfallmatrix für die vorausschauende Wartungsplanung.

✅ **Expertendiagnose**: 16 Fehlerregeln nach ISO 10816-3 / VDI 3834; jede Anomalie ist mit der Experten-Wissensdatenbank verknüpft (Erkennung, Ursachen, Folgen, Reparatur).

✅ **Virtuelle Anlage (Digitaler Zwilling)**: Eine 3D-Anlage zeigt Betriebszustand, Luftströmung und Messpunkte jedes Ventilators in Echtzeit; ein Klick auf den Ventilator öffnet sein Überwachungspanel.

✅ **Digitales Dashboard**: Wartungsübersicht, Zustandsstufen (Level 1–4), Schwingungs-Heatmap der Flotte und Mehrkanal-Trends — die ganze Flotte auf einer Seite.

✅ **Lückenlose Wartungshistorie**: Arbeitsaufträge, Wartungsprotokolle, Service-Teams und Terminplanung. Alle Einträge fließen in die Herstellerdaten zurück und verbessern die nächste Diagnose.

✅ **Herstellerkennlinien**: Statischer Druck und Wellenleistung ab Werk zusammen mit Auslegungs- und aktuellem Betriebspunkt zeigen, ob ein Ventilator seinen optimalen Bereich verlassen hat.

✅ **Vierstufige Alarme & Diagnoseberichte**: Alarme nach ISO 10816-3 werden an **LINE-Gruppen** und per **E-Mail** gesendet; monatliche Diagnoseberichte entstehen automatisch.

### **Systemarchitektur** {#architecture}

![Systemarchitektur](../../assets/images/ui/system-architecture-de.svg)

- **D-SENG-Beschleunigungssensoren**: 3 dreiachsige Schwingungs- und Temperatursensoren je Ventilator (Lüfter-Nichtantriebsseite, Lüfter-Antriebsseite, Motor), Messung in VAH-Ausrichtung; batteriebetrieben, Übertragung per WLAN 2,4 GHz
- **WLAN-Access-Points**: [UniFi U7 Outdoor](https://tw.store.ui.com/tw/zh-tw/products/u7-outdoor){:target="_blank" rel="noopener noreferrer"}, für den Außeneinsatz (IPX6, −30 bis 60 °C), per Kabel am Switch; Standorte ohne Verkabelung per Funk-Mesh angebunden
- **PoE-Switch**: [UniFi USW-Ultra-210W](https://techspecs.ui.com/unifi/switching/usw-ultra-210w){:target="_blank" rel="noopener noreferrer"}, 8 × GbE, versorgt die Access Points per PoE+
- **Gateway und Controller**: [UniFi Cloud Gateway Ultra (UCG-Ultra)](https://techspecs.ui.com/unifi/cloud-gateways/ucg-ultra){:target="_blank" rel="noopener noreferrer"} betreibt UniFi Network zur Verwaltung aller Access Points und Switches; das gesamte Netz ist ein eigenes Segment und **umgeht das Werksnetz**
- **PC Station (Vor-Ort-Server)**: Empfängt die Sensordaten, speichert Zeitsignale und Spektren und führt Expertenregeln und KI-Diagnose vor Ort aus; Ergebnisse gehen an die D-SENG-Plattform sowie LINE/E-Mail, optional per **OPC UA** an das Werks-SCADA

Die Anzahl der Access Points richtet sich nach der Werksgröße; die Abdeckung wird durch Signalmessung vor Ort bestätigt.

### **Sensorspezifikation: D-SENG-Beschleunigungssensor** {#sensor-spec}

![D-SENG-Beschleunigungssensor](../../assets/images/proposal/sensor-dseng-accelerometer.png)

| **Merkmal** | **Spezifikation** |
|---|---|
| Produkt | D-SENG-Beschleunigungssensor, drahtloser WLAN-Sensor für dreiachsige Schwingung + Temperatur |
| Messgrößen | Simultane dreiachsige Schwingung (Beschleunigung, Geschwindigkeit) + Temperatur |
| Messbereich | ±32 g |
| Frequenzbereich | Ab 0,1 Hz, Obergrenze einstellbar 50–6.400 Hz (dieses System: 10–6.400 Hz) |
| Abtastrate | Einstellbar 100–25.600 Hz (dieses System: 12.800 Hz) |
| Zeitsignallänge | Einstellbar 2.048–16.384 Punkte (dieses System: 8.192 Punkte je Achse, ca. 0,63 s) |
| Spektrum | Bis 8.192 Linien (dieses System: Auflösung des Beschleunigungsspektrums ca. 1,6 Hz) |
| Messauslösung | Zeitgesteuert (dieses System: alle 30 min oder 1 h); automatisches Aufwachen bei Überschreiten eines Schwingungs- oder Temperaturgrenzwerts |
| Datenausgabe | Zeitsignal, Spektrum (FFT), Band-RMS, Temperatur |
| Interner Speicher | Puffert ca. 3 Monate Daten |
| Datenmenge | ca. 167 KB je Sensor und Messung |
| Funk | WLAN 2,4 GHz (802.11b/g/n), ca. 150 m Sichtlinie |
| Batterie | Vor Ort austauschbares Batteriepaket; bis ca. 5 Jahre je nach Messintervall (dieses System: ca. 1–1,5 Jahre) |
| Schutzart | IP67 |
| Betriebstemperatur | −40 bis 85 °C |
| Größe / Gewicht | 43 × 72 mm, 130 g |
| Zertifizierungen | CE, RCM, EMC 61326 |

Jede Übertragung enthält 3 Zeitsignale und 6 Spektren. Damit liegen dem Server das volle Spektrum und die Hüllkurve vor, um das geschädigte Lagerbauteil zu bestimmen:

| **Messgröße** | **Achse** | **Band / Punkte** |
|---|---|---|
| Temperatur | — | Oberflächentemperatur, ein Wert je Messung |
| Beschleunigung RMS | Z | 10–6.400 Hz |
| Geschwindigkeit RMS | X, Y, Z | 10–1.000 Hz |
| Beschleunigungs-Zeitsignal | X, Y, Z | 8.192 Punkte |
| Beschleunigungsspektrum | Z | 10–6.400 Hz, 4.013 Linien |
| Geschwindigkeitsspektrum | X, Y, Z | 10–5.000 Hz, 3.133 Linien |
| Geschwindigkeitsspektrum (tieffrequent) | Z | 1–600 Hz, 3.009 Linien |
| Hüllkurvenspektrum | Z | Filter 1.000–6.400 Hz |
| Batteriestand | — | Einmal täglich |

Reichweite und Batterielebensdauer hängen von den Bedingungen vor Ort und vom Messintervall ab; maßgeblich ist die Messung vor Ort.

### **Warum bis 6.400 Hz messen** {#why-6400hz}

#### Lagerschäden ab Stufe 2 sichtbar

![Natürlicher Verschleiß der Außenringlaufbahn](../../assets/images/proposal/bearing-outer-race-wear.jpg)

| **Stufe** | **Zeit bis zum Ausfall (ca.)** | **Was sichtbar ist** |
|---|---|---|
| Stufe 1 | 3–6 Monate | — |
| Stufe 2 | 1–2 Monate | Kleine Kontaktstöße erzeugen hochfrequente Energie; der 6.400-Hz-Sensor erkennt das Signal |
| Stufe 3 | 1 Tag bis 1 Monat | Schaden breitet sich aus; Systeme mit reinen Gesamtwerten sehen erst spät in Stufe 3 einen deutlichen Anstieg |
| Stufe 4 | 1–24 Stunden | Ausfall |

Die Zeiten sind Schätzungen von D-SENG auf Basis der Restlebensdauer-Anteile je Stufe nach Machinery Lubrication (Noria), umgerechnet mit L10 = 40.000 Stunden Dauerbetrieb. Lager haben per Luftfracht 60–90 Tage Lieferzeit; kritische Ventilatoren profitieren daher von der Erkennung in Stufe 2.

#### Fall A: 80–96 % der Schwingungsenergie über 1 kHz

Testanlage OC1605-0223 mit natürlichem Verschleiß der Außenringlaufbahn am laufradseitigen Lager. Derselbe Datensatz wurde mit und ohne Anteile über 1 kHz verglichen:

![Beschleunigungsspektrum Fall A bis 6,4 kHz](../../assets/images/proposal/case-a-acceleration-spectrum.jpg)

| **Merkmal** | **Nur bis 1 kHz** | **Bis 6,4 kHz + Hüllkurve** |
|---|---|---|
| Sichtbare Außenring-Ordnungen (x / y / z) | 2 / 1 / 2 (3 messbar) | 12 / 10 / 13 (15 messbar) |
| Hüllkurvenspektrum | Keines (Hüllkurve benötigt das Band über 1 kHz) | x-Achse 1. Ordnung 5,7-fach über Grundniveau |
| Beschleunigungsenergie über 1 kHz | Nicht sichtbar (80–96 % der Gesamtenergie) | Sichtbar |
| Wahrscheinlichkeit, den Außenringschaden zu bestätigen | ca. 10 % | über 90 % |

Ein Außenringschaden (BPFO) hinterlässt ein Signal über eine ganze Reihe von Harmonischen, wie ein Fingerabdruck. Bis 1 kHz bleiben nur die ersten 3 Ordnungen, und 2 % Drehzahlfehler können Lager (266 Hz, 8,18-fache Drehzahl) und Lose (260 Hz, 8-fache Drehzahl) verwechseln lassen. Bis 6.400 Hz sind 13 der ersten 15 Ordnungen sichtbar, Drehzahl und Lager werden gemeinsam bestätigt. Die 1. Außenring-Ordnung macht nur 0,1–0,8 % der Geschwindigkeitsenergie unter 1 kHz aus; ein Geschwindigkeits-RMS-Grenzwert würde nicht auslösen. Daten: 23.11.2026, 29 Messrunden.

### **Referenzprojekt: Halbleiterwerk** {#reference}

Das Dachventilatorsystem umfasst 7 Ventilatoren (GEX-01 bis GEX-07) mit je einem D-SENG-Beschleunigungssensor an Lüfter-Nichtantriebsseite, Lüfter-Antriebsseite und Motor. Die folgenden Herstellerdaten sind im System hinterlegt (Anlagenakte › Spezifikation):

![Anlagenspezifikation](../../assets/images/ui/de/fan-panel-spec.jpg)

| **Merkmal** | **Spezifikation** |
|---|---|
| Typ | SAF-A-49, Radialventilator, Direktkupplung |
| Motor | 125 HP, 3φ, 6-polig, 60 Hz, 380 V |
| Volumenstrom | 1.333 CMM (80.000 m³/h) |
| Statischer Druck | 2.500 Pa (255 mmAq) |
| Laufraddrehzahl | 1.190 min⁻¹ |
| Wirkungsgrad | 80,8 % |
| Laufrad | Profilschaufeln, 12 Schaufeln, Ø 1.345 mm, SS400 |
| Lager | SKF 22220EK × 2, Gehäuse SN520, Fett + Luftkühlung |
| Kupplung | Stahl-Ausgleichskupplung 1100T10 |
| Schwingung ab Werk | ≤ 1,8 mm/s (0-Spitze), Wuchtgüte G1 |
| Beschichtung | C5I (starke Korrosion), 300 μm |
| Gesamtgewicht | 3.350 kg |

### **Softwarefunktionen** {#software}

#### **Kartenmodus**

Alle Standorte erscheinen auf Google Maps, im 3D-Satellitenbild oder auf Tencent Maps; die Farbe der Markierung zeigt den Standortzustand (Anomalie / Gerät offline / alles normal). Ein Klick auf den Standort zeigt Spitzenwert und Trend jedes Ventilators.

![Kartenmodus](../../assets/images/ui/de/map-plant.jpg)

#### **Virtuelle Anlage (Digitaler Zwilling)**

Ein 3D-Modell des Dachventilatorsystems: Partikelströme zeigen Richtung, Geschwindigkeit und Druck der Luft; über jedem Ventilator stehen FU-Frequenz, Gesundheitswert und Schwingung je Messpunkt. Zoomen, drehen, begehen oder zwischen Voll- und Transparentansicht wechseln.

![Virtuelle Anlage](../../assets/images/ui/de/twin-3d-overview.jpg)

![Virtuelle Anlage Nahansicht](../../assets/images/ui/de/twin-3d-closeup.jpg)

Unten rechts stehen zwei weitere Ansichten zur Verfügung:

- **Begehen**: Als Techniker über das Dach gehen, wahlweise in Ego- oder Verfolgerperspektive. Die Inspektionsliste links zeigt die zu prüfenden Ventilatoren mit Entfernung; dem Lichtstrahl folgen und neben dem Ventilator stehen bleiben markiert ihn automatisch als geprüft. Ein Schallpegelmesser zeigt den dB-Wert am Standort, mit Kopfhörern ist die Schallrichtung hörbar.

![Begehen](../../assets/images/ui/de/twin-walk.jpg)

- **Akustikkarte**: Eine Schallwolke zeigt, wie weit und wie laut der Ventilatorlärm reicht – bis 60 m über das Gebäude hinaus – mit einstellbarer Grenzwertlinie (Standard 60 dB(A)). Ein Klick auf einen beliebigen Punkt zeigt dessen Pegel und den Hauptverursacher. Weitere Registerkarten: Abhören, Beschwerde-Wiedergabe und unbekannte Quellen. Die dB-Werte sind Schätzwerte (Mikrofone nicht schalldruckkalibriert).

![Akustikkarte](../../assets/images/ui/de/twin-acoustic.jpg)


Ein Klick auf einen Ventilator öffnet das Überwachungspanel. Die V/A/H-Richtungen der drei Messpunkte sind am 3D-Modell markiert; die Spektren zeigen Motorwelle, lüfter- und motorseitiges Lager, Schaufelpass- und Netzfrequenz anhand der Herstellerdaten.

![Überwachungspanel](../../assets/images/ui/de/fan-panel-spectrum.jpg)

#### **Digitales Dashboard**

Die Anlagenübersicht gruppiert die Flotte nach ISO 10816-3 von Level 1 (sofort abschalten) bis Level 4, nennt die wahrscheinlichsten Fehler aus einer Abstimmung von KI-, Audio- und Expertenanalyse und erstellt per Klick einen Arbeitsauftrag.

![Anlagenübersicht](../../assets/images/ui/de/dash-devices.jpg)

Die Trendansicht bietet Flottenübersicht, Schwingungs-Heatmap und Mehrkanal-Trends je Ventilator; ein Klick wechselt den Fokus.

![Trends](../../assets/images/ui/de/dash-trends.jpg)

#### **Expertendiagnose**

Das Expertensystem prüft 16 Fehlerregeln (ISO 10816-3 / VDI 3834) für jeden Ventilator, listet ausgelöste Regeln, Prüfmethoden und Empfehlungen und zeichnet die Treffer über die Zeit auf.

![Expertensystem](../../assets/images/ui/de/expert-system.jpg)

#### **Fehler-Wissensdatenbank**

Zu jeder Anomalie öffnet sich die Experten-Wissensdatenbank: Erkennung, mögliche Ursachen, Folgen bei Nichtbehandlung, manuelle Prüfung, Reparatur und Wartungsempfehlung.

![Fehler-Wissensdatenbank](../../assets/images/ui/de/knowledge-base.jpg)

#### **KI-Vorhersage**

Ein Linear- und Residuenmodell schätzt Gesundheitswert, Trendsteigung und Restlebensdauer (RUL); die Fusion aus Schwingung, Audio und Regeln liefert Wahrscheinlichkeiten für 16 Fehlerarten und eine 6-Monats-Ausfallmatrix.

![KI-Vorhersage](../../assets/images/ui/de/ai-prediction.jpg)

#### **Herstellerakte**

Die Ventilatorakte stammt direkt aus dem ERP des Herstellers: OC-Code, Typ, Motor, Fertigungsfortschritt (Lackierung, Bearbeitung, Montage, Werksprüfung, Lager, Versand), Zustand, letzte Reparatur und Anzahl der Einträge.

![Herstellerakte](../../assets/images/ui/de/equipment-record-detail.jpg)

#### **Lückenlose Wartungshistorie**

Arbeitsaufträge werden nach Priorität verwaltet (Level 1 dringend, Level 2 terminiert, Level 3 geplant) und nach Abschluss in die Wartungsprotokolle verschoben; weitere Reiter gibt es für Service-Teams und Terminplanung.

![Wartung](../../assets/images/ui/de/maintenance-workorders.jpg)

#### **Herstellerkennlinien**

Statischer Druck und Wellenleistung ab Werk mit Auslegungs- und aktuellen Betriebspunkten zeigen, ob ein Ventilator seinen optimalen Bereich verlassen hat.

![Herstellerkennlinie](../../assets/images/ui/de/performance-curve.jpg)

#### **Vierstufige Alarme & Diagnoseberichte**

Je schwerer die Warnung, desto häufiger werden Daten übertragen und desto höher die Benachrichtigungsebene. Beispiel einer Alarmstaffelung; die tatsächlichen Grenzwerte werden je Ventilatortyp und Schwingungsstandard festgelegt:

| **Stufe** | **Schwingung RMS** | **oder Lagertemp.** | **Übertragung** | **Benachrichtigt** | **Empfohlene Maßnahme** |
|---|---|---|---|---|---|
| Level 1 Notfall | ≥ 8,9 mm/s | ≥ 95 °C | Alle 10 min | + Bereichsleitung | Sofort abschalten; Herstellertechniker repariert vor Ort nach Standardarbeitsanweisung |
| Level 2 Gefahr | ≥ 7,1 mm/s | ≥ 85 °C | Alle 20 min | + Abteilungsleitung | Ersatzteile bereit, Stillstand planen, Lager nach Standardarbeitsanweisung tauschen |
| Level 3 Warnung | ≥ 4,5 mm/s | ≥ 75 °C | Alle 30 min | + Gruppenleitung | Prüfung vor Ort, nachschmieren, Instandsetzung planen |
| Level 4 Beobachtung | ≥ 2,3 mm/s | ≥ 65 °C | Alle 40 min | LINE-Push + diensthabender Anlageningenieur | Trend verfolgen; Schmierung beim Rundgang prüfen |
| Normal | < 2,3 mm/s | < 65 °C | Alle 60 min | Systemprotokoll, Trendverfolgung | Weiter überwachen |

![Drei Diagnoseebenen](../../assets/images/ui/flow-diagnosis-layers-de.svg)

Die Diagnose erfolgt in drei Ebenen: **Systemdiagnose** (Expertenregeln und maschinelles Lernen prüfen sich gegenseitig; Schwingung oder Temperatur über Grenzwert erhöht die Stufe), **Online-Prüfung durch den Hersteller** (Schwingungsanalysten prüfen die Spektren aus der Ferne) und **Präzisionsmessung vor Ort** (Bestätigung mit VibXpert II). Alarme gehen an **LINE-Gruppen** und per **E-Mail**. Monatlich fasst das System überwachte Geräte, Betriebsstunden, Alarme, Geschwindigkeits-RMS-Trends, KI-Gesundheitsprognose und Expertenempfehlungen in einem druckbaren Diagnosebericht zusammen.

![LINE-Benachrichtigungsgruppe](../../assets/images/ui/line-notify.png){: width="320"}

Beispiel einer LINE-Meldung: Jede Nachricht enthält Alarmstufe, Anlage, Standort, Seriennummer, Zeitpunkt, V/A/H-Schwingung und Temperatur an Lüfterseite S1 und Motorseite S2 sowie die Bewertungskriterien.

![Diagnosebericht](../../assets/images/ui/de/report-overview.jpg)

### **Herstellerservice** {#oem-service}

#### Mobius-zertifizierte Schwingungsanalysten vor Ort

D-SENG hat 3 von Mobius Institute zertifizierte Techniker: 1 autorisierter Mobius-Trainer (Schwingungsanalyse I–III, ARP A/L) und 2 Schwingungsanalysten CAT II (ISO 18436-2). Nach einem Systemalarm misst ein Techniker denselben Punkt mit einem VIBXPERT II nach, bestimmt Bauteil und Ort (Außenring, Innenring, Wälzkörper …) und schließt Fehlalarme aus, bevor das Reparaturteam übernimmt.

#### Präzisionsventilatoren brauchen einheitliches Herstellerfett

Häufig erhält ein Lager nacheinander Fette verschiedener Marken — bei Auslieferung, beim Nachschmieren durch den Kunden, bei der Wartung durch Dienstleister. Gemischte Fette werden dünn und laufen aus oder verhärten, die Schmierung versagt. D-SENG verwendet von der Auslieferung bis zu jeder Wartung das vom Hersteller vorgeschriebene Fett. Nach Wartungshandbuch werden fettgeschmierte Lager monatlich im Betrieb nachgeschmiert und beim jährlichen Stillstand vom Altfett befreit; anschließend Prüfung und Abnahme nach den Vorgaben des Herstellers für Umgebung, Werkzeug, Verfahren und Prüfnormen. Nicht zu viel, nicht zu wenig, und niemals mischen.

![Lager mit vermischtem, zersetztem Fett (Beispielfoto)](../../assets/images/proposal/bearing-mixed-grease.jpg)

Folge vermischter Fette: Sie verflüssigen sich und laufen aus oder verhärten zu Klumpen – die Schmierung versagt (Beispielfoto).

#### Service-Teams des Herstellers vor Ort

8 Servicetechniker des Herstellers — je 4 im Norden (Taoyuan) und im Süden (Kaohsiung); der Leiter im Süden hat 30 Jahre Erfahrung. Notfalleinsatz innerhalb von 2–4 Stunden. Reparaturprotokolle fließen in die Herstellerdaten zurück und verbessern die nächste Diagnose.

### **Ausblick** {#future}

Dieselbe Sensorik, Diagnose und Herstellerbetreuung wird von Ventilatoren auf weitere Anlagen im Halbleiterwerk ausgeweitet: MAU (Außenluftgeräte), PCW (Prozesskühlwasser) sowie rotierende Maschinen wie Pumpen und Druckluftkompressoren.

### **Installation & Wartung im Überblick** {#installation}

- 3 Sensoren je Ventilator an Lüfter-Nichtantriebsseite, Lüfter-Antriebsseite und Motor, Montage nach **VAH-Ausrichtung**
- Batteriebetriebene Sensoren ohne Verkabelung; Batterielebensdauer ca. 1–1,5 Jahre (je nach Messintervall)
- Positionen der UniFi-U7-Outdoor-Access-Points werden je Werk geplant und per Kabel am PoE-Switch USW-Ultra-210W angeschlossen
- Das UCG-Ultra verwaltet das gesamte WLAN, der PC Station erfasst und diagnostiziert die Daten vor Ort, ohne Werksnetz; Anbindung an SCADA über OPC UA
- Die tatsächliche Abdeckung wird durch Signalmessung vor Ort bestätigt

### **Kontaktinformationen** {#contact}

📞 D-SENG Technischer Support: 03-5550718

📠 Fax: 03-5550918

📍 Adresse: 3F., No. 68, Ln. 269, Sec. 1, Huanbei Rd., Zhubei City, Hsinchu County 302, Taiwan

🌐 Offizielle Website: [https://d-seng.com.tw](https://d-seng.com.tw/){:target="_blank" rel="noopener noreferrer"}

📩 E-Mail: service@d-seng.com.tw

**Urheberrechtshinweis**

© <span class="js-year">{{ site.time | date: '%Y' }}</span> D-SENG TECHNOLOGY CO., LTD. Alle Rechte vorbehalten. Unerlaubte Vervielfältigung oder Weitergabe ist untersagt.
