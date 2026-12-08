# Kameraeinstellungen fürs Filmen (Gaussian Splatting mit dem Smartphone/der 360° Kamera)

## Ziel dieser Anleitung

Für Gaussian Splatting werden aus einem Video viele Einzelbilder extrahiert. Je schärfer und konsistenter diese Frames sind, desto zuverlässiger sind später Kameraposen und Trainingsqualität.

Die wichtigsten Prinzipien sind:

- Konstante Belichtung und Farbe (ISO, Weißabgleich, Verschlusszeit fixieren).

- Scharfe Frames (ausreichend kurze Verschlusszeit, ruhige Bewegung).

- Stabile Optik (kein Digitalzoom, keine Filter/„Beauty“-Effekte, möglichst keine starken Auto-Korrekturen).

Es empfiehlt sich, einen Pro-/Manuell-Modus zu verwenden. So können wichtige Kameraeinstellungen gezielt kontrolliert und während der gesamten Aufnahme konstant gehalten werden, insbesondere:

- **ISO:** Die Lichtempfindlichkeit des Sensors; ein höherer Wert macht das Bild heller, verstärkt aber auch das Bildrauschen.

- **Weißabgleich:** Legt fest, wie die Kamera Farben wiedergibt, damit Weiß je nach Lichtquelle auch weiß und nicht gelblich oder bläulich erscheint.

- **Verschlusszeit (Shutter Speed):** Die Dauer, für die jedes Einzelbild belichtet wird; kürzere Zeiten ergeben schärfere, aber dunklere Bilder.

- **Fokus (Für Smartphones):** Bestimmt, in welcher Entfernung das Bild scharf ist; ein automatischer Fokus kann die Schärfe während der Aufnahme verändern.

- **Auflösung:** Die Anzahl der Bildpunkte pro Einzelbild; möglichst die höchste verfügbare Auflösung wählen, da sich die Bildpunkte bei 360°-Kameras auf die gesamte Rundumsicht verteilen und pro Blickrichtung nur ein Bruchteil übrig bleibt.

## Empfohlene Apps für Smartphones (falls die Standard-Kamera-App nicht ausreicht)

Falls die vorinstallierte Kamera-App keinen Pro-/Manuell-Modus bietet oder nur eingeschränkte Einstellmöglichkeiten hat, können folgende Apps hilfreich sein:

- Android: Open Camera

- iPhone (iOS): Blackmagic Camera

## Wichtige Hinweise für eine stabile Aufnahme

### Konstante Einstellungen verwenden

ISO, Weißabgleich, Verschlusszeit und Fokus sollten nicht automatisch nachregeln, sondern möglichst fest eingestellt werden. Dadurch bleiben Helligkeit, Farben und Schärfe im gesamten Video konsistent.

### Flimmern durch künstliches Licht vermeiden

Viele Lampen flimmern im Takt des Stromnetzes. Im Video zeigt sich das als wandernde dunkle Streifen oder pulsierende Helligkeit. Die Verschlusszeit muss deshalb auf die Netzfrequenz abgestimmt werden; sehr kurze Verschlusszeiten sind nur bei Tageslicht flimmerfrei. Vor der Aufnahme mit einem kurzen Testvideo prüfen, ob Streifen sichtbar sind.

### Farbtreue sicherstellen

Weißabgleich sollte so gewählt werden, dass die Farben des Objekts bzw. des Raums realistisch wiedergegeben werden – und während der Aufnahme unverändert bleiben.

## Erste Schritte mit Beispielwerten

Die folgenden Werte sind Startpunkte und müssen an Licht und Gerät angepasst werden:

1.  **Auflösung:** die höchste verfügbare wählen (z. B. 4K beim Smartphone, 8K bei 360°-Kameras).

2.  **Verschlusszeit:** bei Kunstlicht 1/100 s (passend zum europäischen 50-Hz-Netz), bei Tageslicht z. B. 1/500 s.

3.  **ISO:** so niedrig wie möglich wählen, sodass das Bild hell genug, aber nicht überbelichtet ist (z. B. ISO 400 in Innenräumen, ISO 50 im Freien). Ist das Bild im Freien trotz niedrigster ISO zu hell, die Verschlusszeit weiter verkürzen.

4.  **Weißabgleich:** passend zur Lichtquelle fest einstellen (z. B. ca. 5500 K bei Tageslicht, ca. 3000 K bei warmweißen Lampen).

5.  **Fokus:** auf das Objekt scharfstellen und fixieren.

6.  **Testvideo:** ca. 10 Sekunden aufnehmen und auf Schärfe, Helligkeit, Farben und Streifen prüfen.
