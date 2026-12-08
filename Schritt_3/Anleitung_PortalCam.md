# PortalCam → LCC Studio → Unity (UnityGaussianSplatting)

*Eindeutige Schritt-für-Schritt-Anleitung für Einsteiger*

## Begriffe (damit du weißt, was wohin gehört)

1.  **„Splat“ = Gaussian Splat Datei** → **.ply** (das ist eure fotorealistische Darstellung).

2.  **„Collision“ = Kollisions-Modell** → dafür nutzt man in Unity am einfachsten ein **dreieckiges Mesh**, z.B. **.obj**, und macht daraus einen **MeshCollider**.

## Teil 0: Vorbereitung (einmalig pro PC/Telefon)

3.  Prüfe deinen PC: **LCC Studio braucht Windows 10/11 und eine NVIDIA-GPU mit CUDA; AMD-GPUs werden laut Guide nicht unterstützt.**  
    <https://xgrids.com/intl/support/download?page=LCCStudio>

4.  Installiere **LCC Scan** auf dem Smartphone:

      - iOS: im App Store nach „LCC Scan“ suchen.

      - Android: im Android Store nach „LCC Scan“ suchen.

5.  Installiere **LCC Studio** am PC und logge dich mit einem **XGRIDS-Account** ein (Account wird für die Lizenz/Activation gebraucht).

6.  Öffne **LCC Studio → Settings** und setze **Project Path** auf einen Ordner **auf einer schnellen SSD** (nicht im Installationsordner). Das ist laut Doku der wichtigste Performance-Schritt.

## Teil 1: PortalCam einschalten & verbinden (Direct Connect)

7.  Lade einen Akku **voll** und setze ihn ein. Wichtig: Unter \~10% kann die PortalCam nicht starten bzw. stoppt Aufnahmen automatisch.

8.  **Einschalten:** Halte den **Battery-Button** ca. **2 Sekunden** gedrückt.

9.  Warte bis die LED **solid green** zeigt (= Standby, bereit).

10. Aktiviere am Smartphone: **WLAN + Bluetooth.**

11. Öffne **LCC Scan** und tippe auf das **Kamera-Icon**.

12. Wähle **Direct Connect** (empfohlen) und wähle die PortalCam aus der Liste.

13. Folge den Hinweisen am Handy (Netzwerkwechsel akzeptieren; „Internet evtl. nicht verfügbar“ ist normal).

14. **Nur beim ersten Mal:** Wenn die LED **gelb** ist, gib den **Activation Code** ein → danach wird die LED **grün**.

## Teil 2: Scan aufnehmen (LCC Scan)

15. Erstelle in **LCC Scan** ein **neues Projekt** (Name klar/konsequent, z.B. Study\_VariantA\_Test01).

16. Wähle den passenden Aufnahme-Modus (z.B. Indoor/Outdoor/Night – je nach App-Version).

17. Stelle dich an den Startpunkt, stelle die PortalCam auf den boden.

18. **Start der Aufnahme mit der LCC App**.

19. Laufe **langsam und gleichmäßig**, keine ruckartigen Richtungswechsel (wichtig für Tracking).

20. Wenn du kurz stoppen musst: **Pause nur kurz nutzen** (lange Pausen/Änderungen in der Szene können Tracking verschlechtern).

21. Wenn die Handy-Verbindung abbricht: **Die PortalCam nimmt weiter auf**. Danach einfach wieder verbinden.

22. **Stop der Aufnahme via LCC App.**

23. Warte, bis Speichern fertig ist: **Fast-flashing green = Speichern → nicht ausschalten**.

24. Öffne direkt danach den Viewer/Coverage-Check: **Rote Bereiche = dort kommt sehr wahrscheinlich keine brauchbare Rekonstruktion raus.**

## Teil 3: Daten per USB auf den PC kopieren

25. Bringe die PortalCam in **Standby** (LED **solid green**).

26. **USB-Modus aktivieren in den Einstellungen, bei eingeschalteter Kamera.**

27. Verbinde PortalCam per **USB-C** mit dem PC.

28. Kopiere den **kompletten Projektordner** von der PortalCam auf deine **SSD** (z.B. 01\_Raw/Study\_VariantA\_Test01/).

29. **Sicher entfernen/Eject** am PC, dann PortalCam ausschalten.

## Teil 4: LCC Studio Import + wichtige Einstellungen

30. Starte **LCC Studio**.

31. In LCC Studio: **Create/Generate** starten und die **Raw-Daten** (dein kopierter Projektordner) auswählen. LCC Studio kann aus Raw-Daten Modelle u.a. als **.lcc** und **.ply** erzeugen.

32. Starte die Verarbeitung mit **folgenden Einstellungen:**

    - 8M Splats
    - Reconstructionmode slow
    - Portability off

    und warte, bis der Scan als „Generated“/fertig erscheint.

## Teil 5: Export in LCC Studio (Splat + Collision)

33. Öffne deinen fertigen Scan in LCC Studio und klicke **Export**.

34. Exportiere **all Gaussian Splat als .PLY**:

    - .PLY ist laut Manual **Standard 3DGS Format** und **kompatibel mit UE/Unity 3D Gaussian Plugins**.

35. Speichere die .ply in 02\_Exports/Splat/ (z.B. Study\_VariantA\_Test01.ply).

36. Exportiere zusätzlich ein **Mesh für Collision**:

37. **Mesh Export**

38. Speichere die .obj in 02\_Exports/Collision/ (z.B. Study\_VariantA\_Test01\_collision.obj).

39. (Optionaler Check) In LCC Studio gibt es eine **Collision**-Option (ein/aus). Wenn die Collision-Datei fehlt, gibt es eine Meldung.

## Teil 6: Unity vorbereiten (UnityGaussianSplatting von aras-p)

40. Lade das Repo **aras-p/UnityGaussianSplatting** und öffne das Unity-Projekt unter projects/GaussianExample (Unity 2022.3 wird im Readme genannt).

41. Stelle sicher: Auf Windows braucht das Projekt **DX12 oder Vulkan** (DX11 geht nicht).

42. Kopiere deine exportierte **.ply** in dein Unity-Projekt (z.B. Assets/Scans/Test01/).

## Teil 7: PLY in Unity importieren (Splat sichtbar machen)

43. Öffne in Unity das Menü **Tools → Gaussian Splats → Create GaussianSplatAsset**.

44. Wähle bei **Input PLY/SPZ File** deine exportierte **.ply** aus.

45. Wähle eine **Kompressionsstufe** (für erste Tests: eher „Low/Very Low“, damit es schneller/kleiner ist).

46. Klicke **Create Asset**. Danach sollte ein **GaussianSplat Asset** + Datenfiles entstehen.

47. Platziere in der Szene ein Objekt mit **GaussianSplatRenderer** und weise im Inspector das neue **Asset** zu.

48. Wenn das Modell „schief“ wirkt: In der Doku steht, dass manche PLYs (z.B. aus den Paper-Daten) rotiert/gespiegelt sein können → dann in Unity Transform drehen/spiegeln.
