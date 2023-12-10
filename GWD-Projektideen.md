# GWD Projektideen


## Schichtplan

Es gibt User.

User können Arbeitszeiten als Zeitblöcke erstellen
Es werden Feiertage in Deutschland abgefragt via https://www.api-feiertage.de/
An Feiertagen kann man keinen Zeitblock erstellen
Es gibt Manager.

Manager können Zeitblöcke oder Schichten erstellen
 Lohn Blöcke haben einen Studenlohn
User können sehen wie viel Sie mit Ihren Schichten  und den gegebenen Lohn Blöcken  in der Woche verdienen

Name
- “TurnusTime”
- "TurnusMinder"
- "ShiftSwapHub"
- "Rotatify"
- "ScheduleSyncer"
- "ShiftEasy"


## Domain Objecte

- Arbeitszeiten (Zeitblöcke) -> WorkTimeController
  - id
  - start_time
  - end_time
  - user
- Lohn Böcke (Zeitblöcke) -> ShiftController
  - id
  - start_time
  - end_time
- Payment -> PaymentController
  - id
  - user
  - Datum
  - Betrag
- Feiertage (Tage) -> ShiftController

### Nice to Have
- Minimale Stunden
- Maximale Studen


## Externe Dienste

Wir brauchen einen externen Dienst der uns Feiertage zu einem bestimmten Datum liefern kann.
Folgende Optionen haben wir uns angeschaut 

- https://www.openholidaysapi.org/de/
- https://www.api-feiertage.de/

https://www.api-feiertage.de/ hat bessere Dokumentation und wir fanden es einfacher zu nutzen
