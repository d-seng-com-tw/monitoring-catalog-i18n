---
layout: default
title: "D-SENG Intelligentes Ventilator-Überwachungssystem — Benutzerhandbuch"
---

# D-SENG Intelligentes Ventilator-Überwachungssystem — Benutzerhandbuch

## Titelseite

![Benutzerhandbuch D-SENG Ventilatorüberwachung](../../assets/images/manual-cover.jpg)

### **Inhaltsverzeichnis** {#toc}

1. [Einführung](#intro)
1. [Sicherheitshinweise](#safety)
1. [Produktübersicht](#overview)
1. [Installationsanleitung](#installation)
1. [Software-Bedienungsanleitung](#software-guide)
1. [Software-Fehlerbehebung](#troubleshooting)
1. [Technischer Support & Kontakt](#support)

### 1. Einführung {#intro}

Willkommen beim **D-SENG Intelligenten Ventilator-Überwachungssystem**. Das System wurde vom Team eines Ventilatorherstellers entwickelt, mit dem Ziel, dass **jeder Ventilator seine Auslegungslebensdauer erreicht**. Grundlage sind die **Herstellerdaten** jedes Ventilators (Lagertypen, Riemenscheiben, Schaufelzahl, Kennlinien ab Werk). Dazu kommen hochfrequente dreiachsige Schwingungssensoren, Diagnose auf dem Server vor Ort, Prüfung durch Mobius-zertifizierte Schwingungsanalysten und ein Reparaturteam des Herstellers — von der Früherkennung über die genaue Diagnose bis zur Reparatur nach Werksstandard. So bleibt jeder Ventilator im optimalen Betriebspunkt.

Das System besteht aus **Hardware** und einer **Softwareplattform**. Jeder Ventilator erhält 3 **D-SENG-Beschleunigungssensoren** (drahtlose WLAN-Sensoren für dreiachsige Schwingung + Temperatur), die bei jeder Messung volle Spektren von 10–6.400 Hz, Zeitsignale und Hüllkurve übertragen. Die Sensoren sind über UniFi-WLAN-Access-Points, einen PoE-Switch und ein Gateway mit einem **PC Station als Vor-Ort-Server** verbunden; das gesamte Netz umgeht das Werksnetz, und der Server lässt sich über OPC UA an das Werks-SCADA anbinden.

Die Softwareplattform bietet **Kartenmodus**, **Virtuelle Anlage (Digitaler Zwilling)**, **Digitales Dashboard**, **Expertendiagnose**, **Fehler-Wissensdatenbank**, **KI-Vorhersage**, **Herstellerakte**, **lückenlose Wartungshistorie** und **Herstellerkennlinien**. Anomalien werden in vier Stufen nach **ISO 10816-3** eingestuft und an **LINE-Gruppen** und per **E-Mail** gemeldet; monatlich entsteht ein Diagnosebericht.

Die Oberfläche ist in traditionellem Chinesisch, vereinfachtem Chinesisch, Englisch und Deutsch verfügbar und läuft im Browser auf Computer, Tablet und Smartphone.

## 2. **Sicherheitshinweise** {#safety}

Um einen sicheren und effektiven Betrieb des D-SENG Intelligenten Ventilator-Überwachungssystems zu gewährleisten, lesen Sie bitte die folgenden Sicherheitshinweise sorgfältig durch. Das System umfasst rotierende Maschinen, Hochspannungsgeräte und Datenübertragung; befolgen Sie die einschlägigen Vorschriften, um Unfälle oder Geräteschäden zu vermeiden.

---

#### 2.1 Stromversorgung & Installationssicherheit

- **Unabhängige Stromversorgung**: PC Station, Switch und Gateway über eine separate 110V/220V-Versorgung gemäß den örtlichen elektrischen Sicherheitsvorschriften betreiben; die Access Points werden über den PoE-Switch versorgt.
- **Warnung Hochspannung**: Anschlüsse an die Hochspannungsversorgung des Motors (380V/440V) dürfen nur von einer zugelassenen Elektrofachkraft vorgenommen werden. Niemals unter Spannung verdrahten oder warten.
- **Erdung**: Alle Geräte müssen ordnungsgemäß geerdet sein, um statische Störungen und Stromschläge zu vermeiden.
- **Rotierende Maschinen**: Vor dem Montieren oder Entfernen von Sensoren den Ventilator stillsetzen und sichern (LOTO); Abstand zu rotierenden Kupplungen, Riemen und Laufrädern halten.

---

### 2.2 Betriebssicherheit

- **Wasser- und Staubschutz**: Die Sensoren haben Schutzart IP67. Dichtungen bei der Montage nicht beschädigen.
- **Explosionsgefährdete Bereiche**: Der D-SENG-Beschleunigungssensor ist nicht Ex-zertifiziert und darf nicht in explosionsgefährdeten Bereichen installiert werden.
- **Betriebstemperatur**: Der Sensor arbeitet von −40 bis 85 °C; nicht auf Bauteilen montieren, die diesen Bereich überschreiten.

---

### 2.3 Kommunikations- & Datensicherheit

- **Separates Netz**: Sensoren, Access Points, Switch, Gateway und PC Station bilden ein eigenes Netzsegment ohne Werksnetz, zentral verwaltet über das UCG-Ultra.
- **Versteckte SSID**: Die eigene Sensor-SSID wird nicht ausgestrahlt; das erschwert das Auffinden durch nicht autorisierte Geräte.
- **MAC-Whitelist**: Nur vorab registrierte MAC-Adressen von Sensoren und Geräten dürfen sich verbinden.
- **Verschlüsselung**: WLAN zwingend mit WPA2-PSK (AES) oder WPA3; schwache Verfahren wie WEP und WPA-TKIP sind nicht zulässig.
- **Kontoverwaltung**: Konten nicht teilen. Bei Personalwechsel Konten deaktivieren und Passwörter zurücksetzen (Benutzermenü › Passwort zurücksetzen).
- **Firmware-Updates**: Update-Dateien nur über offizielle Kanäle beziehen.

---

### 2.4 Wartungs- & Inspektionshinweise

- **Vor Wartung abschalten**: Vor jeder Wartung oder Inspektion die Stromversorgung abschalten und vollständig trennen.
- **Keine eigenmächtigen Änderungen**: Hardware oder Software nicht verändern; dies kann zu Störungen oder Sicherheitsrisiken führen und die Garantie beeinträchtigen.
- **Regelmäßige Prüfung**: Sensorbefestigung und Batteriestand regelmäßig prüfen (die Sensoren melden den Batteriestand einmal täglich; Batterielebensdauer ca. 1–1,5 Jahre).

---

### 2.5 Verhalten im Notfall

- **Anlagenstörung**: Erkennt das System eine Anomalie (z. B. Schwingung über Grenzwert, Temperaturanomalie, Sensor offline), sendet es einen Alarm an die festgelegte LINE-Gruppe oder E-Mail-Adresse. Prüfen bzw. abschalten wie empfohlen.
- **Level 1 — sofort abschalten**: Ventilatoren mit Level 1 in der Anlagenübersicht dürfen nicht betrieben werden; sofort abschalten und durch einen Herstellertechniker nach Standardarbeitsanweisung reparieren lassen.
- **Brand- oder Stromschlaggefahr**: Bei Rauch, Überhitzung oder Brandgeruch sofort die Stromversorgung trennen und den Bereich verlassen. Keine eigenen Reparaturversuche; Fachpersonal verständigen.

---

### 2.6 Weitere Hinweise

- **Schulung**: Nur geschultes Personal darf das System bedienen.
- **Umwelt & Recycling**: Ausgemusterte Geräte und Batterien gemäß den örtlichen Umweltvorschriften entsorgen.

---

Bitte beachten Sie diese Sicherheitshinweise, um einen sicheren Betrieb und eine stabile Anlagenleistung zu gewährleisten. Bei Fragen wenden Sie sich an den Kundendienst oder technischen Support von D-SENG.

## 3. Produktübersicht {#overview}

### 3.1 Systemarchitektur

![Systemarchitektur](../../assets/images/ui/system-architecture-de.svg)

Die Daten gelangen von den D-SENG-Beschleunigungssensoren per WLAN zu den UniFi-U7-Outdoor-Access-Points und über den PoE-Switch USW-Ultra-210W und das Gateway UCG-Ultra zum PC Station vor Ort. Der PC Station diagnostiziert vor Ort und liefert die Ergebnisse an Plattform, LINE / E-Mail und Werks-SCADA (OPC UA).

Prüfung und Reparatur folgen vier Schritten: **Herstellerdaten** (Teiledaten, Ventilatorakte) → **Sensoren + Systemdiagnose** → **Prüfung durch zertifizierte Analysten** (Mobius Institute) → **Reparatur durch das Herstellerteam** (Herstellervorgaben, Originalteile). Reparaturprotokolle fließen in die Herstellerdaten zurück und verbessern die nächste Diagnose.

![Vier Schritte](../../assets/images/ui/flow-four-steps-de.svg)

### 3.2 Hauptkomponenten

| **Komponente** | **Funktion** |
|---|---|
| D-SENG-Beschleunigungssensor | Drahtloser WLAN-Sensor für dreiachsige Schwingung + Temperatur, 10–6.400 Hz; je Messung 3 Zeitsignale, 6 Spektren und Hüllkurve |
| WLAN-Access-Point: [UniFi U7 Outdoor](https://tw.store.ui.com/tw/zh-tw/products/u7-outdoor){:target="_blank" rel="noopener noreferrer"} | WLAN-7-Access-Point für den Außeneinsatz (IPX6, −30 bis 60 °C), empfängt die Sensordaten; Versorgung per PoE+ |
| PoE-Switch: [UniFi USW-Ultra-210W](https://techspecs.ui.com/unifi/switching/usw-ultra-210w){:target="_blank" rel="noopener noreferrer"} | 8 × GbE mit 7 PoE+-Ausgängen, verbindet und versorgt die Access Points |
| Gateway und Controller: [UniFi Cloud Gateway Ultra (UCG-Ultra)](https://techspecs.ui.com/unifi/cloud-gateways/ucg-ultra){:target="_blank" rel="noopener noreferrer"} | Betreibt UniFi Network zur Verwaltung von Access Points und Switch; Firewall und MAC-Whitelist |
| PC Station (Vor-Ort-Server) | Empfängt und speichert die Sensordaten, führt Expertenregeln und KI-Diagnose vor Ort aus; Ausgabe über OPC UA an SCADA |
| D-SENG-Plattform | Karte, virtuelle Anlage, Dashboard, Expertendiagnose, KI-Vorhersage, Herstellerakte, Wartung, Diagnoseberichte |

### 3.3 Produktspezifikationen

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

Den Inhalt jeder Übertragung zeigt der Produktkatalog. Reichweite und Batterielebensdauer hängen von den Bedingungen vor Ort und vom Messintervall ab; maßgeblich ist die Messung vor Ort.

### 3.4 Warum bis 6.400 Hz messen

In Stufe 2 eines Lagerschadens (ca. 1–2 Monate vor dem Ausfall) erzeugen kleine Kontaktstöße hochfrequente Energie, die ein 6.400-Hz-Sensor bereits erkennt. Systeme mit reinen Gesamtwerten sehen erst spät in Stufe 3 (ca. 1 Tag bis 1 Monat vor dem Ausfall) einen deutlichen Anstieg. Lager haben per Luftfracht 60–90 Tage Lieferzeit; die Erkennung in Stufe 2 lässt genug Zeit für die Beschaffung. In einem Praxisfall lagen 80–96 % der Schwingungsenergie eines Lagers mit Außenringschaden über 1 kHz.

## 4. Installationsanleitung {#installation}

### 4.1 Hardware-Installation

- **PC Station, Gateway und Switch**: PC Station, UCG-Ultra und USW-Ultra-210W im Serverraum oder Schaltschrank an einer separaten 110V/220V-Versorgung installieren; Verdrahtung bei Bedarf durch eine Elektrofachkraft.
- **Access Points**: U7-Outdoor-Geräte wie geplant an Wand oder Mast montieren und per Kabel am USW-Ultra-210W anschließen (Versorgung per PoE+); Standorte ohne Verkabelung per Funk-Mesh anbinden. Anzahl und Positionen richten sich nach Werksgröße und Signalmessung vor Ort.
- **Netzwerkeinrichtung**: Auf dem UCG-Ultra eine versteckte, nur für die Sensoren bestimmte SSID mit mindestens WPA2-PSK (AES) und MAC-Whitelist anlegen und die Sensoren hinzufügen.

### 4.2 Sensorinstallation (Position & Befestigung)

![Sensorpositionen](../../assets/images/ui/de/fan-panel-spectrum.jpg)

Das Überwachungspanel der virtuellen Anlage markiert die 3 Messpunkte jedes Ventilators und die V/A/H-Richtungen am 3D-Modell — nutzen Sie es als Referenz bei Montage und Wartung.

#### 4.2.1 Montagepositionen

Jeder Ventilator erhält 3 D-SENG-Beschleunigungssensoren:

1. **Lüfter-Nichtantriebsseite**: Lagergehäuse auf der kupplungsabgewandten Seite des Laufrads.
1. **Lüfter-Antriebsseite**: Lagergehäuse auf der Kupplungsseite des Laufrads.
1. **Motor**: Lagergehäuse auf der Antriebsseite des Motors.

#### 4.2.2 Ausrichtungsreferenz (VAH)

Die Sensoren müssen gemäß **VAH-Ausrichtung (Vertikal V, Axial A, Horizontal H)** positioniert werden, um genaue und vergleichbare Daten zu gewährleisten.

- **V-Achse (vertikal):** Zeigt senkrecht und erfasst Auf-und-ab-Schwingungen.
- **A-Achse (axial):** Parallel zur Motorwelle, erfasst Axialschwingungen, insbesondere zur Ausrichtung der Welle.
- **H-Achse (horizontal):** Parallel zur horizontalen Ebene und senkrecht zur A-Achse, erfasst seitliche Schwingungen.

#### 4.2.3 Befestigungsarten

Für genaue Daten und langfristige Stabilität sind professionelle Befestigungen erforderlich; Lockerung oder Verschiebung ist zu vermeiden. Hochfrequente Messungen reagieren besonders empfindlich auf die Befestigung, daher ist die Schraubbefestigung vorzuziehen.

1. **Schraubbefestigung (empfohlen):** Lagergehäuse anbohren, Gewinde schneiden und den Sensor verschrauben — am genauesten für hochfrequente Messungen.
1. **Magnetfuß (abnehmbar):** Ohne Bearbeitung — für temporäre Überwachung oder wenn nicht gebohrt werden kann.

#### 4.2.4 Hinweise zur Montage

- Oberfläche vor der Montage von Öl und Schmutz reinigen, um eine instabile Befestigung oder verfälschte Daten zu vermeiden.
- Sensoren nicht auf Schweißnähten, Abdeckungen oder unebenen Flächen montieren.
- Nach der Montage in der Plattform prüfen, ob alle 3 Messpunkte Daten liefern und die V/A/H-Richtungen mit dem 3D-Modell übereinstimmen.

## 5. Software-Bedienungsanleitung {#software-guide}

### 5.1 Überblick über die Oberfläche

Nach der Anmeldung bietet das Benutzermenü oben rechts: Alarmverwaltung, Verwaltung von Benachrichtigungsereignissen, Diagnosebericht, Schwingungsstandards, Datenversorgungsstatus, Passwort zurücksetzen, Produktkatalog, Benutzerhandbuch, LINE-Benachrichtigungsgruppe beitreten, helles / dunkles Design sowie die Sprachwahl (traditionelles Chinesisch, vereinfachtes Chinesisch, Englisch, Deutsch). Die Glocke öffnet das Benachrichtigungszentrum mit den neuesten Alarmen.

Innerhalb eines Standorts wechseln Sie oben zwischen **Virtuelle Anlage (3D · LIVE)** und **Digitales Dashboard (DATA)**. Die Dashboard-Reiter sind Übersicht, Anlagenübersicht, Trends, KI-Vorhersage, Expertensystem, Audioanalyse, Ventilatorakte, Wartung, Lager und Budgetanalyse.

### 5.2 Kartenmodus

![Kartenmodus](../../assets/images/ui/de/map-plant.jpg)

1. Die Standortliste links zeigt alle Standorte mit Anzahl der Ventilatoren; das Suchfeld filtert.
1. Oben rechts zwischen **Google Maps**, **3D-Satellit** und **Tencent Maps** wechseln; „Beschriftung anzeigen“ blendet die Standortnamen ein.
1. Die Farbe der Markierung zeigt den Zustand: Rot = Anomalie, Grau = Gerät offline, Grün = alles normal; die Zahl ist die Anzahl der Ventilatoren.
1. Einen Standort wählen, um Spitzenwert und Trend jedes Ventilators in der Karte unten zu sehen; mit ➤ den Standort öffnen.

### 5.3 Virtuelle Anlage (Digitaler Zwilling)

![Virtuelle Anlage](../../assets/images/ui/de/twin-3d-overview.jpg)

Die virtuelle Anlage zeigt das Dachventilatorsystem in 3D:

- **Ventilatorleiste oben**: Gesundheitswert und FU-Frequenz jedes Ventilators, farblich nach Zustand; „Alle starten / Alle stoppen“ sowie Voll- / Transparentansicht.
- **Strömungspartikel**: Richtung = Luftrichtung, Geschwindigkeit und Schweiflänge = Luftgeschwindigkeit, Farbe = Druck (Blau = Saugseite, Grau = Atmosphäre, Rot = Druckseite); Partikeldichte und Querschnittsangaben = Volumenstrom (CMM).
- **Navigation**: Mausrad zum Zoomen, Ziehen zum Drehen; „Begehen“, „Akustikkarte“ und „Tour starten“ unten rechts siehe 5.3.1–5.3.3.

![Virtuelle Anlage Nahansicht](../../assets/images/ui/de/twin-3d-closeup.jpg)

In der Nahansicht zeigt jeder Ventilator sein FU-Panel: Betriebsfrequenz, Wellendrehzahl, EIN/AUS sowie V/A/H-Schwingung und Temperatur je Messpunkt.

![Virtuelle Anlage Seitenansicht](../../assets/images/ui/de/twin-3d-side.jpg)

Ein Klick auf „Überwachungspanel“ öffnet das Einzelpanel, und die Kamera fährt zum Ventilator:

![Überwachungspanel](../../assets/images/ui/de/fan-panel-spectrum.jpg)

- **Live-Diagnose**: Spektrum, Audioanalyse, KI-Vorhersage, Expertendiagnose, Abstimmung, Prognose, Trend.
- **Anlagenakte**: Spezifikation, Herstellerkennlinie, Schwingungshistorie, Wartung, Ersatzteile, Kosten-ROI, Alarme.
- **Spektrum**: 9 Diagramme für 3 Messpunkte × V/A/H; Band (10–500 Hz / voller Bereich) und Datentyp (VELFFT_HIGH, VELFFT_LOW, ACCFFT, DEMODACC, WAVEFORM) umschaltbar. Motorwelle, lüfter- und motorseitiges Lager, Schaufelpass- und Netzfrequenz werden anhand der Herstellerdaten markiert.
- **Arbeitsauftrag**: Oben rechts im Panel direkt einen Arbeitsauftrag für diesen Ventilator anlegen.

#### 5.3.1 Begehen

![Begehen](../../assets/images/ui/de/twin-walk.jpg)

„Begehen“ unten rechts startet den Rundgang als Techniker über das Dach; „Begehen beenden“ oben rechts oder Esc beendet ihn.

- **Bewegung**: W/S oder ↑/↓ vor und zurück, A/D oder ←/→ drehen, Q/E seitwärts, Umschalt gedrückt halten zum Laufen; FU-Panels und Schaltflächen direkt mit der Maus anklicken.
- **Ansicht**: Mit V oder den Schaltflächen oben rechts zwischen Ego- und Verfolgerperspektive wechseln; Schall und Messwerte beziehen sich auf den Standort des Technikers.
- **Inspektionsliste**: Links stehen die zu prüfenden Ventilatoren mit Gesundheitswert, Frequenz und Entfernung. Einen als Ziel wählen und dem Lichtstrahl folgen; 3 Sekunden neben dem Ventilator stehen markiert ihn als geprüft.
- **Schallpegelmesser**: Zeigt den Pegel (dB) am aktuellen Standort; mit Kopfhörern ist die Schallrichtung hörbar.
- **CFD-Bahnen / Schallwolke**: Strömungsbahnen oder Schallverteilung beim Begehen einblenden.
- **Minikarte**: Die Draufsicht oben rechts zeigt Standort und Ventilatornummern.

#### 5.3.2 Akustikkarte

![Akustikkarte](../../assets/images/ui/de/twin-acoustic.jpg)

„Akustikkarte“ unten rechts öffnet das Panel „Das Dach hören“ mit vier Registerkarten: Schallkarte, Abhören, Beschwerde-Wiedergabe und unbekannte Quellen.

- **Schallwolke**: Die Wolke zeigt, wie weit und wie laut der Schall reicht – bis 60 m über das Gebäude hinaus; Farben von 40 bis 90 dB(A). Umschaltbar zwischen „Lagergeräusch“ und „Grenzlärm“.
- **Grenzwert**: Die magentafarbene Linie ist die Grenzwertlinie, standardmäßig 60 dB(A), per Schieberegler einstellbar; die Wolke erscheint nur oberhalb des Grenzwerts.
- **Gebäudeumfeld**: Maximalwert je Seite 1 m vor der Außenwand in Dachhöhe, Entfernung, ab der der Grenzwert unterschritten wird, und Hauptverursacher; Bodenwerte (Ohrhöhe) in 10 / 25 / 50 / 100 m werden getrennt aufgeführt.
- **Punktmessung**: Nach dem Aktivieren Dach, Wand, Leitung oder Boden außerhalb des Gebäudes anklicken – wie mit einem Schallpegelmesser 1,5 m über dem Boden.
- **Anhören**: Array-Mikrofon (zwischen den beiden Lagern) und Einzelmikrofon (Kaminaustritt) abspielen und alle sieben Ventilatoren vergleichen.

> Die Mikrofone sind nicht schalldruckkalibriert; die dB-Werte sind Schätzwerte und im Panel als „unkalibriert / Richtwert“ gekennzeichnet.

#### 5.3.3 Tour starten

![Geführte Tour](../../assets/images/ui/de/twin-tour.jpg)

„Tour starten“ unten rechts führt in 9 Schritten automatisch durch die Kernfunktionen. „Zurück“, „Weiter“ oder „Tour überspringen“ sind jederzeit möglich:

| Schritt | Inhalt |
| --- | --- |
| 1 | Anlagenübersicht: alle 7 Ventilatoren auf einem Bildschirm |
| 2 | Ventilator wählen; die Kamera fährt hin und öffnet das Überwachungspanel |
| 3 | Ein simulierter Lagerschaden wird eingespielt; die KI-Vorhersage zeigt sinkenden Gesundheitswert und Anomaliesignal |
| 4 | Die Expertendiagnose lokalisiert das Lager; die Kamera fährt zum Bauteil und gibt eine Empfehlung |
| 5 | Arbeitsauftrag per Klick, Anlage, Fehlerart und empfohlene Maßnahme werden übernommen |
| 6 | Digitales Dashboard: Verfügbarkeit, Wartungskosten im Monat, offene Arbeitsaufträge, mittlere Reparaturzeit |
| 7 | Wartungshistorie: Arbeitsaufträge mit Diagnose, Teilen, Arbeitszeit und Personal verknüpft |
| 8 | Wartungskostenkurve über 12 Monate |
| 9 | Ende der Tour; erneut abspielbar |

Der Fehler in der Tour ist simuliert; ein Schritt zurück stellt den Normalzustand wieder her.

### 5.4 Digitales Dashboard

#### 5.4.1 Übersicht

![Übersicht](../../assets/images/ui/de/dash-overview.jpg)

Die Wartungsübersicht zeigt offene Arbeitsaufträge, Lagerwarnungen, Wartungskosten des Monats und Ventilatoren mit niedrigem Gesundheitswert sowie die Wartungskosten der letzten 12 Monate. „ERP-Sync“ oben rechts synchronisiert die ERP-Daten des Herstellers bei Bedarf.

#### 5.4.2 Anlagenübersicht

![Anlagenübersicht](../../assets/images/ui/de/dash-devices.jpg)

Die Ventilatoren werden nach ISO 10816-3 in Level 1 (sofort abschalten, > 7,1 mm/s), Level 2 (Reparatur einplanen, 4,5–7,1 mm/s), Level 3 und Level 4 eingeteilt. Jede Karte zeigt Gesundheitswert, Schwingung, Frequenz und die drei wahrscheinlichsten Fehler aus der Abstimmung von KI-, Audio- und Expertenanalyse; „Arbeitsauftrag“ startet den Einsatz. Karten lassen sich per Drag & Drop manuell umstufen.

#### 5.4.3 Trends

![Trends](../../assets/images/ui/de/dash-trends.jpg)

1. **Hotspots finden**: In der Schwingungs-Heatmap nach orange-roten Zeilen suchen — je dunkler, desto schwerer die Stufe nach ISO 10816-3.
1. **Ventilator wählen**: Zeile oder Karte anklicken; die Diagramme darunter werden aktualisiert.
1. **Bewerten und beauftragen**: Mehrkanal-Trends (welcher Punkt, welche Richtung) mit der gewichteten KI-Abstimmung vergleichen und den Auftrag festlegen.

![Trenddetails](../../assets/images/ui/de/dash-trends-detail.jpg)

Einzeltrends lassen sich als „Schwingung mm/s“ oder „KI-Bewertung“ anzeigen; rote gestrichelte Linien markieren Korrekturereignisse.

### 5.5 Expertendiagnose

![Expertensystem](../../assets/images/ui/de/expert-system.jpg)

Das Expertensystem prüft 16 Fehlerregeln (ISO 10816-3 / VDI 3834) für jeden Ventilator. Die Karten oben zeigen Zone und Anzahl ausgelöster Regeln. Nach Auswahl eines Ventilators stehen links die ausgelösten Regeln mit Kategorie, Prüfmethode, Empfehlung und Auslöseprotokoll, rechts die Treffer der letzten 16 Wochen.

Auch im Überwachungspanel der virtuellen Anlage gibt es den Reiter „Expertendiagnose“ mit dem Status aller 16 Regeln:

![Expertendiagnose im Überwachungspanel](../../assets/images/ui/de/fan-panel-expert.jpg)

### 5.6 Fehler-Wissensdatenbank

![Fehler-Wissensdatenbank](../../assets/images/ui/de/knowledge-base.jpg)

Ein Klick auf „Problem anzeigen“ bei einer Anomalie öffnet rechts die Experten-Wissensdatenbank:

- **Erkennung**: Merkmale im Spektrum oder in der Phase.
- **Mögliche Ursachen**: z. B. Staub auf den Schaufeln, Korrosion oder Verschleiß, Fremdkörper.
- **Folgen bei Nichtbehandlung**: z. B. beschleunigter Lagerverschleiß, Laufradbruch.
- **Manuelle Prüfung**: Bestätigung vor Ort mit Schwingungsanalysator und Sichtprüfung.
- **Reparatur** und **Wartungsempfehlung**.

Gleichzeitig hebt das 3D-Modell das betroffene Bauteil hervor.

### 5.7 KI-Vorhersage

![KI-Vorhersage](../../assets/images/ui/de/ai-prediction.jpg)

- **Gesundheitswert**: 0–100, höher ist besser (≥ 85 gesund, 50–85 beobachten, < 50 Gefahr).
- **Trendsteigung**: Lineare Regression über die letzten 13 Wochen.
- **Restlebensdauer (RUL)**: Zeit, bis der Gesundheitswert hochgerechnet ≤ 50 erreicht; der schattierte Bereich ist das 80-%-Konfidenzintervall.

![Fehlerwahrscheinlichkeit](../../assets/images/ui/de/ai-fault-probability.jpg)

- **Fehlerwahrscheinlichkeit**: Fusion aus Schwingung, Audio und Regeln für 16 Fehler (≥ 60 % hohes Risiko, 30–60 % Achtung, < 30 % normal).
- **KI-Konfidenz über die Zeit**: Ein CNN mit Residuennetz schätzt die tägliche Konfidenz für 22 Anomalieklassen; die Top 6 werden angezeigt.
- **6-Monats-Ausfallmatrix**: Wahrscheinlichkeit, dass der Gesundheitswert jedes Ventilators in den nächsten 6 Monaten unter 50 fällt.

Der Reiter „KI-Vorhersage“ im Überwachungspanel zeigt die Fehlerwahrscheinlichkeiten eines Ventilators:

![KI-Vorhersage im Überwachungspanel](../../assets/images/ui/de/fan-panel-ai.jpg)

### 5.8 Herstellerakte

![Ventilatorakte](../../assets/images/ui/de/equipment-history.jpg)

Die Ventilatorakte stammt aus dem ERP des Herstellers und listet OC-Code, Ventilator-ID, Typ, Motor, Fertigungsfortschritt, Zustand, letzte Reparatur, geplante Reparatur und Anzahl der Einträge. Ein Klick auf den OC-Code öffnet die Einzelakte:

![Einzelakte](../../assets/images/ui/de/equipment-record-detail.jpg)

Die Einzelakte zeigt Gesundheitswert, dreifarbige Leuchte, Live-Mehrkanalschwingung, **Fertigungsfortschritt · Werksakte** (Lackierung, Bearbeitung, Montage, Werksprüfung, Lager, Versand), Leistung, Polzahl / Frequenz, Volumenstrom, statischen Druck, Laufraddurchmesser, Werkstoff, Antriebsart und 28 Monate Schwingungshistorie.

Der Reiter „Spezifikation“ im Überwachungspanel listet die vollständigen Herstellerdaten (Motor, Leistung, Laufrad, Gehäuse, Welle, Lager, Antrieb, Grundrahmen, Beschichtung, Zubehör und Werksprüfung):

![Herstellerspezifikation](../../assets/images/ui/de/fan-panel-spec.jpg)

### 5.9 Lückenlose Wartungshistorie

![Arbeitsaufträge](../../assets/images/ui/de/maintenance-workorders.jpg)

Der Reiter „Wartung“ hat vier Unterreiter:

- **Arbeitsaufträge**: Spalten für Level 1 dringend (innerhalb 24 h), Level 2 terminiert (innerhalb 7 Tagen) und Level 3 geplant; anlegen, bearbeiten, löschen und drucken; Karten per Drag & Drop umpriorisieren; der Status folgt automatisch dem Auftragsablauf.
- **Wartungsprotokolle**: Abgeschlossene Aufträge mit Auftragsnummer, Kunde, Ventilator-ID, Art, Servicedatum, ausführender Einheit und Status.
- **Service-Teams** und **Terminplanung**.

![Wartungsprotokolle](../../assets/images/ui/de/maintenance-records.jpg)

Die Einzelakte zeigt außerdem geplante vorbeugende Tauschmaßnahmen mit Kosten sowie die vollständige Wartungshistorie des Ventilators:

![Wartungshistorie des Ventilators](../../assets/images/ui/de/equipment-record-maintenance.jpg)

### 5.10 Herstellerkennlinien

![Herstellerkennlinie](../../assets/images/ui/de/fan-panel-performance.jpg)

Unter „Herstellerkennlinie“ im Überwachungspanel stehen die Kennlinien für statischen Druck (Pa) und Wellenleistung (kW) ab Werk mit:

- **Auslegungspunkt** (rot): z. B. 1.333,33 CMM / 2.500 Pa (1.190 min⁻¹).
- **Aktueller Betriebspunkt** (grün): aus der aktuellen Drehzahl geschätzt.

Entfernt sich der Betriebspunkt vom optimalen Bereich um den Auslegungspunkt, sinkt der Wirkungsgrad und die Schwingung steigt. Häufige Ursachen sind Staub auf dem Laufrad, zu straffe oder zu lockere Riemen, falsche Schmierung und Laständerungen. Die Kurve ist die Auslegungskennlinie des Herstellers, keine Messung vor Ort.

### 5.11 Benachrichtigungs- & Alarmeinstellungen

#### Vierstufige Alarme

Je schwerer die Warnung, desto häufiger werden Daten übertragen und desto höher die Benachrichtigungsebene. Beispiel einer Alarmstaffelung; die tatsächlichen Grenzwerte werden je Ventilatortyp und Schwingungsstandard festgelegt (siehe „Schwingungsstandards“ unten):

| **Stufe** | **Schwingung RMS** | **oder Lagertemp.** | **Übertragung** | **Benachrichtigt** | **Empfohlene Maßnahme** |
|---|---|---|---|---|---|
| Level 1 Notfall | ≥ 8,9 mm/s | ≥ 95 °C | Alle 10 min | + Bereichsleitung | Sofort abschalten; Herstellertechniker repariert vor Ort nach Standardarbeitsanweisung |
| Level 2 Gefahr | ≥ 7,1 mm/s | ≥ 85 °C | Alle 20 min | + Abteilungsleitung | Ersatzteile bereit, Stillstand planen, Lager nach Standardarbeitsanweisung tauschen |
| Level 3 Warnung | ≥ 4,5 mm/s | ≥ 75 °C | Alle 30 min | + Gruppenleitung | Prüfung vor Ort, nachschmieren, Instandsetzung planen |
| Level 4 Beobachtung | ≥ 2,3 mm/s | ≥ 65 °C | Alle 40 min | LINE-Push + diensthabender Anlageningenieur | Trend verfolgen; Schmierung beim Rundgang prüfen |
| Normal | < 2,3 mm/s | < 65 °C | Alle 60 min | Systemprotokoll, Trendverfolgung | Weiter überwachen |

Die Diagnose erfolgt in drei Ebenen:

1. **Systemdiagnose**: Expertenregeln und maschinelles Lernen prüfen sich gegenseitig; Schwingung oder Temperatur über Grenzwert erhöht die Stufe.
1. **Online-Prüfung durch den Hersteller**: Schwingungsanalysten des Herstellers prüfen die Spektren aus der Ferne.
1. **Präzisionsmessung vor Ort**: Nach Bestätigung online misst der Hersteller mit einem VibXpert II vor Ort, bevor das Reparaturteam übernimmt.

![Drei Diagnoseebenen](../../assets/images/ui/flow-diagnosis-layers-de.svg)

#### Alarmverwaltung & Benachrichtigungen

![Alarmverwaltung](../../assets/images/ui/de/alarm-management.jpg)

- **Alarmverwaltung**: Für jeden Ventilator werden Schwingungsgrenzwert (ISO-10816-3-Klasse und Bereich) und Temperaturschema angezeigt. Ereignisse werden als Beobachtung, Warnung, Gefahr, Abschaltung, Temperaturanomalie, Offline und Erdbeben eingestuft; aufgeklappt zeigen sie die Werte je Messpunkt und den Statuswechsel.
- **Verwaltung von Benachrichtigungsereignissen**: Ereignisse nach Geräte-ID, Typ, Kategorie, Status und Datum filtern, E-Mail-Versand festlegen und gesammelt löschen.
- **LINE-Benachrichtigungsgruppe beitreten**: Im Benutzermenü „Line-Benachrichtigungsgruppe beitreten“ wählen und den Anweisungen folgen, um Stufenalarme zu erhalten.

![LINE-Benachrichtigungsgruppe](../../assets/images/ui/line-notify.png){: width="320"}

Jede Meldung enthält Alarmstufe, Anlagenname, Kunde (Standort), Seriennummer, Zeitpunkt der Anomalie, V/A/H-Schwingung (mm/s) und Temperatur (°C) an Lüfterseite S1 und Motorseite S2 sowie die Bewertungskriterien für Schwingung und Temperatur (z. B. ISO 10816-3 Class II, ≥ 65 °C).

![Schwingungsstandards](../../assets/images/ui/de/vibration-standards.jpg)

- **Schwingungsstandards**: Grenzwerte werden als Schemata verwaltet. Änderungen gelten sofort und wirken auf Statusanzeige und Alarme aller Geräte mit diesem Schema; Schemata lassen sich neu anlegen oder über eine externe API importieren.

| **Schema** | **Normal** | **Beobachtung** | **Warnung** | **Gefahr** |
|---|---|---|---|---|
| ISO_10816_3_I | 0–1,4 | 1,4–2,8 | 2,8–4,5 | ≥ 4,5 |
| ISO_10816_3_II | 0–2,3 | 2,3–4,5 | 4,5–7,1 | ≥ 7,1 |
| ISO_10816_3_III | 0–3,5 | 3,5–7,1 | 7,1–11 | ≥ 11 |

Werte in mm/s. Standard-Temperaturschema: normal < 65 °C, Beobachtung 65–75 °C, Warnung 75–85 °C, Gefahr 85–95 °C, Notfall ≥ 95 °C.

- **Datenversorgungsstatus**: Datenquelle und letzter Datenzeitpunkt jedes Sensors. Grün = letzter Wert innerhalb von 10 Minuten, Gelb = vor 10–60 Minuten, Rot = seit über 60 Minuten keine Daten oder innerhalb von 30 Tagen gar keine; das Backend prüft alle 5 Minuten.

### 5.12 Diagnosebericht

![Diagnosebericht](../../assets/images/ui/de/report-overview.jpg)

Im Benutzermenü „Diagnosebericht“ wählen, dann Unternehmen, Standort, Jahr und Monat festlegen: Der Monatsbericht zeigt überwachte Geräte, Gesamtbetriebsstunden, Alarme des Monats sowie Geschwindigkeits-RMS und Datenquelle je Ventilator. „Schwingungsdatenquelle“ oben rechts wechselt die Quelle, „Bericht drucken“ erzeugt ein PDF.

![Trends im Diagnosebericht](../../assets/images/ui/de/report-trend.jpg)

Der Bericht enthält außerdem den monatlichen Geschwindigkeits-RMS-Trend, Alarmstatistik, KI-Gesundheitsprognose, Ergebnisse des Expertensystems und empfohlene Wartungsmaßnahmen.

---

## 6. Software-Fehlerbehebung {#troubleshooting}

#### 6.1 Anmeldung nicht möglich

- **Netzwerkproblem**: Prüfen, ob Computer oder Smartphone die Plattformadresse erreichen.
- **Falsches Konto oder Passwort**: Passwort vom Administrator zurücksetzen lassen.
- **Wartung oder Serverproblem**: Später erneut versuchen oder den technischen Support kontaktieren.

---

#### 6.2 Verzögerte oder fehlerhafte Datenaktualisierung

- **Sensor offline**: Letzte Übertragung auf der Seite „Datenversorgungsstatus“ prüfen; Batteriestand und Befestigung kontrollieren.
- **Schlechtes Signal**: Sichtverbindung zwischen Sensor und Access Point prüfen (innerhalb von 150 m).
- **Server- oder Netzwerkproblem**: Kabel zwischen PC Station, UCG-Ultra und Switch prüfen und in UniFi Network kontrollieren, ob die Access Points online sind.

---

#### 6.3 Virtuelle Anlage lädt langsam

- Das 3D-Modell wird beim ersten Aufruf geladen; warten, bis „Anlagenmodell wird geladen“ abgeschlossen ist.
- Aktuellen Chrome oder Edge mit aktivierter Hardwarebeschleunigung verwenden.

---

#### 6.4 Keine LINE-Benachrichtigungen

- Prüfen, ob Sie der LINE-Benachrichtigungsgruppe über das Benutzermenü beigetreten sind.
- Empfänger und Ereigniseinstellungen unter „Verwaltung von Benachrichtigungsereignissen“ prüfen.

## 7. Technischer Support & Kontakt {#support}

📞 D-SENG Technischer Support: 03-5550718

📠 Fax: 03-5550918

📍 Adresse: 3F., No. 68, Ln. 269, Sec. 1, Huanbei Rd., Zhubei City, Hsinchu County 302, Taiwan

🌐 Offizielle Website: [https://d-seng.com.tw](https://d-seng.com.tw/){:target="_blank" rel="noopener noreferrer"}

📩 E-Mail: service@d-seng.com.tw
