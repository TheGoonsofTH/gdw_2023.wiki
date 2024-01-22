## Diagramm
![diagram-export-21 1 2024-17_56_20](https://github.com/TheGoonsofTH/gdw_2023/assets/56308724/9354708f-fc56-485d-8dc9-8c8445f2b1c4)


## Erklärung

Als Input bekommt der Algorithmus das relevante Project und das gewünschte Ziel-datum.

Der Algorithmus arbeitet bis eine Abbruchbedingung erreicht ist.

Abbruchbedingung **Erfolg** :
+ Es wurde für das Ziel-datum eine Verteilung von Festangestellten und Freelancer generiert.

Abbruchbedingung **Fehler** :
+ Es ist nicht genug Budget für das Ziel-datum
+ Es gibt nicht genug Freelancer um das Ziel-datum zu erreichen


Der erste Schritt ist das Aufüllen des Projekts mit Festangestellten.
Daraus folgen die monatliche Kosten und das erwartete Enddatum unter Einbeziehung der Feiertage.

Falls es dann noch Budget gibt und das erwartete Enddatum nach dem gewünschten Datum liegt, 
dann wird das Projekt versucht mit Freelancer aufzufüllen.

Am Ende wird bei Erfolg eine Verteilung ausgegeben.
