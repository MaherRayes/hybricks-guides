# Gaussian Splat in Unity3D importieren

*Kurzanleitung für den Import einer exportierten PLY-Datei mit dem LeanSplat-Plugin*

> **Wichtig:** Diese Anleitung nutzt direkt das Beispielprojekt aus dem LeanSplat-Repository. Es ist daher nicht notwendig, zuerst ein leeres Unity-Projekt anzulegen.

## 1. Unity installieren

**Installiere Unity in der Version** 6000.4.7f1. Verwende dafür den folgenden Link:

<https://unity.com/releases/editor/whats-new/6000.4.7f1>

## 2. Plugin-Repository herunterladen und Projekt öffnen

**Lade das Repository** [UnityGaussianSplatting](https://github.com/MaherRayes/LeanSplat/releases/tag/v1.0.0) herunter oder klone es mit [Git](https://github.com/MaherRayes/LeanSplat). Öffne danach den Ordner **projects/GaussianExample** als Unity-Projekt.

### Empfohlener Ablauf

1.  Unity Hub starten.

2.  Auf "Add" bzw. "Add project from disk" gehen.

3.  Den Ordner "projects/GaussianExample" aus dem Repository auswählen.

4.  Warten, bis Unity das Projekt vollständig geöffnet hat.

## 3. Beispielszene öffnen

**Öffne im Projekt die Beispielszene** GSTestScene. In dieser Szene ist der Renderer bereits vorbereitet, sodass der Import leichter nachvollzogen werden kann.

## 4. Den exportierten Splat importieren

**Für den Import wird normalerweise die exportierte** PLY-Datei verwendet.

5.  In Unity oben im Menü auf Tools -> Gaussian Splats -> Create GaussianSplatAsset klicken.

6.  Bei "Input PLY/SPZ File" die exportierte PLY-Datei auswählen.

7.  Einen Ausgabeordner im Unity-Projekt wählen.

8.  Auf "Create Asset" klicken.

**Ergebnis:** Unity erstellt daraus ein GaussianSplat-Asset, das anschließend in der Szene verwendet werden kann.

## 5. Das importierte Asset in der Szene verwenden

Nach dem Import muss das erzeugte Asset dem Renderer zugewiesen werden.

9.  Das GameObject „GaussianSplats“ in der Szene auswählen (Links unter „Hierarchy“).

10. Das neu erzeugte GaussianSplat-Asset in das passende Asset-Feld des Renderers (Rechts) ziehen.

11. Im Scene View prüfen, ob der Splat korrekt angezeigt wird.

## 6. Wichtige Hinweise

| **Thema**   | **Hinweis**                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| Grafik-API  | Für Windows-Export sollte das Projekt mit DX12 oder Vulkan verwendet werden. DX11 ist für dieses Plugin nicht geeignet.   |
| Dateiformat | Für diesen Workflow ist PLY in der Regel das wichtigste Importformat.                                                     |
| Ausrichtung | Falls das Modell falsch gedreht oder gespiegelt erscheint, muss meist nur die Transform des GameObjects angepasst werden. |

## 7. Als Webanwendung exportieren

LeanSplat kann die Szene als Webanwendung für den Browser exportieren. Dafür muss das Projekt auf WebGPU und den FFX-Sorter umgestellt werden. Voraussetzung: Das Modul "Web Build Support" ist über den Unity Hub installiert.

1.  Grafik-API einstellen: Edit -> Project Settings -> Player öffnen, den Reiter "Web" wählen und unter "Other Settings" die Option "Auto Graphics API" deaktivieren. In der Liste "Graphics APIs" muss "WebGPU" an erster Stelle stehen.

2.  Plattform wechseln: File -> Build Profiles öffnen, die Plattform "Web" auswählen und auf "Switch Platform" klicken.

3.  Code-Optimierung wählen: Im selben Fenster bei "Code Optimization" die Option "Runtime Speed" einstellen.

4.  Optional – kleinere Dateigröße: Unter Project Settings -> Player -> Publishing Settings das "Compression Format" auf "Brotli" stellen. Der Build wird kleiner, das Erstellen dauert aber länger. Der Webserver muss die Dateien dann mit dem Header "Content-Encoding: br" ausliefern, sonst lädt die Anwendung nicht.

5.  Sorter umstellen: In der Hierarchy das GameObject "GSGlobalSettings" auswählen und im Inspector "Sort Mode" auf "FFX" stellen. Das ist der einzige Sorter, der im Web unterstützt wird. Bleibt "Radix" eingestellt, wechselt das Plugin im Web-Build automatisch auf FFX.

6.  Optional – schnellere Darstellung: In derselben Komponente lassen sich "Render Target Precision" (10 Bit oder 8 Bit statt 16 Bit) und "FFX Sort Key Precision" (24 Bit oder 16 Bit statt 32 Bit, am besten zusammen mit "Stable Culling") reduzieren. Das erhöht die Bildrate, kostet aber etwas Bildqualität. "Enable Frustum Culling" sollte aktiviert bleiben.

7.  Build erstellen: In den Build Profiles auf "Build And Run" klicken. Unity startet einen lokalen Webserver und öffnet die Anwendung im Browser.

Hinweis: Die Anwendung benötigt einen Browser mit WebGPU-Unterstützung, zum Beispiel eine aktuelle Version von Chrome oder Edge. Die Datei index.html lässt sich nicht per Doppelklick öffnen; sie muss über einen Webserver geladen werden.

## 8. Kurzfassung

- Unity 6000.4.7f1 installieren.

- Das Repository LeanSplat herunterladen.

- Den Ordner projects/GaussianExample als Projekt öffnen.

- Die Szene GSTestScene öffnen.

- Über Tools -> Gaussian Splats -> Create GaussianSplatAsset die PLY-Datei importieren.

- Das erzeugte Asset dem GaussianSplatRenderer zuweisen.
