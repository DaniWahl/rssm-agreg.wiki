Das Hauptmenu and der linke Seite sowie das Applikationsmenu erlaubt dem Benutzer Informationen über das Aktienregister abzurufen und Aktionen auszuführen um Personendaten und Aktien Transaktionen zu tätigen. Zudem können Einstellungen der Applikation eingesehen und verändert werden. 
Die folgenden Kapitel beschreiben die Anwendung der Software und die Aktionen für die Verwaltung des Aktienregisters. 

## Aktienregister

### Dashboard
Das Dashboard zeigt eine Übersicht über die momentane Anzahl an verfügbaren Aktien (aktien die momentan in Besitz der RSSM sind) und der erfassten Aktionären. Die Grafik zeigt den Verlauf der Aktienverfügbarkeit über die Jahre. 

### Aktienregister 
Das Aktienregister listet alle Stammaktien und deren momentane Besitzer tabellarisch auf. Die Tabelle kann über die verschiedenen Kolonnen sortiert werden und bietet eine Suchfunktion um schnell eine bestimmte Aktie anhand der Aktien Nummer oder des Aktionärs zu finden. 
Der Schalter Aktuell/Historsch erlaubt es die Tabelle die aktuellen Aktieninhaber oder alle historischen Inhaber zu filtern. 

### Aktionäre
Das Verzeichnis der Akionäre. Es werden die Stammdaten aller Aktionäre aufgelistet - auch diejenigen welche keine Aktien mehr besitzen. Die Kolonne **Aktien** beschreibt die anzahl Aktien die die Person momentan besitzt. Die Kolonne **Aktiv** beschreibt ob die Person noch auf der Verteilerliste für die Korrespondenz geführt wird.

Das **i** Icon an der linken Seite der Tabelle erlaut es alle Information einer Person darzustellen. Zusätzlich wird im Tab **Aktien** eine Liste der auf diese person registrierten Aktien angezeigt. Der Tab **Kommentare** zeigt alle registrierten Kommentare für die Person auf. Neue Kommentare können im Tab **Kommentare Erfassen** erfasst werden. 
Der Tab **Protokoll** zeigt alle in der Verganenheit getätigten Mutationen an den Stammdaten der Person. _(Bitte beachte, dass Mutationen erst seit der Applikations Version 1.6.0 protokolliert werden)_

### Journal
Das Aktienregister führt ein Journal über alle getätigten Aktientransaktionen. Das Journal wird in Papierform geführt und ist in elektronischer Form hier aufgelistet und durchsuchbar. Jede Journaleintrag entält eine eindeutige Journalnummer, die Information über die Person sowie Art der Aktientransaktion sowie der involvierten Aktien. 

Das i Icon an der linken Seite der Tabelle erlaut es alle Information eines Journaleintrages darzustellen. Zusätzlich wird im Tab **Aktien** eine Liste der in diesem Journaleintrag involvierten Aktien angezeigt. Der Tab **Kommentare** zeigt alle registrierten Kommentare für diesen Eintrag auf. Neue Kommentare können im Tab **Kommentare Erfassen** erfasst werden. 

## Aktionen
Die folgenden Kapitel beschreiben das Vorgehen und die Benutzung der Software für die verschiedenen Aktionen zur Verwaltung des Aktienregisters.  

### Verkauf
Verkauf von Aktien an einen neuen oder bestehenden Aktionär.

Der Aktienregisterführer erhält von der Buchhaltung der Schule die Information über die **Person**, die **Anzahl** der gekauften Aktien sowie das **Buchungsdatum** der eingegangenen Zahlung. 

![](https://github.com/DaniWahl/rssm-agreg/blob/master/assets/screenshots/verkauf1.png)

* Im Suchfeld **Aktionär** können bestehenden Personen Daten aufgerufen werden falls Aktien an einen bestehenden Aktionär verkauft werden.
* Im Feld **Anzahl Aktien** wird erfasst wieviele Aktien der Person verkauft werden. Das Aktienregister Program sucht eine entsprechende Anzahl zum Verkauf  stehenden Aktien aus der Datenbank und stellt diese im unteren Bereich dar.
* Im Feld **Buchung** wird das Datum der Beldüberweisung erfasst. Das erfassen des korrekten Datums ist wichtig damit der Jahresbericht mit den Informationen in der Buchhaltung übereinstimmt. Falls dieses Feld leer bleibt, wird das aktuelle Datum benutzt.  
* Im Feld **Zertifikat** wird festgelegt wie die Aktie ausgestellt wird. Folgende Optionen stehen zur Verfügung:
1. **Elektronisch**: Diese Aktie wird nur elektronisch im Aktienregister ausgestellt. Es wird kein physisches Aktienzertifikat ausgedruckt.
2. **Papier**: Es wird ein physisches Aktienzertifikat ausgedruckt, welches den Geldwert an sich bindet.
3. **Reservierung**: Es wird kein Zertifikat ausgestellt, die Aktie wird lediglich auf die Person reserviert.

Ein Klick auf die Schaltfläcke **VERKAUF** führt die Aktientransaktion aus. Ist die Person noch nicht bekannt, wird ein neuer Personen Datensatz erstellt. 

Es werden folgende Dokumente erstellt:
* **Journalblatt**
* **Begleitbrief** mit **Aktienportfolio** des Aktionärs (bitte nicht beitseitig ausdrucket)
* **Aktienzertifikate** (falls Zertifikattype **Papier** ausgewählt wurde)
* **Infoblatt** zum Aktienrückkauf

### Rückkauf
Rückkauf von Aktien von einem Aktionär an die RSSM

Der Aktienregisterführer erhält von der Buchhaltung der Schule die Aktienzertifikate (im Fall von Papierzertifikaten), sowie Information über die **Person**, die **Anzahl** der zurückgekauften Aktien sowie das **Buchungsdatum** der ausgehenden Zahlung. 
 
![](https://github.com/DaniWahl/rssm-agreg/blob/master/assets/screenshots/rueckkauf1.png)

* Mit dem Suchfeld **Aktionär** wird nach der Person gesucht, von welcher die Aktien zurückgekauft wurden. 
Nach auswählen der Person, werden alle Aktien in deren Besitz angezeigt. 
* Wählen Sie die zurückzukaufenden Aktien aus.
* Im Feld **Buchung** wird das Datum der Beldüberweisung erfasst. Das erfassen des korrekten Datums ist wichtig damit der Jahresbericht mit den Informationen in der Buchhaltung übereinstimmt. Falls dieses Feld leer bleibt, wird das aktuelle Datum benutzt.  

Ein Klick auf die Schaltfläche **RÜCKKAUF** führt die Aktientransaktion aus.

Es werden folgende Dokumente erstellt:
* **Journalblatt**

### Übertrag

### Mutation

### Person Erfassen

### Jahresbericht

## Administration

### Einstellungen


