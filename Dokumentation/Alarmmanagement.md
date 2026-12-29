# Alarmmanagement – Pumpstation

## 1. Alarmkonzept

Das Alarmmanagement dient zur Erkennung und Anzeige kritischer Prozesszustände.

## 2. Alarmdefinitionen

| Alarm-ID | Bedingung | Priorität | Reaktion |
|---|---|---|---|
| A001 | Tankfüllstand unter Warnschwelle | Niedrig | Warnmeldung |
| A002 | Tankfüllstand unter kritischer Schwelle | Hoch | Pumpenstopp |
| A003 | Störung P-101 | Hoch | Umschaltung auf P-102, sofern betriebsbereit |
| A004 | Störung P-102 | Hoch | Umschaltung auf P-101, sofern betriebsbereit |
| A005 | Systemdruck zu niedrig | Niedrig | Warnmeldung |
| A006 | Systemdruck zu hoch | Hoch | Störmeldung |
| A007 | Startzeitüberschreitung P-101 | Hoch | Start abbrechen und Störmeldung |
| A008 | Startzeitüberschreitung P-102 | Hoch | Start abbrechen und Störmeldung |

## 3. Alarmzustände

- Aktiv
- Quittiert
- Behoben

## 4. Alarmquittierung

Die Quittierung bestätigt, dass der Bediener den Alarm wahrgenommen hat.

Die Quittierung beseitigt nicht automatisch die Störungsursache.

## 5. Alarmhistorie

Alle relevanten Alarme sollen mit Datum und Uhrzeit protokolliert werden.

## 6. Projektstatus

Die Alarmdefinitionen sind konzeptionell.

Grenzwerte und Reaktionen müssen vor einer realen Anwendung technisch geprüft werden.
