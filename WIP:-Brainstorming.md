# Herausforderung

Wie können wir die Ergebnisse von Tests den Betroffenen Behörden und Patienten kommunizieren, sobald sie vorliegen, um zu verhindern, dass unnötiger Verzug in der Kommunikation und dadurch eine Verunsicherung der Betroffenen und eine verhinderbare weitere Verbreitung des Virus entsteht?

# Design-Entwurf

## Backend

### RESTful Http/JSON-API

CRUD-basiertes CoronaTestCase-Objekt

> oder auch nicht, da Codes gedruckt werden und jeweils erst beim Probe nehmen genutzt werden und zu einem neuen Datensatz führen oder
falls Pärchen gebildet werden, dann sollte das bereits vorher im System abgelegt sein, um die Arbeit nicht den Ärzten aufzuerlegen

Mögliche Technologien:

- Swagger/Open API
- 3 AWS Lambda: create, read, update
- AWS DynamoDB Storage (Key/Value)
- 1 AWS Lambda(?) Generierung Test case
- AWS API Gateway (Routing von URL -> Lambda)
- AWS SNS
- AWS S3

## Frontend
Native REST-Clients f. iOS & Android (bspw. mit https://flutter.dev/ realisiert). Jeweils eine dedizierte Anwendung für jeden Stakeholder.

### Interessante Ressourcen

- QR-Plugin f. Flutter: https://pub.dev/packages/barcode_scan

### Stakeholder: Label Printer

- Generiert UUID-Paare und legt CoronaTestCase-Objekte an
- Erzeugt PDF für Label-Druck
- Nutzt API Generierung Test-Case

### Stakeholder: Patient

- Website (mit QR-Code Scan)
- SPA, API-Calls
- App mit Push Notification

### Stakeholder: Labor

> **Annahme:** Sachbearbeiter hat UUID_Write vorliegen und Zugang zu Smartphone

### Stakeholder: Arzt/Testzentrum

- Aufkleberolle: Ein Aufkleber für die Probe (geht ans Labor) und ein Aufkleber an den Patienten für den Abruf des Test-Ergebnisses.


Zu Klären:
Gibt es etwas, auf das wir einen QR Code klatschen können?
Wenn nein: RFID/NFC aufkleber. 
Wichtig: Ärzte Fragen, was sie zu dem Aufwand sagen.
Wichtig: Labore Fragen, was sie zu dem Aufwand sagen.





