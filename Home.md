Welcome to the wba2ss2017oezturkcakirstephan wiki!


### SRP Analyse

* _Dienstnutzer_ - Hausmeister, Mieter, Verwaltung (teilweise) Dienstanbieter
* _Dienstnutzer_ (Mieter) stellt Mängelinformationen zur Verfügung.
* _Dienstnutzer_ (Hausmeister) macht Organisation
* _Dienstnutzer_ (Hausmeister) macht eine Ordnung und kategorisiert sie. Dienstanbieter (Hausmeister) stellt passende Handwerke bzw. Unternehmen zur Verfügung.
* _Dienstnutzer_ (Hausmeister) macht Anfrage zur Vorgeschlagenen Unternehmen. Dienstnutzer ( Hausmeister) Stellt die Antwort zur Verfügung
* _Dienstanbieter_ stellt Termintools zur Verfügung
* _Dienstanbieter_ stellt Bewertungstools zur Verfügung

### Ressourcen Modellierung

Ressource |HTTP Verbindung |Semantik |Request-Typ |Response-Type
---|---|---|---|---
User |Get| Ruft Information der User auf | application/json | application/json 
User |Post| Legt einen neuen Benutzer an| application/json | application/json 
/User/{:id} |Put| Aktualisiert einen bestimmten User | application/json | application/json 
/User/{:id} |Delete| Löscht einen Benutzer | application/json | application/json 
Task | Get | Liefert alle aktuellen Tasks | application/json | application/json 
/Task/{:id}| Post | Erstelle neuen Task | application/json | application/json 
/Task/{:id} |Put | Aktualisiert bestimmten Task| application/json | application/json 
/Task/{:id} |Get | Liefert bestimmten Task| application/json | application/json 
/Task/{:id} |Delete | Löscht einen bestimmten Task| application/json | application/json 
