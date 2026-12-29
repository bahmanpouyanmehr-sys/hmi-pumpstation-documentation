# HMI-Tag-Zuordnung – Pumpstation

## 1. Prozessanzeigen

| HMI-Element | PLC-Variable | Funktion |
|---|---|---|
| Tankfüllstand | LT101_Level | Anzeige des Füllstands in % |
| Systemdruck | PT101_Pressure | Anzeige des Drucks in bar |
| Aktive Hauptpumpe | ActivePump | Anzeige der ausgewählten Pumpe |

## 2. Pumpenstatus

| HMI-Element | PLC-Variable | Funktion |
|---|---|---|
| P-101 Betriebsanzeige | P101_Run | Anzeige des Betriebszustands |
| P-101 Bereitschaft | P101_Ready | Anzeige der Betriebsbereitschaft |
| P-101 Störung | P101_Fault | Anzeige einer Störung |
| P-101 Betriebsstunden | P101_Runtime | Anzeige der Betriebsstunden |
| P-102 Betriebsanzeige | P102_Run | Anzeige des Betriebszustands |
| P-102 Bereitschaft | P102_Ready | Anzeige der Betriebsbereitschaft |
| P-102 Störung | P102_Fault | Anzeige einer Störung |
| P-102 Betriebsstunden | P102_Runtime | Anzeige der Betriebsstunden |

## 3. Bedienfunktionen

| HMI-Element | PLC-Variable | Funktion |
|---|---|---|
| Automatikbetrieb | AutoMode | Auswahl Automatikbetrieb |
| Handbetrieb | ManualMode | Auswahl Handbetrieb |
| Start P-101 | P101_StartCmd | Startanforderung |
| Stopp P-101 | P101_StopCmd | Stoppanforderung |
| Start P-102 | P102_StartCmd | Startanforderung |
| Stopp P-102 | P102_StopCmd | Stoppanforderung |

## 4. Alarmanzeigen

| HMI-Element | PLC-Variable | Funktion |
|---|---|---|
| Niedriger Füllstand | LowLevelAlarm | Warnanzeige |
| Kritisch niedriger Füllstand | TankLowLow | Anzeige der Schutzabschaltung |
| Störung P-101 | P101_Fault | Störungsanzeige |
| Störung P-102 | P102_Fault | Störungsanzeige |
| Startzeitüberschreitung P-101 | P101_StartTimeout | Anzeige einer Startzeitüberschreitung |
| Startzeitüberschreitung P-102 | P102_StartTimeout | Anzeige einer Startzeitüberschreitung |
| Niedriger Systemdruck | LowPressureAlarm | Warnanzeige |
| Hoher Systemdruck | HighPressureAlarm | Störungsanzeige |

## 5. Pumpenwechsel und Priorisierung

| HMI-Element | PLC-Variable | Funktion |
|---|---|---|
| Priorität nächste Pumpe | NextPumpPriority | Anzeige der nächsten Pumpenpriorität |
| Umschaltstrategie | PumpSwitchStrategy | Anzeige der ausgewählten Umschaltstrategie |
| Pumpenwechsel aktiv | PumpSwitchActive | Anzeige eines laufenden Pumpenwechsels |
| Betriebsstundenprüfung fällig | RuntimeCheckDue | Anzeige der fälligen Betriebsstundenprüfung |

## 6. Hinweis

Die Zuordnung beschreibt das geplante HMI-Konzept.

Start- und Stoppanforderungen werden von der SPS unter Berücksichtigung der Freigaben und Verriegelungen verarbeitet.

Die tatsächliche Kommunikation mit einer SPS ist noch nicht implementiert.
