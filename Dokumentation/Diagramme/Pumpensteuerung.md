# Ablaufdiagramm – Automatische Pumpensteuerung

```mermaid
flowchart TD
    A([Systemstart]) --> B{Automatikbetrieb aktiv?}
    B -- Nein --> C[Warten auf Betriebsfreigabe]
    C --> B
    B -- Ja --> D{Tankfüllstand ausreichend?}
    D -- Nein --> E[Trockenlaufschutz aktivieren]
    E --> F[Pumpenbetrieb sperren]
    F --> B
    D -- Ja --> G{Hauptpumpe betriebsbereit?}
    G -- Ja --> H[Hauptpumpe starten]
    G -- Nein --> I{Reservepumpe betriebsbereit?}
    I -- Ja --> J[Reservepumpe starten]
    I -- Nein --> K[Störmeldung ausgeben]
    H --> L[Prozesswerte überwachen]
    J --> L
    L --> M{Pumpenstörung?}
    M -- Ja --> N[Umschaltung prüfen]
    N --> G
    M -- Nein --> O[Weiterbetrieb]
    O --> L
