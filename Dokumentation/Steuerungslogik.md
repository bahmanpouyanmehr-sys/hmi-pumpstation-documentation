# Steuerungslogik – Pumpstation

## 1. Pumpenkonzept

Die Anlage verwendet zwei Pumpen:

- P-101: Hauptpumpe
- P-102: Reservepumpe

Beide Pumpen können abhängig von der Betriebsstrategie als aktive Pumpe eingesetzt werden.

## 2. Automatikbetrieb

Im Automatikbetrieb übernimmt die SPS die Steuerung der Pumpen.

Eine Pumpe wird abhängig von den definierten Prozessbedingungen ausgewählt und gestartet.

Vor jedem Start werden die Betriebsbereitschaft und alle erforderlichen Prozessfreigaben geprüft.

Die Startanforderung wird nur bei erfüllten Freigabebedingungen ausgeführt.

## 3. Betriebsstundenbasierte Pumpenpriorisierung

Die Betriebsstunden beider Pumpen werden kontinuierlich erfasst.

Alle 24 Stunden wird ein Vergleich der Betriebsstunden durchgeführt.

Die Pumpe mit den geringeren Betriebsstunden erhält bei der nächsten Pumpenauswahl Priorität.

Ein regulärer Pumpenwechsel erfolgt nicht automatisch allein aufgrund des 24-Stunden-Prüfintervalls.

Die aktuell aktive Pumpe bleibt in Betrieb, sofern keine Störung oder andere betriebliche Bedingung eine Umschaltung erfordert.

Bei gleichen Betriebsstunden wird die bisherige Wechselreihenfolge berücksichtigt.

Das Prüfintervall ist als konfigurierbarer Parameter vorgesehen.

## 4. Automatische Umschaltung bei Störung

Bei einer erkannten Störung der aktiven Pumpe wird eine automatische Umschaltung angefordert.

Vor dem Start der Reservepumpe werden deren Betriebsbereitschaft und alle erforderlichen Prozessfreigaben geprüft.

Die Umschaltung erfolgt abhängig von den technischen Anlagenbedingungen nach einer der folgenden Strategien:

- **Variante A – Umschaltung mit Überlappung:**

  Die Reservepumpe wird zuerst gestartet.

  Nach bestätigter Betriebsrückmeldung wird die bisher aktive Pumpe gestoppt.

  Ein gleichzeitiger Betrieb beider Pumpen ist nur zulässig, wenn die elektrischen, hydraulischen und prozesstechnischen Bedingungen dies ausdrücklich erlauben.

- **Variante B – Umschaltung ohne Überlappung:**

  Die bisher aktive Pumpe wird zuerst gestoppt.

  Anschließend wird die Reservepumpe gestartet.

Bei beiden Varianten muss die Betriebsrückmeldung innerhalb einer definierten Startzeit eintreffen.

Bei einer Startzeitüberschreitung wird die Startanforderung abgebrochen und eine entsprechende Störmeldung ausgegeben.

Bei Variante A darf die bisher aktive Pumpe nur dann weiterbetrieben werden, wenn sie störungsfrei und weiterhin betrieblich freigegeben ist.

Bei Variante B wird bei fehlgeschlagenem Start der Reservepumpe eine Störung ausgegeben und der Pumpenbetrieb bleibt gesperrt.

Ist keine Pumpe betriebsbereit, wird eine Störmeldung ausgegeben und der Pumpenbetrieb gesperrt.

## 5. Trockenlaufschutz

Bei einem kritischen Tankfüllstand wird der Pumpenbetrieb gesperrt.

Der Trockenlaufschutz bleibt sowohl im Automatikbetrieb als auch im Handbetrieb aktiv.

Eine erneute Freigabe erfolgt erst nach Erfüllung der definierten Rücksetzbedingungen.

## 6. Handbetrieb

Im Handbetrieb kann der Bediener jede Pumpe einzeln anfordern.

Alle erforderlichen Sicherheitsverriegelungen und Prozessfreigaben bleiben auch im Handbetrieb aktiv.

Eine manuelle Startanforderung darf Sicherheitsfunktionen nicht übersteuern.

## 7. Projektstatus

Die Steuerungslogik ist ein konzeptioneller Entwurf.

Zeitparameter, Grenzwerte, Umschaltsequenzen und Sicherheitsfunktionen müssen vor einer realen Anwendung technisch spezifiziert und validiert werden.
