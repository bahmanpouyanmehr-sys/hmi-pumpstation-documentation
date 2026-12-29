# Ablaufdiagramm – Pumpenpriorisierung und Störungsumschaltung

```mermaid
flowchart TD
    A([Automatikbetrieb]) --> B{Störung der aktiven Pumpe?}

    B -- Nein --> C{24-Stunden-Prüfung fällig?}
    C -- Nein --> D[Aktuelle Pumpe weiter betreiben]
    C -- Ja --> E[Betriebsstunden vergleichen]
    E --> F[Priorität für nächste Pumpenauswahl festlegen]
    F --> D

    B -- Ja --> G[Reservepumpe auswählen]
    G --> H{Pumpe betriebsbereit und freigegeben?}

    H -- Nein --> I[Störmeldung ausgeben und Pumpenbetrieb sperren]
    H -- Ja --> J{Umschaltstrategie auswählen}

    J -- Variante A --> K[Reservepumpe starten]
    K --> L{Betriebsrückmeldung innerhalb der Startzeit?}
    L -- Ja --> M[Bisherige Pumpe stoppen]
    L -- Nein --> N{Bisherige Pumpe störungsfrei und freigegeben?}
    N -- Ja --> O[Bisherige Pumpe weiter betreiben und Störmeldung ausgeben]
    N -- Nein --> I

    J -- Variante B --> P[Bisherige Pumpe stoppen]
    P --> Q[Reservepumpe starten]
    Q --> R{Betriebsrückmeldung innerhalb der Startzeit?}
    R -- Ja --> T[Pumpenwechsel erfolgreich]
    R -- Nein --> I

    M --> T
    D --> U[Wechselbetrieb überwachen]
    O --> U
    T --> V[Betriebsstunden erfassen]
    V --> U
    I --> U
    U --> B

```
