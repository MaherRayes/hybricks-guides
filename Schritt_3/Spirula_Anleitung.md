# Spirula Studio – Kurzanleitung (Video → Gaussian Splat)

*Für Anwender\*innen mit Computerkenntnissen (ohne 3DGS-Expertise)*

Diese Anleitung erklärt die wichtigsten Einstellungen, die ihr in Spirula Studio beim Erstellen des Datensatzes und beim Training normalerweise anpassen müsst. Für die meisten Nutzer\*innen ist als Eingabe ein Video sinnvoll; Bilder sind ebenfalls möglich. Optional lassen sich auch 360°-Aufnahmen verarbeiten (bei uns OSV-Dateien der DJI Osmo 360), siehe Abschnitt 2.3. Der Fokus liegt hier auf den Parametern, die für eine normale Rekonstruktion in der Praxis relevant sind.

Die Anleitung bezieht sich auf **Version v2026.11.27**. Genannt werden die Bezeichnungen der deutschen Oberfläche, die englischen stehen in Klammern. Die Sprache lässt sich in der Menüleiste umstellen (Menü mit dem Namen der aktuellen Sprache, z. B. „Deutsch“ oder „English“).

## Link zu Spirula Studio

Offizielles Repository und Download: <https://github.com/harry7557558/spirula-studio/releases/>

Dort die Datei für das eigene Betriebssystem herunterladen (für Windows „spirula-2026.11.27-windows-vulkan-x86\_64.zip“), entpacken und das Programm per Doppelklick starten. Spirula Studio ist Open Source und kostenlos. **Bitte nur aus dem offiziellen Repository (harry7557558/spirula-studio) herunterladen;** unter anderen Konten existieren gleichnamige Kopien.

## 1. Schnellstart in 8 Schritten

1.  Spirula Studio starten und das Video (empfohlen) in das Fenster ziehen oder „Datensatz aus Fotos oder Video erstellen …“ („Create Dataset from Photos or Video...“) wählen.

2.  Im Bildschirm „Datensatz aus Video erstellen“ die „Voreinstellung“ („Preset“) auf „Allgemein“ („General“) und die „Qualität“ („Quality“) auf „Hoch (empfohlen)“ belassen.

3.  Die Bildrate im Feld neben dem Video („2 fps“) belassen oder passend zur Videolänge anpassen.

4.  „Datensatz erstellen“ („Create Dataset“) klicken, warten, bis „Fertig“ erscheint, und dann oben „Im Trainer öffnen“ („Open in Trainer“) wählen.

5.  Im Trainer die „Voreinstellung“ auf „Allzweck“ („General purpose“), „Primitiv“ auf „3dgs“ und die „Bildauflösung“ („Image resolution“) auf „original“ belassen.

6.  „Maximale Splats“ („Max splats“) anpassen.

7.  „Trainingsschritte“ („Training steps“) auf 30000 lassen oder bei Bedarf erhöhen und „Training starten“ („Start Training“) klicken.

8.  Nach dem Training die PLY-Datei und die Datei „config.json“ aus dem Laufordner sichern.

**360°-Aufnahmen (OSV):** Der Ablauf bleibt gleich, nur drei Einstellungen ändern sich. Sie stehen in Abschnitt 2.3.

## 2. Ausführlichere Erklärung

### 2.1 Datensatz erstellen (Video oder Bilder)

#### 2.1.1 Datentyp

- Video: Für die meisten Nutzer\*innen empfohlen. Ein Video ist meist der einfachste Weg zu einer guten Abdeckung der Szene oder des Objekts.

- Fotos: Sinnvoll, wenn bereits einzelne Fotos oder vorab extrahierte Frames vorliegen.

- 360°-Datei (optional): OSV-Dateien werden unverändert geladen, siehe Abschnitt 2.3.

#### 2.1.2 Ablauf in Spirula Studio

Anders als Postshot arbeitet Spirula Studio in zwei Schritten: Zuerst wird aus dem Video ein **Datensatz** erstellt (Einzelbilder und Kamerapositionen), danach wird auf diesem Datensatz **trainiert**.

Zieht die Videodatei oder den Bildordner in das Fenster bzw. wählt auf dem Startbildschirm „Datensatz aus Fotos oder Video erstellen …“. Mehrere Videos derselben Szene lassen sich über „Video hinzufügen …“ („Add video...“) in einen Datensatz aufnehmen, ein Bildordner über „Fotos hinzufügen …“ („Add photos...“). Der Ausgabeordner wird automatisch vorgeschlagen: „\<Videoname\>\_dataset“ neben dem Video.

Nach dem Klick auf „Datensatz erstellen“ durchläuft das Programm die Schritte Bilder, Merkmale, Zuordnung, Rekonstruktion und Abschluss. Sobald „Fertig“ erscheint, führt „Im Trainer öffnen“ zu den Trainingseinstellungen.

Tipp: Mit „Training nach der Datensatzerstellung starten“ („Start training after dataset creation“) lassen sich Voreinstellung, „Max. Splats“ und „Schritte“ schon auf diesem Bildschirm eintragen. Das Training beginnt dann automatisch, sobald der Datensatz fertig ist.

#### 2.1.3 Voreinstellung (Datensatz)

**Standard und Empfehlung:** „Allgemein“ („General“). Diese Voreinstellung passt für normale Videos und Fotos.

#### 2.1.4 Bildrate (entspricht „Max Image Count“ in Postshot)

Spirula Studio hat keine Obergrenze für die Bildzahl, sondern eine Bildrate: Sie legt fest, wie viele Bilder pro Sekunde Video übernommen werden. Das Feld steht direkt neben dem Video und zeigt standardmäßig „2 fps“. **Diesen Wert könnt ihr in vielen Fällen einfach beibehalten.** Mehr Bilder können die Qualität verbessern, erhöhen aber auch Rechenzeit und Speicherbedarf.

Faustregel: Bildzahl = Videolänge in Sekunden × Bildrate. Ein Objektvideo von 2 Minuten ergibt bei 2 fps ca. 240 Bilder, Raumvideos von zusammen 10 Minuten ergeben bei 1 fps ca. 600 Bilder.

Richtwerte:

| **Szenentyp**    | **Empfohlene Bildzahl** |
| ---------------- | ----------------------- |
| Objekt (einfach) | ca. 200                 |
| Objekt (komplex) | ca. 300                 |
| Raum (einfach)   | ca. 600                 |
| Raum (komplex)   | ca. 800                 |

#### 2.1.5 Qualität

**Standard und Empfehlung:** „Hoch (empfohlen)“ („High (recommended)“). Die Einstellung steuert, wie gründlich die Kamerapositionen berechnet werden.

### 2.2 Trainingseinstellungen

Die folgenden Einstellungen stehen im Trainer unter „Voreinstellung“ und „Grundeinstellungen“ („Basic Options“).

#### 2.2.1 Voreinstellung (entspricht „Radiance Field Profile“)

**Standard und Empfehlung:** „Allzweck“ („General purpose“). Diese Voreinstellung ist für diese Anleitung der empfohlene Standard.

#### 2.2.2 Bildauflösung (entspricht „Limit Image Size“)

**Standard:** „original“ („native“). **Empfehlung:** den Standardwert beibehalten. Reicht der Grafikspeicher nicht aus oder dauert das Training zu lange, auf „1/2“ stellen.

#### 2.2.3 Maximale Splats (entspricht „Max Splat Count“)

Obergrenze für die Anzahl der Gaussians im finalen Splat. **Der Standardwert von 1.000.000 ist für unsere Zwecke zu hoch und sollte angepasst werden.**  
Mehr Gaussians = potenziell bessere Detailtreue, aber auch:

- größere Dateien.
- höhere Anforderungen beim Rendern.

Empfehlungen (Richtwerte):

| **Szenentyp**    | **Maximale Splats** |
| ---------------- | ------------------- |
| Objekt (einfach) | 70.000–100.000      |
| Objekt (komplex) | 100.000–120.000     |
| Raum (einfach)   | ca. 300.000         |
| Raum (komplex)   | 500.000–600.000     |

#### 2.2.4 Primitiv (statt „Anti Aliasing“)

**Standard und Empfehlung:** „3dgs“. Spirula Studio hat kein eigenes Kästchen für Anti-Aliasing. Die Variante „mip“ verringert Aliasing, „3dgs“ wird aber von den meisten Viewern unterstützt und hält die Ergebnisse vergleichbar.

#### 2.2.5 Trainingsschritte (entspricht „Stop Training After“)

Spirula Studio schlägt keinen Wert auf Basis des Videos vor, der Standard ist immer 30000. **In vielen Fällen könnt ihr diesen Wert einfach übernehmen.** Optional könnt ihr ihn auch erhöhen:

- Objekt: 30000 (Standard)

- Raum: etwa 60000

- Raum mit vielen komplexen Details: etwa 90000

#### 2.2.6 Übrige Grundeinstellungen

„Farbdetail (SH)“ („Color detail (SH)“) auf 3 sowie alle weiteren Grundeinstellungen auf ihren Standardwerten belassen.

### 2.3 Optional: 360°-Aufnahmen (OSV)

Spirula Studio kann die OSV-Dateien der DJI Osmo 360 direkt verarbeiten. Das Programm liest beide Fisheye-Objektive und deren Kalibrierung aus der Datei. **Die Datei wird so verwendet, wie sie von der Kamera kommt:** nicht vorher in der DJI-Software exportieren, zusammensetzen oder schneiden.

Der Ablauf ist derselbe wie beim normalen Video. Abweichend gilt:

- **Voreinstellung (Datensatz):** „360-Kamera“ („360 camera“) statt „Allgemein“. Sie maskiert Personen und den Fisheye-Rand, also auch euch selbst mit dem Selfie-Stick, sodass diese Bereiche nicht ins Modell gelangen. Dafür lädt Spirula Studio beim ersten Mal ein Maskierungsmodell herunter (ca. 1,1 GB): „Modell holen“ („Get the model“) klicken und die Lizenzbedingungen bestätigen. Bei der Datensatzerstellung kommt dadurch der Schritt „Masken“ hinzu.

- **Bildrate:** 1 fps statt 2 fps. Jeder Zeitpunkt liefert zwei Bilder, eines pro Objektiv; ein Video von 5 Minuten ergibt so ca. 600 Bilder.

- **Voreinstellung (Training):** „360-Grad-Kamera“ („360 camera“) statt „Allzweck“. Sie teilt jedes Fisheye-Bild für das Training in fünf Perspektivansichten.

Die Richtwerte für „Maximale Splats“ und „Trainingsschritte“ gelten unverändert. Datensatzerstellung und Training dauern in der Regel länger als bei einem normalen Video und können mehr Grafikspeicher brauchen; bei Bedarf die „Bildauflösung“ auf „1/2“ stellen.

## 3. Export und Dokumentation

### 3.1 Modell als PLY

Spirula Studio speichert das Modell am Ende des Trainings automatisch als **PLY**, ein eigener Export ist nicht nötig. Der Trainer zeigt dann „Training abgeschlossen.“ und den Speicherort an. Standardmäßig liegt die Datei im Datensatzordner unter „outputs/\<Laufname\>/\<Laufname\>.ply“. Dieses Format ist wichtig, wenn das Ergebnis später in anderen Gaussian-Splatting-Viewern oder für weitere Verarbeitungsschritte genutzt werden soll.

Optional: Damit das Modell in SuperSplat aufrecht angezeigt wird, **vor dem Training** unter „Alle Einstellungen (erweitert)“ („All Options (Advanced)“) im Abschnitt „Lauf & Ausgabe“ („Run & Output“) die Option „Y-up-PLY exportieren“ („Export Y-up PLY“) aktivieren. Verwendet die Option dann für alle Rekonstruktionen gleich.

### 3.2 Einstellungen sichern

Spirula Studio schreibt die verwendeten Einstellungen selbst mit: Im Laufordner liegen **config.json** (alle Trainingseinstellungen) und **run.json** (Dauer, Schritte, Anzahl der Splats), im Datensatzordner unter „logs“ eine **Protokolldatei** je Trainingslauf, die auch die Einstellungen der Datensatzerstellung enthält. Bewahrt diese Dateien zusammen mit der PLY-Datei auf. Das ist besonders wichtig für eine spätere Evaluation oder den Vergleich mehrerer Rekonstruktionen.

**Mindestens notieren:** Voreinstellung (Datensatz), Bildrate, Qualität, Voreinstellung (Training), Bildauflösung, Maximale Splats, Primitiv, Trainingsschritte

## 4. Ergebnis ansehen

Zur schnellen Sichtprüfung des Ergebnisses kann die **PLY-Datei** im **SuperSplat Editor** geöffnet werden: Dazu die Website [SuperSplat](https://superspl.at/editor) im Browser aufrufen und die PLY-Datei per Drag-and-Drop oder über das Dateimenü laden. Anschließend kann das rekonstruierte Modell direkt im Viewer gedreht, verschoben und gezoomt werden, um kurz zu prüfen, ob Objekt bzw. Raum vollständig und ohne auffällige Artefakte rekonstruiert wurde.

## 5. Kurz-Checkliste vor dem Start

- Richtige Eingabe gewählt (Video, Bilder oder OSV-Datei)

- Voreinstellung (Datensatz) = Allgemein (bei OSV: 360-Kamera)

- Bildrate geprüft (2 fps oder passend zur Videolänge; bei OSV: 1 fps)

- Qualität = Hoch (empfohlen)

- Voreinstellung (Training) = Allzweck (bei OSV: 360-Grad-Kamera)

- Bildauflösung = original belassen

- Maximale Splats sinnvoll gewählt

- Primitiv = 3dgs

- Trainingsschritte geprüft

- Nach dem Training: PLY-Datei, config.json, run.json und Protokolldatei gesichert
