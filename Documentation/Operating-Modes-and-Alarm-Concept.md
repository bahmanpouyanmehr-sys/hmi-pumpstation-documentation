# Betriebsarten- und Alarmkonzept – Industrielle Pumpstation

## 1. Zweck und Geltungsbereich

Dieses Dokument beschreibt ein konzeptionelles Bedien- und Alarmverhalten für eine Pumpstation mit zwei Pumpen und einem Wassertank. Es ergänzt die Projektübersicht und dient als Grundlage für eine spätere SPS- und HMI-Implementierung.

**Wichtiger Hinweis:** Die beschriebenen Funktionen sind ein Entwurf. Grenzwerte, Zeitverzögerungen, Verriegelungen und Schutzmaßnahmen müssen anhand der realen Anlage, der Prozessdaten und der geltenden Normen festgelegt und validiert werden.

## 2. Betriebsarten

### 2.1 Aus (Off)
- Automatische Startanforderungen sind deaktiviert.
- Laufende Pumpen werden über die vorgesehene Steuerungssequenz gestoppt.
- Störungs- und Prozessalarme bleiben sichtbar.
- Ein Wechsel in eine andere Betriebsart darf keine unerwartete automatische Wiederanlaufbewegung auslösen.

### 2.2 Handbetrieb (Manual)
- Der Bediener kann Pumpe 1 oder Pumpe 2 einzeln anfordern.
- Vor einer Startfreigabe müssen die projektierten Betriebsbedingungen erfüllt sein.
- Rückmeldungen wie „Motor läuft“, „Motorschutz ausgelöst“ und „Störung“ werden separat angezeigt.
- Handbetrieb darf Schutzfunktionen und sicherheitsbezogene Abschaltungen nicht überbrücken.

### 2.3 Automatikbetrieb (Auto)
- Die Steuerung fordert Pumpen abhängig vom Tankfüllstand bzw. Prozessbedarf an.
- Eine Wechselstrategie kann die Betriebsstunden beider Pumpen ausgleichen.
- Bei Ausfall oder fehlender Betriebsrückmeldung einer Pumpe kann – sofern Prozess und Auslegung es erlauben – die zweite Pumpe angefordert werden.
- Start- und Stoppgrenzen sowie Hysterese sind projektspezifisch zu definieren, um häufiges Takten zu vermeiden.

## 3. Pumpenstatus auf der HMI

Für jede Pumpe sollten mindestens folgende Zustände eindeutig dargestellt werden:

| Status | Bedeutung |
| --- | --- |
| Bereit | Keine erkannte Störung; Startbedingungen erfüllt |
| Startanforderung | Steuerung fordert den Start an |
| Läuft | Betriebsrückmeldung ist vorhanden |
| Stoppanforderung | Steuerung fordert den Stopp an |
| Gesperrt | Eine projektspezifische Freigabebedingung fehlt |
| Störung | Eine Störmeldung liegt an |
| Kommunikation gestört | Rückmeldung oder Kommunikation ist nicht verfügbar |

Die HMI sollte Befehle, Rückmeldungen und tatsächliche Prozesswerte visuell unterscheiden.

## 4. Alarmkonzept

Alarme sollen eine klare Ursache und eine geeignete Bedienerreaktion vermitteln.

| Alarm | Mögliche Erkennung | Vorgesehene Bedienerinformation |
| --- | --- | --- |
| Tankfüllstand hoch | Messwert über projektiertem Grenzwert | Prozesszustand prüfen |
| Tankfüllstand niedrig | Messwert unter projektiertem Grenzwert | Zulauf und Sensor prüfen |
| Pumpenstörung | Motorschutz- oder Störmeldung | Betroffene Pumpe prüfen |
| Start fehlgeschlagen | Keine Lauf-Rückmeldung innerhalb der projektierten Zeit | Antrieb und Rückmeldung prüfen |
| Druck außerhalb des Bereichs | Druckmesswert außerhalb der Grenzwerte | Hydraulik und Sensorik prüfen |
| Sensorfehler | Ungültiges Signal oder Diagnosemeldung | Sensor und Verdrahtung prüfen |
| Kommunikationsfehler | Kommunikationsüberwachung meldet Ausfall | Verbindung und Teilnehmer prüfen |

Grenzwerte, Prioritäten, Verzögerungen und Quittierbedingungen sind in einer separaten Alarm- und I/O-Liste festzulegen.

## 5. Alarmanzeige und Quittierung

- Aktive Alarme müssen mit Zeitstempel, Klartext und Priorität angezeigt werden.
- Eine Quittierung bestätigt die Kenntnisnahme; sie beseitigt nicht automatisch die Alarmursache.
- Nicht behobene Alarme bleiben als aktiv erkennbar.
- Historische Alarme sollen mit Zeitstempel und Statuswechsel nachvollziehbar sein.
- Alarmtexte sollen Ursache und erste sinnvolle Prüfhandlung beschreiben.

## 6. Betriebsstundenerfassung und Pumpenwechsel

Die Betriebsstunden sollen für jede Pumpe getrennt erfasst werden. Für einen automatischen Wechselbetrieb kann die Steuerung nach einer festgelegten Laufzeit oder bei einem neuen Betriebszyklus die bevorzugte Pumpe wechseln. Die konkrete Strategie muss Verfügbarkeit, Prozessanforderungen und Wartung berücksichtigen.

## 7. HMI-Bildschirmstruktur

1. **Hauptübersicht:** Tankfüllstand, Druck, Betriebsart, Pumpenstatus und aktive Alarme.
2. **Pumpendetail:** Befehle, Rückmeldungen, Betriebsstunden und relevante Diagnoseinformationen.
3. **Alarmübersicht:** Aktive und historische Alarme, Zeitstempel und Quittierstatus.
4. **Trendanzeige:** Tankfüllstand, Druck und ausgewählte Pumpen-/Prozesssignale.

Bedienelemente sollen eindeutig beschriftet sein. Kritische Befehle benötigen eine passende Bedienlogik und dürfen nicht allein durch grafische Darstellung als sicher gelten.

## 8. Offene Engineering-Aufgaben

- I/O-Liste und Signaltypen festlegen.
- Tankfüllstands- und Druckgrenzwerte aus Prozessdaten bestimmen.
- Start-/Stopp-Hysterese und Zeitüberwachungen definieren.
- Pumpenverriegelungen und zulässige Wiederanlaufbedingungen spezifizieren.
- Alarmprioritäten und Alarmreaktionen abstimmen.
- Bedienrechte und Änderungsprotokoll festlegen.
- Steuerungslogik, HMI und Schutzfunktionen separat prüfen und validieren.

## 9. Sicherheitshinweis

Eine Standard-SPS oder ein gewöhnliches HMI ist nicht automatisch eine sicherheitsgerichtete Steuerung. Not-Halt, Personenschutz und andere sicherheitsbezogene Funktionen müssen durch eine geeignete, normgerechte Sicherheitsarchitektur umgesetzt und validiert werden. Die HMI darf sicherheitsbezogene Einrichtungen nicht ersetzen.
