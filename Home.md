# Daily Buddy
### Plan
Funktionen: 
* Nutzeraccount
* Fähigkeiten und mögliche Aktivitäten festhalten
* Wecker
* Tagesplan
* Wochenplan
* Algorithmus zur optimalen Tagesplanung
* Erfolge dokumentieren
* Notfall Kontakte

### Bis jetzt
* Registrieren und Login
* Fähigkeiten und mögliche Aktivitäten festhalten
* Menü zum Auswählen der verschiedenen Nutztungen der App
* interne Datenbank zum Speichern von Terminen und Bildern, passend zu den Terminen
* Darstellung der Erfoge des Tages (Termin + Bild)

### Technische umsetzung bis jetzt
* Speicherung der Aktivitäten und Fähigkeiten auf dem Smartphone, solange die App installiert ist
* Login ist nur ein prototyp, da kein Passwort überprüft oder ein Account gespeichert wird
* Hinzufügen von Terminen/Aktivitäten und Bildern, welche direkt in die Datenbank geschrieben werden
* Beim Speichern der Bilder wird nur Uri gespeichtert und nicht das Bild an sich, wodurch Speicherplatz gespart wird
* Mit RecyclerView werden Tagesplan und Erfolge dargestellt
* Regiestrierungsdaten werden im internen Speicher gespeichert und dann beim Login verglichen. Aktuell wird das Passwort noch im Klartext gespeichert.

