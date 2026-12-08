# Open Source Methode (SplatFlow) – Kurzanleitung (Video → Gaussian Splat)

*Für Anwender\*innen mit Computerkenntnissen (ohne 3DGS-Expertise)*

Diese Anleitung erklärt die zwei Bereiche vom Programm „SplatFlow“, die ihr in der GUI normalerweise einstellen müsst: „Paths“ (Eingabe/Ausgabe) und „Basic settings“ (Frame-Sampling, COLMAP und Training). Die Abschnitte „Tools“ und „Advanced settings“ könnt ihr in der Regel unverändert lassen.

**GUI-Überblick (Paths / Tools / Basic settings):**

![Screenshot: GUI-Überblick (Paths / Tools / Basic settings)](media/SplatFlow_Anleitung/image1.png)

## Link zum SplatFlow:

Derzeit nur verfügbar für Windows: <https://github.com/MaherRayes/Hybricks-Splatflow/releases/download/v0.1.0/SplatFlow-Setup-x64.exe>

## 1. Schnellstart in 6 Schritten

1.  Tool starten und im Bereich „Input“ den Datentyp wählen (empfohlen: video).

2.  Unter „Path“ das Video (oder den Ordner mit Videos/Bildern) auswählen.

3.  Unter „Output folder“ einen Zielordner wählen (in einem Ordner dort landen alle Ergebnisse).

4.  „Frame sampling“ aktiv lassen und als Methode „best-n“ wählen.

5.  „best-n: num\_frames“ passend zur Szene einstellen (Objekt: 200–300, Raum: 600–800).

6.  Auf „Start/Run“ klicken und warten, bis die Pipeline fertig ist (COLMAP + Training).

## 2. Ausführlichere Erklärung

### 2.1. Paths (Eingabe und Ausgabe)

#### 2.1.1 Datentyp (Type)

- Video: Empfohlen für die meisten Nutzer\*innen. Das Tool extrahiert automatisch Frames und wählt daraus scharfe Bilder.
- Images: Wenn ihr bereits einzelne Fotos/Frames habt. Beachten Sie, dass Sie normalerweise viele Bilder mit ausreichder Abdeckung brauchen (Objekte: mind. 50, Räume: mind. 300).

#### 2.1.2 Eingabepfad (Path)

Wählt hier:

- bei „Video“: die Videodatei (z.B. MP4) oder Ordner mit mehreren Videos.
- bei „Images“: den Ordner, der die Bilder enthält.

#### 2.1.3 Ausgabeordner (Output folder)

Wählt einen Zielordner, in dem SplatFlow arbeiten darf.

### 2.2. Basic settings

#### 2.2.1 Video FPS sampling

Legt fest, wie viele Frames pro Sekunde initial aus dem Video gezogen werden, bevor die Schärfeauswahl (Sampling method) greift.

- Standard: entspricht der Video-FPS.
- Empfehlung: so lassen, wie es automatisch gesetzt ist.

#### 2.2.2 Sampling method

Bestimmt, wie aus den vorab extrahierten Frames die schärfsten Bilder ausgewählt werden:

- **best-n:** Wählt eine Zielanzahl der schärfsten Frames und sorgt dabei für eine gute Verteilung über das ganze Video.

- **Batched:** Teilt das Video in Blöcke (Batches) und nimmt pro Batch den schärfsten Frame.

Empfehlung: **best-n** (robust).

#### 2.2.3 best-n: num\_frames (Anzahl Bilder)

Zielanzahl der ausgewählten, scharfen Frames.  
Mehr Bilder erhöhen oft die Qualität, aber die Rechenzeit steigt sehr stark (nicht linear).

Richtwerte:

| **Szenentyp**    | **Empfohlene Bildzahl** |
| ---------------- | ----------------------- |
| Objekt (einfach) | ca. 250                 |
| Objekt (komplex) | ca. 350                 |
| Raum (einfach)   | ca. 680                 |
| Raum (komplex)   | ca. 900                 |

Rechenzeitgefühl (Beispiele): 300 Bilder \~ 15 Minuten, 600 \~ 1 Stunde, 1000 mehrere Stunden, 1600 bis zu \~ 1 Tag. Das sind grobe Erfahrungswerte und hängen stark von Hardware und Szene ab. Wichtig ist nur: Erhöhung der Bildzahl kann die Laufzeit massiv erhöhen.

#### 2.2.4 best-n: min\_buffer

Mindestabstand zwischen ausgewählten Frames (damit nicht zwei fast identische Frames direkt nacheinander gewählt werden).  
Empfehlung: 3–7. Standardwerte sind meistens gut.

#### 2.2.5 COLMAP matcher

Wie COLMAP Bildpaare zum Feature-Matching auswählt:

- exhaustive: vergleicht viele Bildpaare (langsamer), findet aber oft robustere/korrektere Kameraposen.
- sequential: schneller, aber sinnvoll vor allem bei EINEM zusammenhängenden Video (Frame-Reihenfolge ist stabil).

- **Empfehlung:** exhaustive (höhere Erfolgsrate und oft bessere Posen).

- Sequential nur verwenden, wenn ihr sicher seid, dass ihr genau ein sauberes, kontinuierliches Video mit genuger Abdeckung als Input habt und Zeit sparen wollt.

#### 2.2.6 COLMAP max image size

Maximale Kantenlänge, auf die Bilder für COLMAP ggf. skaliert werden.  
Empfehlung: höher oder gleich der Quellauflösung lassen (nicht unter eure echte Bildgröße setzen), damit genügend Details erhalten bleiben.

#### 2.2.7 LichtFeld iterations

Anzahl Trainings-Iterationen für das Gaussian-Splat-Training.

- Objekt: 30k meist ausreichend
- Raum: 60k
- Raum mit vielen komplexen Objekten/Details: 80k

Die Trainingszeit skaliert ungefähr linear mit den Iterationen und ist meist nicht der größte Zeitfaktor im Vergleich zu COLMAP.

#### 2.2.8 Max Gaussians

Obergrenze für die Anzahl der Gaussians im finalen Splat.  
Mehr Gaussians = potenziell bessere Detailtreue, aber auch:

- größere Dateien.
- höhere Anforderungen beim Rendern.

Empfehlungen (Richtwerte):

| **Szenentyp**    | **Max Gaussians** |
| ---------------- | ----------------- |
| Objekt (einfach) | 70–100k           |
| Objekt (komplex) | 100–120k          |
| Raum (einfach)   | Ca. 300k          |
| Raum (komplex)   | 500–600k          |

## 3. Ergebnis ansehen

Zur schnellen Sichtprüfung des Ergebnisses kann die exportierte **PLY-Datei** im **SuperSplat Editor** geöffnet werden: Dazu die Website [**SuperSplat**](https://superspl.at/editor) im Browser aufrufen und die PLY-Datei per Drag-and-Drop oder über das Dateimenü laden. Anschließend kann das rekonstruierte Modell direkt im Viewer gedreht, verschoben und gezoomt werden, um kurz zu prüfen, ob Objekt bzw. Raum vollständig und ohne auffällige Artefakte rekonstruiert wurde.

## 4. Kurz-Checkliste vor dem Start

- Input-Typ korrekt (Video vs Images)

- Path zeigt auf die richtige Datei/den richtigen Ordner

- Output folder bestimmen

- Sampling method = best-n

- num\_frames passend zur Szene

- COLMAP matcher = exhaustive

- LichtFeld iterations sinnvoll gesetzt (30k/60k/80k)

- Max Gaussians passend zum Ziel (Qualität vs Performance)
