# HMI-Statuslogik – Pumpstation

## 1. Priorität der Zustände

Die Anzeigepriorität ist wie folgt definiert:

1. Fault – Rot
2. Warning – Gelb
3. Running – Grün
4. Ready – Grau
5. Stopped – Dunkelgrau

## 2. Anzeigepriorität

Bei gleichzeitig auftretenden Zuständen wird der Zustand mit der höchsten Priorität angezeigt.

## 3. Pumpenstatus

| Bedingung | Anzeige |
|---|---|
| Fault = TRUE | Störung |
| Run = TRUE und Fault = FALSE | Betrieb |
| Ready = TRUE und Run = FALSE | Bereit |
| Run = FALSE und Ready = FALSE und Fault = FALSE | Gestoppt |

## 4. Ungültige Zustände

Widersprüchliche oder ungültige Signalkombinationen müssen erkannt und diagnostiziert werden.

## 5. Hinweis

Die Statuslogik ist ein konzeptioneller Entwurf.
Die Umsetzung und Validierung erfolgen später in der SPS.
