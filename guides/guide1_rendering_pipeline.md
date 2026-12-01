# Grundlagen der Echtzeit-3D-Rendering-Pipeline

Eine einführende Referenz darüber, wie eine GPU 3D-Geometrie in 2D-Bildpunkte umwandelt, welche Aufgaben die einzelnen Pipeline-Stufen übernehmen und warum die Anzahl der Bildpunkte die Rechenlast in den hinteren Pipeline-Stufen bestimmt – gestützt auf die Architekturbeschreibung der Echtzeit-Grafikpipeline von **Owens et al.** \[1\].

## 1. Überblick über die 3D-Rendering-Pipeline

Die **Echtzeit-3D-Rendering-Pipeline** beschreibt die feste Abfolge von Verarbeitungsschritten, mit der eine GPU eine 3D-Szenenbeschreibung (geometrische Primitive wie Dreiecke, definiert durch ihre Eckpunkte) in ein 2D-Rasterbild im Framebuffer überführt \[1\]. Sie kombiniert programmierbare Shader-Stufen mit fest verdrahteten (*Fixed-Function*) Hardware-Einheiten, um sowohl hohe Flexibilität als auch maximalen Datendurchsatz zu erreichen \[1\].

Die Pipeline gliedert sich in ein **Geometrie-Front-End** (pro Vertex bzw. pro Primitiv), eine **fest verdrahtete Rasterisierungseinheit** (*Fixed-Function*) und ein **Pixel-Back-End** (pro Fragment bzw. pro Pixel) \[1\]:

```mermaid
flowchart TD
    A[Vertex- & Index-Buffer] --> B["1. Vertex-Verarbeitung<br/>(Vertex Shader)"]
    B --> C[Primitiven-Assemblierung,<br/>Clipping & Culling]
    C --> D[2. Rasterisierung]
    D -->|Erzeugt Fragmente| E["3. Fragment-Verarbeitung<br/>(Fragment Shader)"]
    E --> F[4. Output Merger]
    F --> G[Framebuffer]
```

## 2. Geometrie-Front-End (Pro Vertex & Pro Primitiv)

### A. Eingabedaten (Vertex- & Index-Buffer)

Am Anfang der Pipeline stehen geometrische Grundformen (*Primitives*, in der Regel Dreiecke), die durch ihre Eckpunkte (**Vertices**) im Grafikspeicher (VRAM) beschrieben werden \[1\]:

* **Vertex-Buffer:** Speichert die Attribute jedes Vertex – typischerweise 3D-Positionskoordinaten $(x, y, z)$, Oberflächennormalen $(n_x, n_y, n_z)$, 2D-Texturkoordinaten $(u, v)$ sowie optionale Farb- oder Materialwerte \[1\].

* **Index-Buffer:** Verweist über Ganzzahl-Indizes auf bereits definierte Vertices, sodass benachbarte Dreiecke gemeinsame Eckpunkte teilen können, ohne deren Daten im Speicher zu duplizieren \[1\].

### B. Programmierbare Geometrie-Verarbeitung (Vertex- & Geometry-Shader)

Die eingelesenen Vertices durchlaufen anschließend programmierbare Shader-Einheiten \[1\]:

1. **Vertex-Shader (Pflichtstufe):** Wird für jeden eingehenden Vertex unabhängig ausgeführt und transformiert dessen 3D-Koordinaten aus dem lokalen Objektkoordinatensystem über Welt- und Kamerakoordinaten (Model-View-Projektion) in den **Clip-Space** \[1\]. Darüber hinaus kann der Vertex-Shader Pro-Vertex-Attribute wie Beleuchtungswerte oder Texturkoordinaten berechnen \[1\]. Da jeder Eingangs-Vertex unabhängig $1:1$ auf einen Ausgangs-Vertex abgebildet wird, kann die GPU bereits transformierte Vertices in einem **Post-Transform-Vertex-Cache** zwischenspeichern und bei erneuter Verwendung wiederverwenden \[1\].

2. **Geometry-Shader (Optional):** Arbeitet auf ganzen Primitiven (etwa einzelnen Dreiecken einschließlich Nachbarschaftsinformationen) und kann bestehende Primitive verwerfen oder neue Primitive dynamisch erzeugen, bevor diese an die Rasterisierung weitergegeben werden \[1\].

### C. Geometrie-Nachbearbeitung (Fixed-Function)

Nach den programmierbaren Geometrie-Stufen bereiten fest verdrahtete Einheiten die Primitive für die 2D-Bildfläche auf \[1\]:

1. **Primitiven-Assemblierung (*Primitive Assembly*):** Fasst den Strom transformierter Vertices zu zusammenhängenden Dreiecken zusammen \[1\].

2. **Clipping & Perspektivische Transformation:** Dreiecke, die teilweise außerhalb des Sichtvolumens (*View Frustum*) liegen, werden an dessen Grenzen beschnitten; vollständig außerhalb liegende Primitive werden verworfen \[1\]. Anschließend überführen die **perspektivische Division** ($\div w$) und die **Viewport-Transformation** die Koordinaten in den 2D-Bildschirmraum (*Screen Space*) \[1\]:
   

   $$
   \text{Clip-Space} \xrightarrow{\text{Perspektivische Division } (\div w)} \text{Normalisierte Gerätekoordinaten} \xrightarrow{\text{Viewport-Transformation}} \text{Screen Space}
   $$

3. **Back-Face-Culling:** Dreiecke, deren Umlaufrichtung (*Winding Order*) im Bildschirmraum zeigt, dass sie von der Kamera abgewandt sind, werden verworfen \[1\]. Bei geschlossenen 3D-Objekten wären diese Rückseiten ohnehin durch Vorderseiten verdeckt, sodass ihre weitere Verarbeitung eingespart wird \[1\].

## 3. Die Brücke: Rasterisierung (Fixed-Function-Hardware)

Die fest verdrahtete **Rasterisierungseinheit** schlägt die Brücke von der kontinuierlichen 3D-Geometrie zum diskreten 2D-Pixelraster, indem sie jedes sichtbare Dreieck in eine Menge von **Fragmenten** zerlegt \[1\]:

* **Abdeckungsprüfung & Fragment-Erzeugung:** Die Rasterisierung bestimmt, welche diskreten Pixelzentren (bzw. Sub-Pixel-Abtastpunkte beim Multisampling) innerhalb der Kanten eines Dreiecks liegen, und erzeugt für jede abgedeckte Position ein **Fragment** \[1\]. Ein Fragment ist ein Pixel-Kandidat mit Bildschirmkoordinaten $(x, y)$, Tiefenwert ($z$) und interpolierten Vertex-Attributen – noch kein fertiges Bildpixel, da überlappende Dreiecke an derselben Bildschirmposition konkurrierende Fragmente (**Overdraw**) erzeugen können \[1\].

* **Attribut-Interpolation:** Die in den Eckpunkten berechneten Werte (wie Texturkoordinaten, Normalen und Farben) werden perspektivkorrekt über die Fläche des Dreiecks hinweg für jedes Fragment interpoliert \[1\].

## 4. Pixel-Back-End (Pro Fragment & Pro Pixel)

### A. Fragment-Verarbeitung (Fragment-Shader)

Jedes erzeugte Fragment wird vom programmierbaren **Fragment-Shader** (auch *Pixel-Shader*) massiv parallel verarbeitet \[1\]:

* **Textur-Sampling & Beleuchtung:** Der Fragment-Shader liest Texturen aus dem Grafikspeicher (z. B. Farb-, Normal- oder Materialkarten), wertet Beleuchtungs- und Schattierungsgleichungen aus und berechnet die resultierende Fragmentfarbe (sowie optional einen modifizierten Tiefenwert) \[1\].

### B. Raster-Operationen (ROPs / Output Merger)

Fest verdrahtete **Raster-Operationen (*Raster Operations*, ROPs)** am Ende der Pipeline entscheiden über die endgültige Sichtbarkeit und schreiben die Pixel in den Ziel-Framebuffer \[1\]:

1. **Sichtbarkeits- und Tiefentests:** Der **Tiefentest (Z-Buffer)** vergleicht den Tiefenwert ($z$) des Fragments mit dem bereits an dieser Position gespeicherten Wert im Depth-Buffer und verwirft verdeckte Fragmente \[1\]. Ergänzend können **Stencil-** und **Alpha-Tests** durchgeführt werden \[1\].

2. **Early-Z-Optimierung:** Sofern der Fragment-Shader den Tiefenwert nicht selbst verändert, ziehen moderne GPUs den Tiefentest vor den Fragment-Shader (**Early-Z**), um verdeckte Fragmente noch vor aufwendigen Textur- und Beleuchtungsberechnungen auszusortieren \[1\].

3. **Farb-Blending & Framebuffer-Ausgabe:** Überlebende Fragmente werden über konfigurierbare Blending-Funktionen (etwa für halbtransparente Oberflächen) mit den bestehenden Farbwerten verrechnet und in den sichtbaren Framebuffer oder in Off-Screen-Render-Targets geschrieben \[1\].

## 5. Architektonische Konsequenzen für Auflösung & Rechenlast

Durch die Trennung der Pipeline in ein geometriegebundenes Front-End und ein pixelgebundenes Back-End verschiebt sich der Leistungsengpass bei steigender Zielauflösung deutlich \[1\]:

| Pipeline-Bereich | Ausführungseinheit | Abhängigkeit von der Bildschirmauflösung | 
| ----- | ----- | ----- | 
| **Vertex-Shader** | $1:1$ pro Vertex (mit Post-Transform-Cache) \[1\] | Unabhängig von der Pixelanzahl; skaliert mit der Geometrie-Komplexität \[1\]. | 
| **Rasterisierung & Fragment-Shader** | Pro abgedecktem Pixel bzw. Sub-Pixel-Sample (multipliziert mit Overdraw) \[1\] | Skaliert direkt mit der Anzahl der abgedeckten Bildpunkte \[1\]. | 
| **Raster-Operationen (ROPs) & Framebuffer** | Pro Fragment / Pixel in Farb- und Tiefenpuffern \[1\] | Skaliert direkt mit der Auflösung der Render-Targets \[1\]. | 

* **Vervierfachung der Pixellast bei 4K:** Während die Anzahl der Vertices und Dreiecke einer Szene bei einem Wechsel von **1080p (**$1920 \times 1080 \approx 2{,}07\text{ Mio.}$ **Pixel)** auf **4K (**$3840 \times 2160 \approx 8{,}29\text{ Mio.}$ **Pixel)** unverändert bleibt, vervierfacht sich die Anzahl der abgedeckten Pixel in den hinteren Stufen \[1\].

* **Rechen- und Bandbreitenengpass:** Mit dem vierfachen Pixelaufkommen (zusätzlich multipliziert durch Szenen-Overdraw) vervierfachen sich die Fragment-Shader-Aufrufe, Textur-Lookups sowie die Lese- und Schreibzugriffe der ROPs auf Farb- und Z-Buffer \[1\]. Da Fragment-Shading und Framebuffer-Zugriffe den größten Teil der GPU-Rechenzeit und Speicherbandbreite beanspruchen, bildet das Pixel-Back-End bei hohen Auflösungen den primären Flaschenhals \[1\].

## Quellenverzeichnis

* **\[1\]** J. D. Owens, M. Houston, D. Luebke, S. Green, J. E. Stone, und J. C. Phillips, „GPU Computing,“ *Proceedings of the IEEE*, Bd. 96, Nr. 5, S. 879–899, Mai 2008, doi: 10.1109/JPROC.2008.917757.