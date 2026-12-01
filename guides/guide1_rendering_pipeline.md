# Grundlagen der Echtzeit-3D-Rendering-Pipeline

Eine einführende Referenz darüber, wie eine GPU 3D-Geometrie in 2D-Bildpunkte umwandelt, welche Aufgaben die einzelnen Pipeline-Stufen übernehmen und warum die Anzahl der Bildpunkte die Rechenlast in den hinteren Pipeline-Stufen bestimmt – gestützt auf die Architekturbeschreibung der Echtzeit-Grafikpipeline von **Owens et al.** \[1\] sowie die Einordnung zur Bildauflösung aus **Yang et al.** \[2\].

---

## 1. Überblick über die 3D-Rendering-Pipeline

Die **Echtzeit-3D-Rendering-Pipeline** beschreibt die mehrstufige, vorwärtsgerichtete (*feed-forward*) Verarbeitungskette, mit der eine GPU eine 3D-Szenenbeschreibung (geometrische Primitive wie Dreiecke in einem 3D-Weltkoordinatensystem) in ein finales 2D-Rasterbild überführt \[1\]. Moderne GPUs kombinieren dabei **programmierbare Shader-Einheiten** mit unterstützenden, spezialisierten **Fixed-Function-Hardware-Einheiten**, um sowohl hohe Flexibilität als auch maximalen Datendurchsatz (Task- und Datenparallelität) zu erreichen \[1\].

Gemäß der kanonischen Pipeline-Darstellung von Owens et al. durchlaufen die Daten fünf aufeinanderfolgende Stufen – von den Vertex- und Primitiven-Operationen über die fest verdrahtete Rasterisierung bis hin zu den Fragment-Operationen und der abschließenden Bildzusammenführung (*Composition*) \[1\]:

```mermaid
flowchart TD
    A["Eingabedaten<br/>(Geometrische Primitive / Dreiecke im 3D-Raum)"] --> B["1. Vertex-Operationen<br/>(Programmierbarer Vertex-Shader)"]
    B --> C["2. Primitiven-Assemblierung<br/>(Dreiecke als Hardware-Grundprimitiv)"]
    C --> D["3. Rasterisierung<br/>(Fixed-Function-Hardware)"]
    D -->|Erzeugt Fragmente| E["4. Fragment-Operationen<br/>(Programmierbarer Fragment-Shader)"]
    E --> F["5. Composition / Render-Backend<br/>(Tiefentest & Bildzusammenführung)"]
    F --> G["Ausgabepuffer / Framebuffer<br/>(Finales Bild oder Textur für weitere Passes)"]
```

---

## 2. Geometrie-Verarbeitung (Pro Vertex & Pro Primitiv)

### A. Eingabedaten (Geometrische Primitive)

Am Anfang der Pipeline steht eine Liste geometrischer Grundformen (*Primitives*), typischerweise **Dreiecke**, die durch ihre Eckpunkte (**Vertices**) in einem 3D-Weltkoordinatensystem definiert sind \[1\]. Für den Zugriff auf Vertex- und Indexdaten nutzt die GPU spezielle Eingabeeinheiten (*Input Assembler* / *Vertex Index Fetch*) \[1\].

### B. Vertex-Operationen (Programmierbarer Vertex-Shader)

Die eingelesenen Vertices durchlaufen zunächst die **Vertex-Stufe** \[1\]:

- **Transformation & Pro-Vertex-Berechnungen:** Der **Vertex-Shader** wird für jeden eingehenden Vertex unabhängig und parallel ausgeführt \[1\]. Er transformiert die 3D-Koordinaten des Vertex in den **Bildschirmraum (*Screen Space*)** und kann zusätzliche Pro-Vertex-Attribute (wie Beleuchtungs- und Farbwerte anhand der Lichtquellen in der Szene) berechnen \[1\].
- **Hohe Datenparallelität:** Da typische 3D-Szenen Zehntausende bis Hunderttausende Vertices umfassen und jeder Vertex unabhängig von den anderen berechnet werden kann, eignet sich diese Stufe ideal für die massiv parallele Verarbeitung auf der GPU \[1\].

### C. Primitiven-Assemblierung & optionale Geometry-Shader

- **Primitiven-Assemblierung (*Primitive Assembly*):** Nach den Vertex-Operationen werden die einzelnen Vertices zu **Dreiecken** zusammengesetzt, dem grundlegenden hardwareunterstützten Primitiv moderner GPUs \[1\].
- **Geometry-Shader (DirectX-10-Generation):** Auf modernen Unified-Shader-Architekturen teilen sich die programmierbaren Recheneinheiten ihre Rechenzeit neben Vertex- und Fragment-Aufgaben auch mit Geometry-Shadern, die auf ganzen Primitiven arbeiten \[1\].

---

## 3. Die Brücke: Rasterisierung (Fixed-Function-Hardware)

Die **Rasterisierungsstufe** bildet das Bindeglied zwischen den geometrischen Primitiven und dem 2D-Pixelraster \[1\]:

- **Abdeckungsprüfung & Fragment-Erzeugung:** Die Rasterisierung bestimmt für jedes Dreieck, welche Bildschirm-Pixelpositionen (*Screen-Space Pixel Locations*) von ihm abgedeckt werden, und erzeugt an jeder abgedeckten Position ein **Fragment** \[1\].
- **Spezialhardware für hohe Effizienz:** Da die Berechnung der Pixelabdeckung pro Dreieck auf fest verdrahteter Spezialhardware (*Special-Purpose Hardware*) deutlich flächen- und rechenzeiteffizienter abläuft als auf allgemeinen Rechenkernen, bleibt die Rasterisierung auch in modernen programmierbaren GPUs eine feste Hardwareeinheit \[1\].
- **Mehrfachabdeckung pro Pixel:** Weil sich viele Dreiecke an derselben Bildschirmposition überlappen können, erzeugt die Rasterisierung unter Umständen mehrere konkurrierende Fragmente für ein und dasselbe Pixel \[1\]. Zusammen mit den Fragmenten werden die zugehörigen Vertex-Attribute (wie Farbdaten) für die nächste Stufe interpoliert \[1\].

---

## 4. Pixel-Verarbeitung & Bildzusammenführung (Pro Fragment & Pro Pixel)

### A. Fragment-Operationen (Fragment-Shader)

Jedes erzeugte Fragment wird vom programmierbaren **Fragment-Shader** (auch *Pixel-Shader*) massiv parallel verarbeitet \[1\]:

- **Textur-Sampling & Schattierung:** Mithilfe der interpolierten Vertex-Informationen und durch Lesezugriffe (*Gather*) auf den globalen Grafikspeicher in Form von **Texturen** (Bildern, die auf Oberflächen abgebildet werden) berechnet der Fragment-Shader die endgültige Farbe jedes Fragments \[1\].
- **Rechenintensivste Stufe:** Da Echtzeit-Anwendungen Milliarden von Pixeln pro Sekunde erfordern und jedes Pixel hunderte oder mehr Operationen ausführen kann, stellen die Fragment-Operationen typischerweise die **rechenintensivste Stufe** der gesamten Grafikpipeline dar \[1\].

### B. Composition & Render-Backend

In der letzten Stufe der Pipeline (**Composition**, in Hardware-Diagrammen auch als *Render Backend* dargestellt) werden die schattierten Fragmente zum fertigen 2D-Bild zusammengesetzt \[1\]:

- **Sichtbarkeitsentscheidung (Tiefentest):** Da an einer Pixelposition mehrere Fragmente verschiedener Dreiecke vorliegen können, werden diese zu einem einzigen Farbwert pro Pixel zusammengeführt – üblicherweise, indem das der Kamera am nächsten liegende Fragment beibehalten wird (gestützt durch Tiefen- und Stencil-Puffer wie *ZCull* bzw. *Hierarchical Z and Stencil*) \[1\].
- **Blending & Multi-Pass-Ausgabe:** Über Blending-Einheiten und Caches (Color- und Z-Caches) werden die finalen Pixelwerte in den Ausgabepuffer geschrieben \[1\]. Bei mehrstufigen Rendering-Verfahren kann das erzeugte Bild im globalen Speicher abgelegt und in nachfolgenden Passes der Grafikpipeline wieder als Textur eingelesen werden \[1\].

---

## 5. Architektonische Konsequenzen für Auflösung & Rechenlast

Durch die Aufgabenteilung zwischen Geometrie-Stufen (pro Vertex / pro Primitiv) und Pixel-Stufen (pro Fragment / pro Pixel) sowie die Prinzipien der GPU-Architektur ergeben sich direkte Folgen für die Lastverteilung \[1\]:

| Pipeline-Bereich | Verarbeitungseinheit | Abhängigkeit von Geometrie und Auflösung |
| :--- | :--- | :--- |
| **Vertex-Operationen** | Parallel pro Vertex \[1\] | Hängt von der Anzahl der Vertices in der Szene ab; unabhängig von der Pixelanzahl \[1\]. |
| **Rasterisierung & Fragment-Operationen** | Pro abgedeckter Pixelposition und Fragment (bei überlappenden Dreiecken mehrfach pro Pixel) \[1\] | Skaliert mit der Anzahl der abgedeckten Bildschirm-Pixel und der Komplexität der Fragment-Shader \[1\]. |
| **Composition / Render-Backend** | Pro Fragment / Pixel in Farb- und Tiefenpuffern \[1\] | Skaliert mit der Auflösung des Zielpuffers und der Speicherbandbreite für Farb- und Tiefenzugriffe \[1\]. |

- **Lastverteilung (*Load Balancing*):** Wie in jeder Pipeline bestimmt die langsamste Stufe den Gesamtdurchsatz \[1\]. Auf modernen Unified-Shader-Architekturen teilen sich die programmierbaren Recheneinheiten die Arbeit zwischen Vertex-, Geometry- und Fragment-Shadern flexibel auf, doch bleibt die Fragment-Stufe bei hohen Pixelzahlen meist der dominante Verbraucher von Rechenleistung \[1\].
- **Rechenleistung vs. Speicherbandbreite:** Auf GPUs sind arithmetische Operationen vergleichsweise günstig, während **Speicherbandbreite** eine kostbare Ressource darstellt \[1\]. Speicherintensive Zugriffe auf Texturen sowie Farb- und Tiefenpuffer belasten daher besonders die hinteren Stufen der Pipeline \[1\].
- **Steigende Zielauflösungen als Treiber für Temporal Upsampling:** Wenn moderne Anwendungen auf hohe Zielauflösungen abzielen (z. B. der Sprung von $1920\times1080$ auf $3840\times2160$ Pixel), steigt die Arbeitslast in den Fragment- und Pixel-Stufen stark an \[2\]. Genau hier setzen Verfahren wie **Temporal Upsampling** an, indem sie die Rasterisierung und das Shading in einer geringeren internen Auflösung ausführen und die volle Zielauflösung erst zeitlich über mehrere Frames hinweg rekonstruieren \[2\].

---

## Quellenverzeichnis

- **[1]** J. D. Owens, M. Houston, D. Luebke, S. Green, J. E. Stone, und J. C. Phillips, „GPU Computing,“ *Proceedings of the IEEE*, Bd. 96, Nr. 5, S. 879–899, Mai 2008, doi: 10.1109/JPROC.2008.917757.
- **[2]** L. Yang, S. Liu, und M. Salvi, „A Survey of Temporal Antialiasing Techniques,“ *Computer Graphics Forum*, Bd. 39, Nr. 2, S. 607–621, 2020, doi: 10.1111/cgf.14018.