# Postshot – Kurzanleitung (Video → Gaussian Splat)

*Für Anwender\*innen mit Computerkenntnissen (ohne 3DGS-Expertise)*

Diese Anleitung erklärt die wichtigsten Einstellungen, die ihr in Postshot beim Import und Training normalerweise anpassen müsst. Für die meisten Nutzer\*innen ist als Eingabe ein Video sinnvoll; Bilder sind ebenfalls möglich. Der Fokus liegt hier auf den Parametern, die für eine normale Rekonstruktion in der Praxis relevant sind.

## Link zu Postshot

Offizielle Website und Download: <https://www.jawset.com/>

## 1. Schnellstart in 8 Schritten

1.  Postshot starten und das Video (empfohlen) oder einen Ordner mit Bildern importieren.

2.  Im Importfenster das „Radiance Field Profile“ auf „Splat3“ belassen.

3.  „Max Image Count“ auf dem vorgeschlagenen Wert lassen oder passend zur Szene erhöhen.

4.  „Limit Image Size“ auf dem Standardwert (4K) belassen.

5.  „Max Splat Count“ anpassen.

6.  „Anti Aliasing“ aktiviert lassen.

7.  „Stop Training After“ auf dem vorgeschlagenen Wert lassen oder bei Bedarf erhöhen und das Training starten.

8.  Nach dem Training das rekonstruierte Modell als PLY exportieren und die verwendeten Einstellungen als Screenshot oder TXT-Datei sichern.

## 2. Ausführlichere Erklärung

### 2.1 Import (Video oder Bilder)

#### 2.1.1 Datentyp

- Video: Für die meisten Nutzer\*innen empfohlen. Ein Video ist meist der einfachste Weg zu einer guten Abdeckung der Szene oder des Objekts.

- Images: Sinnvoll, wenn bereits einzelne Fotos oder vorab extrahierte Frames vorliegen.

#### 2.1.2 Import in Postshot

Zieht die Videodatei oder den Bildordner in das Postshot-Fenster bzw. importiert die Daten über die Import-Funktion. Danach öffnet sich die Trainingskonfiguration mit den relevanten Parametern.

### 2.2 Trainingseinstellungen

#### 2.2.1 Max Image Count

Legt eine Obergrenze dafür fest, wie viele Bilder für die Rekonstruktion verwendet werden. Postshot schlägt hierfür automatisch einen Wert auf Basis des importierten Videos vor. **Diesen Wert könnt ihr in vielen Fällen einfach beibehalten.** Es ist aber auch völlig in Ordnung, ihn auf ähnliche Richtwerte wie in der Open-Source-Methode anzuheben. Mehr Bilder können die Qualität verbessern, erhöhen aber auch Rechenzeit und Speicherbedarf.

Richtwerte:

| **Szenentyp**    | **Empfohlene Bildzahl** |
| ---------------- | ----------------------- |
| Objekt (einfach) | ca. 200                 |
| Objekt (komplex) | ca. 300                 |
| Raum (einfach)   | ca. 600                 |
| Raum (komplex)   | ca. 800                 |

#### 2.2.2 Radiance Field Profile

**Standard und Empfehlung:** Splat3. Dieser Profiltyp ist für diese Anleitung der empfohlene Standard.

#### 2.2.3 Limit Image Size

**Standard:** auf 4K begrenzt. **Empfehlung:** den Standardwert beibehalten.

#### 2.2.4 Max Splat Count

Obergrenze für die Anzahl der Gaussians im finalen Splat.  
Mehr Gaussians = potenziell bessere Detailtreue, aber auch:

- größere Dateien.
- höhere Anforderungen beim Rendern.

Empfehlungen (Richtwerte):

| **Szenentyp**    | **Max Splat Count** |
| ---------------- | ------------------- |
| Objekt (einfach) | 70–100k             |
| Objekt (komplex) | 100–120k            |
| Raum (einfach)   | Ca. 300k            |
| Raum (komplex)   | 500–600k            |

#### 2.2.5 Anti Aliasing

**Standard und Empfehlung:** aktiviert. Diese Option sollte eingeschaltet bleiben.

#### 2.2.6 Stop Training After

Dieser Wert wird von Postshot automatisch auf Basis des importierten Videos vorgeschlagen. **In vielen Fällen könnt ihr den vorgeschlagenen Wert einfach übernehmen.** Optional könnt ihr ihn auch erhöhen:

- Objekt: etwa 30k

- Raum: etwa 60k

- Raum mit vielen komplexen Details: etwa 90k

## 3. Export und Dokumentation

### 3.1 Modell als PLY exportieren

Nach Abschluss der Rekonstruktion sollte das Modell als **PLY** exportiert werden. Dieses Format ist wichtig, wenn das Ergebnis später in anderen Gaussian-Splatting-Viewern oder für weitere Verarbeitungsschritte genutzt werden soll.

### 3.2 Einstellungen sichern

Speichert unbedingt die verwendeten Einstellungen – am besten als **Screenshot** des Importfensters oder als **TXT-Datei** mit den gewählten Werten. Das ist besonders wichtig für eine spätere Evaluation oder den Vergleich mehrerer Rekonstruktionen.

**Mindestens notieren:** Max Image Count, Radiance Field Profile, Limit Image Size, Max Splat Count, Anti Aliasing, Stop Training After

## 4. Ergebnis ansehen

Zur schnellen Sichtprüfung des Ergebnisses kann die exportierte **PLY-Datei** im **SuperSplat Editor** geöffnet werden: Dazu die Website [**SuperSplat**](https://superspl.at/editor) im Browser aufrufen und die PLY-Datei per Drag-and-Drop oder über das Dateimenü laden. Anschließend kann das rekonstruierte Modell direkt im Viewer gedreht, verschoben und gezoomt werden, um kurz zu prüfen, ob Objekt bzw. Raum vollständig und ohne auffällige Artefakte rekonstruiert wurde.

## 5. Kurz-Checkliste vor dem Start

- Richtige Eingabe gewählt (Video oder Bilder)

- Radiance Field Profile = Splat3

- Max Image Count geprüft (Auto oder passend erhöht)

- Limit Image Size = 4K belassen

- Max Splat Count sinnvoll gewählt

- Anti Aliasing = aktiviert

- Stop Training After geprüft

- Einstellungen als Screenshot oder TXT-Datei gesichert

- Nach dem Training: Export als PLY
