

# Schichtplan

Robin ist Manager in einem Unternehmen für Softwareentwicklung. Das Unternehmen nimmt Aufträge von außen an und hat deswegen oft unterschiedlich viel Arbeit, weshalb es, um flexibel zu bleiben, viele Freelancer anstellt, die oft nur an einem Projekt arbeiten. Robin hat oft Probleme das Budget, welches dem Unternehmen für jedes Projekt zur Verfügung steht, gut einzuteilen, da neben den Festangestellten, welche ein festes Einkommen haben, die Freelancer alle nur für einen bestimmten Zeitraum arbeiten, nicht alle Vollzeit arbeiten, sondern alle unterschiedliche Arbeitszeiten haben. 

Unsere App erlaubt die automatische Einteilung von Festangestellten und Freelancern für jedes Projekt.
Der Kunde beauftragt das Unternehmen mit einem Projekt und gibt diesem ein Budget dafür. Das System kann nun die Festangestellten auf die offenstehenden Projekten einteilen und den Rest mit Freelancern auffüllen, anhand des geschätzten Zeitaufwandes, dem Budget, ob es eine Frist gibt und wie viel Gewinn das Unternehmen damit generieren will. Für die Einteilung kann Robin mehrere Parameter angeben, zB. wie schnell oder profitabel das Projekt sein soll. Zudem haben alle Angestellten alle eine Jobbeschreibung, welche beeinflusst, wie schnell sie arbeiten können.

Externe Dieste: Wir werden für die Freelancer eine Fake API verwenden, da die echten Dienste kostenpflichtig sind. 

Name
- “TurnusTime”
- "TurnusMinder"
- "ShiftSwapHub"
- "Rotatify"
- "ScheduleSyncer"
- "ShiftEasy"


# Domain Objecte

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


# Externe Dienste

Wir brauchen einen externen Dienst der uns Feiertage zu einem bestimmten Datum liefern kann.
Folgende Optionen haben wir uns angeschaut 

- https://www.openholidaysapi.org/de/
- https://www.api-feiertage.de/

https://www.api-feiertage.de/ hat bessere Dokumentation und wir fanden es einfacher zu nutzen
