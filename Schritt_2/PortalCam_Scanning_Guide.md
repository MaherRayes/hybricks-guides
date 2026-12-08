# PortalCam-Aufnahmeprotokoll für LCC Studio: Räume und Objekte

## Ziel (einheitlich)

Du erstellst je Szene **einen Scan** mit der XGRIDS PortalCam, der später in **LCC Studio** zur Rekonstruktion verwendet wird. Die Qualität des Modells hängt direkt von der Qualität der Aufnahme ab. Die folgenden Regeln und Protokolle gelten für jede Art von Gebäude und sollen Tracking-Probleme und Doppelbilder vermeiden. Sie sollten während der Aufnahme möglichst genau eingehalten werden.

## Vorbereitung

### Einmalig einrichten (pro PC und Smartphone)

1.  **Prüfe deinen PC.**  
    LCC Studio braucht Windows 10/11 und eine NVIDIA-Grafikkarte mit CUDA. AMD-Grafikkarten werden nicht unterstützt.

2.  **Installiere LCC Scan auf dem Smartphone.**  
    Im App Store (iOS) bzw. im Play Store (Android) nach „LCC Scan“ suchen.

3.  **Installiere LCC Studio am PC und melde dich mit einem XGRIDS-Konto an.**  
    Das Konto wird für Lizenz und Aktivierung gebraucht. Download: <https://xgrids.com/intl/support/download?page=LCCStudio>

4.  **Lege den Projektordner auf eine schnelle SSD.**  
    In LCC Studio unter „Settings“ den „Project Path“ auf einen Ordner auf einer schnellen SSD setzen, nicht im Installationsordner. Das ist der wichtigste Schritt für die Geschwindigkeit.

### PortalCam einschalten und verbinden

1.  **Setze einen vollen Akku ein.**  
    Unter ca. 10 % Ladung startet die PortalCam nicht bzw. beendet Aufnahmen automatisch.

2.  **Schalte die PortalCam ein.**  
    Halte die Akku-Taste ca. 2 Sekunden gedrückt und warte, bis die LED dauerhaft grün leuchtet (Standby, bereit).

3.  **Aktiviere am Smartphone WLAN und Bluetooth.**

4.  **Verbinde die PortalCam in LCC Scan.**  
    Öffne LCC Scan, tippe auf das Kamera-Symbol, wähle „Direct Connect“ (empfohlen) und dann die PortalCam aus der Liste. Folge den Hinweisen am Smartphone: Netzwerkwechsel akzeptieren; die Meldung, dass das Internet evtl. nicht verfügbar ist, ist normal.

5.  **Nur beim ersten Mal: Gib den Aktivierungscode ein.**  
    Leuchtet die LED gelb, den „Activation Code“ eingeben. Danach wird sie grün.

### Aufnahme starten und beenden

1.  **Lege in LCC Scan eine neue Aufnahme an.**  
    Vergib einen klaren, einheitlichen Namen (z. B. „Study\_VariantA\_Test01“) und wähle den passenden Aufnahmemodus (z. B. Indoor, Outdoor oder Night, je nach App-Version).

2.  **Stelle die PortalCam am Startpunkt ab.**  
    Auf den Boden, ein Stativ oder eine andere stabile Fläche. Lasse sie dort 3–5 Sekunden ruhig stehen.

3.  **Starte die Aufnahme in der App und nimm die PortalCam erst danach auf.**  
    So entsteht keine schiefe Bodenreferenz.

4.  **Wechsle in den Punktmodus.**  
    Tippe dazu auf das zweite Fenster. Im Punktmodus ist die Abdeckung des Scans besser zu erkennen.

5.  **Nimm die Szene nach Protokoll A oder B auf.**  
    Pausiere nur kurz: Lange Pausen können das Tracking verschlechtern. Bricht die Verbindung zum Smartphone ab, nimmt die PortalCam weiter auf; verbinde dich danach einfach wieder.

6.  **Beende die Aufnahme in der App und warte, bis gespeichert ist.**  
    Solange die LED schnell grün blinkt, wird gespeichert. Die PortalCam dann nicht ausschalten.

7.  **Prüfe direkt danach die Abdeckung im Viewer.**  
    Rot markierte Bereiche werden sehr wahrscheinlich nicht brauchbar rekonstruiert.

## Grundregeln (immer einhalten)

1.  **Langsam und gleichmäßig bewegen**  
    Keine ruckartigen Richtungswechsel, abrupten Drehungen oder plötzlichen Stopps; das ist wichtig für das Tracking. Drehe die Kamera nie aus dem Handgelenk, sondern drehe dich immer mit der Kamera mit.

2.  **Szene nicht verändern**  
    Während der Aufnahme sollte sich in der Szene nichts bewegen oder verändern. Veränderungen können das Tracking verschlechtern.

3.  **Immer Strukturen im Bild behalten**  
    Vermeide längere Blicke auf leere Wände, Decken oder leere Flächen. Beginne deshalb nie mit der Decke, außer sie hat deutliche Strukturen.

4.  **Kamera leicht nach unten neigen**  
    Standard sind ca. 10–20° nach unten. Variiere die Neigung zwischendurch.

5.  **Schräg statt frontal filmen**  
    Schräge Blickwinkel sind besser als frontale. So erfassen die seitlichen Kameras die meisten Details.

6.  **Abstand halten**  
    Halte Abstand zu Wänden, Türen, Schränken und Rahmen, lieber etwas mehr, als sich natürlich anfühlt.

7.  **Strukturierte Wege gehen**  
    Gehe in Rechtecken, im Zickzack, in Achten oder Spiralen und nutze kurze seitliche Passagen, vor allem in engen Bereichen. Vermeide lange gerade Strecken und zielloses Umherlaufen.

## Protokoll A: Objekt aufnehmen (1 Scan, ca. 2:00 Minuten)

Du nimmst das Objekt auf, indem du dich auf kreisförmigen Bahnen darum herumbewegst. Dabei erfasst du das Objekt aus mehreren Höhen und Abständen. So entstehen verschiedene „Ringe“ um das Objekt. Die genaue Anzahl ist nicht fest vorgeschrieben, **empfohlen sind jedoch mind. 3 Ringe**. Die Gesamtdauer von **ca. 2 Minuten** ist ein guter Richtwert, aber keine feste Vorgabe.

![Animation: Protokoll A: Objekt aufnehmen](media/PortalCam_Scanning_Guide/clip20.gif)

### Schritte

1.  **Platziere dich so, dass du einmal komplett um das Objekt herumgehen kannst.**

2.  **Achte darauf, dass das Objekt vollständig im Kamerabild ist.**  
    Wähle einen passenden Abstand: nicht zu nah, damit nichts abgeschnitten wird, und nicht zu weit, damit genug Details sichtbar bleiben. Halte diesen Abstand während der Bewegung möglichst konstant.

3.  **Starte die Aufnahme.**

4.  **Bewege dich auf einem vollständigen Kreis um das Objekt.**  
    Führe die Kamera dabei konstant auf das Objekt und halte die Bewegung langsam und gleichmäßig.

5.  **Wechsle nach einem vollständigen Umlauf auf den nächsten Ring.**  
    Verändere dafür Höhe und/oder Abstand leicht und gehe erneut einmal komplett um das Objekt herum.

6.  **Wiederhole dies für mehrere Ringe.**  
    Empfohlen sind mind. 3 Ringe, damit das Objekt aus genügend verschiedenen Blickwinkeln erfasst wird.

7.  **Beende die Aufnahme nach etwa 2 Minuten.**  
    Die genaue Dauer ist nicht entscheidend, solange das Objekt ruhig, vollständig und aus ausreichend vielen Perspektiven aufgenommen wurde.

## Protokoll B: Raum aufnehmen (1 Scan)

Ein Raum wird nach Möglichkeit in **drei Ebenen** aufgenommen: zuerst die mittlere, dann die untere, zuletzt die obere. Türen und Übergänge werden bewusst mit aufgenommen, damit die Räume im Modell sauber zusammenhängen. **Die folgende Animation zeigt eine typische Kameraführung.**

![Animation: Protokoll B: Raum aufnehmen](media/PortalCam_Scanning_Guide/clip1.gif)

### Schritte

1.  **Halte an jeder Tür kurz an.**  
    Vor der Tür 1–2 Sekunden stehen bleiben, eintreten, erneut kurz stehen bleiben und dann schräg in den Raum hinein beginnen.

    ![Animation: Halte an jeder Tür kurz an](media/PortalCam_Scanning_Guide/clip9.gif)

2.  **Nimm zuerst die mittlere Ebene auf.**  
    Auf Augenhöhe. Sie ist die Grundlage des Scans.

    ![Animation: Nimm zuerst die mittlere Ebene auf](media/PortalCam_Scanning_Guide/clip3.gif)

3.  **Nimm danach die untere Ebene auf.**  
    Böden, Möbelbeine und Tischunterseiten.

    ![Animation: Nimm danach die untere Ebene auf (1)](media/PortalCam_Scanning_Guide/clip4.gif) ![Animation: Nimm danach die untere Ebene auf (2)](media/PortalCam_Scanning_Guide/clip5.gif)

4.  **Nimm zuletzt die obere Ebene auf.**  
    Lampen, Decken, Bilder und Regale. Ist die Zeit knapp, haben mittlere und untere Ebene Vorrang.

    ![Animation: Nimm zuletzt die obere Ebene auf (1)](media/PortalCam_Scanning_Guide/clip6.gif) ![Animation: Nimm zuletzt die obere Ebene auf (2)](media/PortalCam_Scanning_Guide/clip7.gif)

5.  **Erfasse wichtige Bereiche zusätzlich im Detail.**  
    Mit einem seitlichen Zickzack oder einem Bogen um den Bereich.

    ![Animation: Erfasse wichtige Bereiche zusätzlich im Detail](media/PortalCam_Scanning_Guide/clip8.gif)

6.  **Gehe vor dem Verlassen kurz rückwärts.**  
    Bleibe dabei dem Raum zugewandt. So entsteht eine kurze Verbindungspassage zum nächsten Bereich.

    ![Animation: Gehe vor dem Verlassen kurz rückwärts](media/PortalCam_Scanning_Guide/clip10.gif)

7.  **Nimm jeden Türrahmen auf.**  
    Führe die Kamera beim Durchgehen in einem senkrechten Rechteck um den Türrahmen. Beim Verlassen eines Raums kommt der Türrahmen zuletzt.

    ![Animation: Nimm jeden Türrahmen auf](media/PortalCam_Scanning_Guide/clip2.gif)

8.  **Verbinde Räume über den Flur.**  
    Gehe im Flur eine kurze Verbindungspassage, bevor du den nächsten Raum betrittst. Betritt einen Raum nicht ohne Verbindungspassage erneut durch eine andere Tür: Solche Schleifen führen zu Drift und Doppelungen.

    ![Animation: Verbinde Räume über den Flur (1)](media/PortalCam_Scanning_Guide/clip18.gif) ![Animation: Verbinde Räume über den Flur (2)](media/PortalCam_Scanning_Guide/clip19.gif)

## Besondere Situationen

- **Fenster und helles Licht**  
    Gehe nicht hastig in sehr helle Bereiche (Fenster, Oberlichter, Glaswände) und stoppe kurz, damit sich die Belichtung stabilisiert. Blicke nur kurz direkt auf ein helles Fenster und überlasse es den seitlichen Kameras. Halte die Kamera an Fenstern tiefer, unter starkem Deckenlicht höher. Bei großen Fenstern und gut von außen beleuchteten Räumen lassen sich auch Details von draußen erfassen.

    ![Animation: Fenster und helles Licht](media/PortalCam_Scanning_Guide/clip11.gif)

- **Spiegel und Glas**  
    Blicke nie längere Zeit frontal auf einen Spiegel, sondern schräg im Winkel von 45–60°. Bewege dich im Bogen um spiegelnde Flächen und gehe nicht nah heran: Spiegel können Positionssprünge und Doppelungen verursachen.

- **Treppen**  
    Neige die Kamera 15–25° nach unten und gehe in Achten oder Spiralen statt gerade hinauf oder hinunter. Nimm beide Seiten des Geländers getrennt auf und blicke beim Wechsel des Treppenlaufs kurz zur Podestwand. Verbinde Stockwerke immer in dieser Reihenfolge: Raum, Verbindungspassage, Treppe, Podest, Verbindungspassage, nächster Raum. Gehe nie direkt von der Treppe in einen neuen Raum.

    ![Animation: Treppen (1)](media/PortalCam_Scanning_Guide/clip12.gif) ![Animation: Treppen (2)](media/PortalCam_Scanning_Guide/clip13.gif)

- **Enge Räume (Flure, Abstellkammern, kleine Bäder)**  
    Nutze senkrechte Auf- und Abbewegungen statt langer horizontaler Schwenks und kurze seitliche Schritte statt großer Schritte vorwärts. Halte etwas mehr Abstand zu den Wänden, als sich natürlich anfühlt. Extrem enge Räume nicht betreten, sondern möglichst von außen aufnehmen.

    ![Animation: Enge Räume](media/PortalCam_Scanning_Guide/clip14.gif)

- **Volle oder verwinkelte Räume**  
    Umgehe zentrale Objekte in Bögen und bevorzuge Wände mit Regalen, Kanten und Vorsprüngen. In begehbaren Schränken eine kleine Acht mit schrägen Blickwinkeln gehen; sehr enge Schränke nicht mit der Kamera betreten.

    ![Animation: Volle oder verwinkelte Räume](media/PortalCam_Scanning_Guide/clip17.gif)

- **Große offene Räume**  
    Beginne mit einem markanten Ankerobjekt (z. B. Kücheninsel, Kamin, Sofa oder Regal). Umkreise wichtige Objekte, statt sie ziellos zu kreuzen, und mische Vorwärts-, Rückwärts- und Seitwärtspassagen.

    ![Animation: Große offene Räume (1)](media/PortalCam_Scanning_Guide/clip15.gif) ![Animation: Große offene Räume (2)](media/PortalCam_Scanning_Guide/clip16.gif)

## Kurz-Checkliste

- An jeder Tür kurz anhalten und schräg eintreten

- Kamera ca. 10–20° nach unten, schräg statt frontal

- Ebenen in der Reihenfolge Mitte, unten, oben

- Wege als Rechteck, Zickzack oder Acht

- Abstand zu Wänden, Türen und Möbeln

- Vor dem Verlassen kurz rückwärts gehen, Türrahmen zuletzt

- Räume und Stockwerke mit kurzen Passagen verbinden

- Treppen in Achten, Kamera 15–25° nach unten

- Spiegel nur schräg (45–60°), nie nah heran

- Sehr enge Räume von außen aufnehmen

- In großen Räumen mit dem Ankerobjekt beginnen

- Nach dem Scan: Speichern abwarten und Abdeckung prüfen
