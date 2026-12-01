# Funktionsweise von AMD FidelityFX Super Resolution 2.0 (FSR 2.0)

Ein technischer Begleitleitfaden, der auf den Grundlagen der Echtzeit-3D-Rendering-Pipeline **\[1\]** sowie der Theorie des Temporal Anti-Aliasing (TAA) und Temporal Upsampling **\[2\]** aufbaut und die Architektur, den Datenfluss sowie die einzelnen Verarbeitungsschritte von **AMD FidelityFX Super Resolution 2.0 (FSR 2.0)** anhand der GDC-2022-Spezifikation von **Riley und Arcila** **\[3\]** aufschlüsselt.

## 1. Einordnung und Paradigmenwechsel: Von Spatial zu Temporal

Um FSR 2.0 in die Gesamtarchitektur einzuordnen, ist die Abgrenzung zum Vorgänger (FSR 1.0) sowie zum klassischen TAA entscheidend **\[2, 3\]**:

* **FSR 1.0 (Spatial Upscaling):** FSR 1.0 arbeitet als reiner räumlicher (*spatial*) Upscaler auf Basis eines einzelnen, bereits kantengeglätteten und post-prozessierten Frames **\[3\]**. Da keine Informationen aus vorherigen Frames genutzt werden, kann das Verfahren keine Subpixel-Details rekonstruieren, die im aktuellen Einzelbild nicht abgetastet wurden **\[2, 3\]**.

* **FSR 2.0 (Temporal Upscaling):** FSR 2.0 ist ein zeitlicher (*temporal*) Upscaling-Algorithmus, der – wie im allgemeinen Temporal-Upsampling-Modell beschrieben **\[2\]** – Subpixel-Informationen über mehrere aufeinanderfolgende Frames hinweg sammelt, reprojiziert und in einem hochaufgelösten Zielpuffer akkumuliert **\[2, 3\]**.

  * **Direkter Ersatz für TAA:** In der Rendering-Pipeline ersetzt FSR 2.0 den regulären TAA-Pass vollständig und übernimmt Kantenglättung (*Anti-Aliasing*) sowie Hochskalierung (*Upscaling*) in einem gemeinsamen Prozess vor den abschließenden Post-Processing-Schritten und der 2D-UI-Überlagerung **\[2, 3\]**.

  * **Analytische Rekonstruktion ohne Machine Learning:** Im Gegensatz zu KI-basierten Ansätzen verwendet FSR 2.0 keine neuronalen Netze und benötigt keine spezialisierte Machine-Learning-Hardware **\[3\]**. Stattdessen nutzt es handoptimierte analytische Signalverarbeitungs- und Heuristik-Passes, die auf Standard-Shader-Einheiten einer breiten Palette von GPUs (einschließlich älterer AMD- sowie NVIDIA-Grafikkarten) ausgeführt werden **\[1, 3\]**.

## 2. Pipeline-Integration und Eingabedaten (Inputs)

Wie in den Grundlagen zur Rendering-Pipeline und zu TAA dargestellt, findet das Rendering der 3D-Szene (Vertex-Operationen, Rasterisierung, Fragment-Shading und Composition) bei Temporal Upsampling in einer reduzierten internen Auflösung statt, um die Rechenlast in den Fragment-Operationen zu senken **\[1, 2, 3\]**. FSR 2.0 ersetzt den TAA-Pass nach der Composition-Stufe und überführt das Bild von der internen Render-Auflösung in die volle Zielauflösung **\[2, 3\]**:

```mermaid
flowchart TD
    subgraph RENDER ["3D-Rendering-Pipeline (Interne Render-Auflösung, Stufen 1–5)"]
        J["Subpixel-Jitter-Offset<br/>(Halton-Sequenz, 8 × Scale² Phasen)"] --> VS["1. Vertex-Operationen<br/>(Programmierbarer Vertex-Shader)"]
        VS --> PA["2. Primitiven-Assemblierung<br/>(Dreiecke)"]
        PA --> R["3. Rasterisierung<br/>(Fixed-Function-Hardware)"]
        R -->|Erzeugt Fragmente| FS["4. Fragment-Operationen<br/>(Fragment-Shader + negativer MipMap-Bias)"]
        FS --> OM["5. Composition / Render-Backend<br/>(Tiefentest & Puffer-Ausgabe)"]
    end

    OM --> CB["Color Buffer (s_n)<br/>(Aliased, linearer HDR-Raum)"]
    OM --> DB["Depth Buffer (z)<br/>(Tiefenwerte, Render-Auflösung)"]
    OM --> MV["Motion Vector Buffer<br/>(2D-Verschiebung, Render-Auflösung)"]
    OM -.->|Optional| MASK["Reactive & Transparency Masks<br/>(Partikel, Transparenz)"]
    HIST_IN[("History Buffer (f_{n-1})<br/>(Volle Zielauflösung, Frame n-1)")]

    subgraph FSR ["6. FSR-2.0-Pass (Ersetzt TAA, Übergang Render- → Zielauflösung)"]
        S1["Schritt 1: Reconstruct & Dilate<br/>(Dilated Depth, Dilated Motion Vectors & Previous Depth)"]
        S2["Schritt 2: Depth Clip / Disocclusion Detection<br/>(Erkennung neu aufgedeckter Bereiche)"]
        S3["Schritt 3: Adjust Input Color<br/>(Invertierbares Tone-Mapping & Auto-Exposure)"]
        S4["Schritt 4: Lock / Thin-Feature Tracking<br/>(Erkennung & Sperrung feiner Strukturen)"]
        S5["Schritt 5: Accumulate<br/>(Lanczos-Resampling, Clamping & Zielraster-Blending)"]
        S6["Schritt 6: RCAS<br/>(Robust Contrast-Adaptive Sharpening)"]

        S1 --> S2 --> S3 --> S4 --> S5 --> S6
    end

    DB & MV --> S1
    DB --> S2
    CB --> S3
    CB --> S4
    HIST_IN & CB & MASK --> S5

    S5 -->|Speichert neue Historie| HIST_OUT[("History Buffer (f_n)<br/>(Volle Zielauflösung, Frame n+1)")]
    S6 --> FB["Ausgabepuffer / Framebuffer (Volle Zielauflösung)<br/>(Nachfolgendes Post-Processing & 2D-UI)"]
```

### Benötigte Eingabedaten (Inputs)

FSR 2.0 greift an denselben Pipeline-Schnittstellen wie TAA an und benötigt folgende Eingabedaten **\[2, 3\]**:

1. **Color Buffer (Jittered, linearer HDR-Raum):** Das in der niedrigeren internen Renderauflösung berechnete Farbbild *ohne* vorheriges TAA oder nicht-lineares Tone-Mapping **\[2, 3\]**. Die Kamera wird pro Frame über einen Subpixel-Versatz (*Jitter*, basierend auf einer Halton-Sequenz) in der Projektionsmatrix verschoben, sodass über mehrere Frames hinweg unterschiedliche Subpixel-Positionen der Geometrie abgetastet werden **\[2, 3\]**. Da die Zielauflösung höher ist als die Renderauflösung, skaliert FSR 2.0 die Anzahl der Jitter-Phasen quadratisch mit dem Skalierungsfaktor ($\text{Phasen} = 8 \times \text{Skalierungsfaktor}^2$) **\[3\]**.

2. **Depth Buffer (Tiefenpuffer):** Enthält die Tiefeninformationen der gerenderten Szene in Renderauflösung und dient der Erkennung von Objektkanten sowie Verdeckungsänderungen (*Disocclusions*) **\[1, 2, 3\]**.

3. **Motion Vectors (Bewegungsvektoren):** Ein 2D-Vektorfeld in Renderauflösung, das die Bildschirmverschiebung jedes Pixels zwischen dem vorherigen und dem aktuellen Frame abbildet **\[2, 3\]**.

4. **Spezialisierte Masken (optional, für höhere Bildstabilität):** Da transparente Effekte oder Partikel häufig keine eigenen Bewegungsvektoren in den Motion-Vector-Buffer schreiben, unterstützt die FSR-2.0-API zusätzliche Masken **\[3\]**:

   * **Reactive Mask:** Kennzeichnet Pixel mit schnellen Änderungen ohne gültige Bewegungsvektoren (z. B. Partikel, Funken, Wasser- oder transparente Effekte) und weist FSR 2.0 an, dem aktuellen Frame stärker zu vertrauen als der Historie **\[3\]**.

   * **Transparency & Composition Mask:** Unterstützt die korrekte Rekonstruktion bei komplexen Überlagerungen transparenter Oberflächen über opaken Hintergründen **\[3\]**.

## 3. Die Pipeline von FSR 2.0 (Schritt-für-Schritt)

Während ein klassischer TAA-Pass konzeptionell in Reprojektion, History Validation und Akkumulation gegliedert ist **\[2\]**, zerlegt FSR 2.0 diese Aufgaben in eine spezialisierte Kette aus Compute-Shader-Passes **\[3\]**:

### Schritt 1: Tiefen- und Bewegungsvektor-Rekonstruktion (Reconstruct & Dilate)

* **Vordergrund-Dilatation (*Depth & Motion Vector Dilation*):** Wie bereits bei TAA beschrieben, lassen sich Bewegungsvektoren an Objektkanten nicht einfach mitteln, ohne Treppenartefakte zu erzeugen **\[2\]**. FSR 2.0 untersucht daher in einer lokalen Pixelnachbarschaft des Tiefenpuffers, welches Pixel der Kamera am nächsten liegt (Vordergrundobjekt), und übernimmt dessen Bewegungsvektor sowie Tiefenwert (*Dilated Motion Vectors* und *Dilated Depth*) für die Kantenrekonstruktion **\[3\]**. Dadurch werden bewegte Objektkonturen sauber ohne Hintergrund-Einblutungen reprojiziert **\[3\]**.

* **Rekonstruktion der vorherigen Tiefe (*Previous Depth*):** Zusätzlich projiziert FSR 2.0 die Tiefenwerte des aktuellen Frames anhand der Bewegungsvektoren an ihre Position im vorherigen Frame zurück, um die Tiefe des letzten Frames (*Previous Depth*) für die nachfolgende Verdeckungsprüfung bereitzustellen **\[3\]**.

### Schritt 2: Verdeckungserkennung (Depth Clip / Disocclusion Detection)

* Wenn ein bewegtes Vordergrundobjekt einen zuvor verdeckten Hintergrund freigibt (**Disocclusion**), enthält der *History Buffer* an dieser Position noch veraltete Farbinformationen des Vordergrundobjekts **\[2, 3\]**.

* FSR 2.0 vergleicht die aktuelle Tiefe mit der rekonstruierten vorherigen Tiefe (*Previous Depth*), um solche neu aufgedeckten Bereiche über eine Disocclusion-Maske zu identifizieren **\[2, 3\]**. Für betroffene Pixel wird das Gewicht der historischen Daten stark reduziert bzw. verworfen, um Geisterbilder (*Ghosting*) zu unterbinden **\[2, 3\]**.

### Schritt 3: Farbraum-Anpassung und Auto-Exposure (Adjust Input Color)

* Da FSR 2.0 im linearen HDR-Farbraum arbeitet, können extrem helle Subpixel-Samples (*Fireflies*) beim zeitlichen Mitteln benachbarte dunkle Pixel überstrahlen **\[2, 3\]**.

* Analog zu den in der TAA-Literatur beschriebenen Verfahren **\[2\]** wendet FSR 2.0 vor der Akkumulation eine **invertierbare Tone-Mapping-Kurve** (unter Einbezug eines internen oder engine-seitigen Auto-Exposure-Werts) an und rechnet das Ergebnis nach der Akkumulation wieder in den linearen HDR-Raum zurück **\[3\]**.

### Schritt 4: Erkennung und Sperrung feiner Strukturen (Lock / Thin-Feature Tracking)

* Dünne geometrische Strukturen (z. B. Stromleitungen, Zäune oder feine Vegetation) fallen in der niedrigeren Renderauflösung oft zwischen die Abtastpunkte eines einzelnen Frames und würden durch aggressives Neighborhood Clamping weggeschnitten oder zum Flimmern (*Shimmering*) gebracht **\[2, 3\]**.

* FSR 2.0 verfolgt die zeitliche Konsistenz und Luminanzkontraste solcher Subpixel-Details über mehrere Frames hinweg und versieht stabile Details mit einem **Lock-Status** **\[3\]**. Solange keine Disocclusion oder starke Farbabweichung auftritt, schützt dieser Lock die feinen Details vor dem Überschreiben **\[3\]**.

### Schritt 5: Reprojektion, History Rectification und Akkumulation (Accumulate)

* **Hochwertiges Resampling:** Mithilfe der dilatierten Bewegungsvektoren wird der hochaufgelöste **History Buffer** abgetastet **\[3\]**. Um den bei wiederholter bilinearer Filterung auftretenden *Resampling Blur* zu vermeiden **\[2\]**, verwendet FSR 2.0 einen **Lanczos-ähnlichen Rekonstruktionsfilter** **\[3\]**.

* **Neighborhood Clamping / Rectification:** Zur Unterdrückung verbleibender Abweichungen (z. B. durch sich ändernde Beleuchtung oder Schatten) wird die reprojizierte Historienfarbe – wie im TAA-Standardmodell **\[2\]** – gegen die lokale Farbverteilung der aktuellen Pixelnachbarschaft abgeglichen und begrenzt (*Clamping/Clipping*) **\[2, 3\]**.

* **Skalierungsbewusste Akkumulation:** Die validierte Historie wird mit den neu gejitterten Eingabepixeln im Zielraster verschmolzen und als neuer *History Buffer* für den nächsten Frame gespeichert **\[2, 3\]**. Dabei steuern Disocclusion-Maske, Lock-Status und *Reactive Mask* das Mischungsverhältnis dynamisch **\[3\]**.

### Schritt 6: Kontrastadaptive Nachschärfung (RCAS)

* Abschließend durchläuft das hochskalierte Bild den aus FSR 1.0 bekannten **RCAS-Pass (*Robust Contrast-Adaptive Sharpening*)** **\[3\]**.

* RCAS hebt lokale Kontraste und feine Texturdetails gezielt an, begrenzt die Schärfung jedoch an bereits stark kontrastreichen Kanten, um Überschärfungsartefakte (*Ringing* / *Halos*) zu vermeiden **\[3\]**. Danach folgen die regulären Post-Processing-Passes (z. B. Bloom, Tone-Mapping) sowie die 2D-UI in voller Zielauflösung **\[2, 3\]**.

## 4. Qualitätsmodi, Skalierungsfaktoren und MipMap-Bias

FSR 2.0 definiert standardisierte Qualitätsstufen, die das Verhältnis zwischen interner Renderauflösung und Ausgabeauflösung festlegen **\[3\]**:

| Qualitätsmodus | Skalierungsfaktor (pro Achse) | Interne Auflösung (bezogen auf Zielauflösung) | Beispiel (Ziel: $3840 \times 2160$ / 4K) | 
| :--- | :--- | :--- | :--- | 
| **Quality** | $1{,}5\times$ **\[3\]** | $66{,}7\,\%$ ($44{,}4\,\%$ der Pixel) **\[3\]** | $2560 \times 1440$ **\[3\]** | 
| **Balanced** | $1{,}7\times$ **\[3\]** | $58{,}8\,\%$ ($34{,}6\,\%$ der Pixel) **\[3\]** | $2259 \times 1270$ **\[3\]** | 
| **Performance** | $2{,}0\times$ **\[3\]** | $50{,}0\,\%$ ($25{,}0\,\%$ der Pixel) **\[3\]** | $1920 \times 1080$ **\[3\]** | 
| **Ultra Performance** (optional) | $3{,}0\times$ **\[3\]** | $33{,}3\,\%$ ($11{,}1\,\%$ der Pixel) **\[3\]** | $1280 \times 720$ **\[3\]** | 

* **Negativer MipMap-LOD-Bias:** Da Texturen im Fragment-Shader anhand der Pixel-Fußabdrücke der Renderauflösung ausgewählt werden **\[1, 2\]**, würde die GPU ohne Anpassung unschärfere MipMap-Stufen laden **\[2, 3\]**. Um die Texturschärfe der höheren Zielauflösung beizubehalten, empfiehlt die FSR-2.0-Spezifikation einen negativen MipMap-LOD-Bias auf Basis des Skalierungsverhältnisses **\[2, 3\]**:

  $$
  \text{MipMap LOD Bias} = -\log_2\left(\frac{\text{Zielauflösung}}{\text{Renderauflösung}}\right)
  $$

## 5. Typische Herausforderungen, Artefakte und Einordnung

Für die Bewertung von FSR 2.0 im Vergleich zu nativem Rendering und anderen Upscaling-Verfahren ergeben sich aus der Architektur folgende Stärken und Grenzen **\[2, 3\]**:

1. **Disocclusion-Artefakte:** Werden Hintergrundbereiche durch schnelle Objektbewegungen neu aufgedeckt, stehen dort zunächst keine historischen Samples bereit **\[2, 3\]**. Bis über mehrere Jitter-Phasen genügend neue Samples akkumuliert wurden, kann die Bildschärfe in diesen Zonen vorübergehend abfallen **\[2, 3\]**.

2. **Ghosting bei fehlenden Bewegungsvektoren:** Effekte, die keine korrekten Bewegungsvektoren in den Motion-Vector-Buffer schreiben (z. B. Partikel, Transparenzen, animierte UV-Texturen oder Spiegelungen), können Nachzieheffekte (*Ghosting*) auslösen, sofern Entwickler sie nicht über die *Reactive Mask* oder *Transparency & Composition Mask* markieren **\[2, 3\]**.

3. **Flimmern (*Shimmering*) bei aggressiver Skalierung:** Bei hohen Skalierungsfaktoren (z. B. *Performance* oder *Ultra Performance*) sinkt die Abtastrate pro Frame stark ab, wodurch feine Geometrie oder stark kontrastierende Muster trotz *Thin-Feature Locking* eher zum Flimmern neigen können **\[2, 3\]**.

4. **Portabilität und Integrationsaufwand:** Da FSR 2.0 ohne proprietäre KI-Kerne auskommt, läuft es plattform- und herstellerübergreifend auf einer Vielzahl von GPUs **\[3\]**. Der Integrationsaufwand für Entwickler ist jedoch deutlich höher als bei räumlichen Filtern wie FSR 1.0, da saubere Motion Vectors, Depth Buffer, Jitter-Offsets sowie Masken aus der Engine bereitgestellt werden müssen **\[3\]**.

## Quellenverzeichnis

* **\[1\]** J. D. Owens, M. Houston, D. Luebke, S. Green, J. E. Stone, und J. C. Phillips, „GPU Computing,“ *Proceedings of the IEEE*, Bd. 96, Nr. 5, S. 879–899, Mai 2008, doi: 10.1109/JPROC.2008.917757.

* **\[2\]** L. Yang, S. Liu, und M. Salvi, „A Survey of Temporal Antialiasing Techniques,“ *Computer Graphics Forum*, Bd. 39, Nr. 2, S. 607–621, 2020, doi: 10.1111/cgf.14018.

* **\[3\]** C. Riley und T. Arcila, „FidelityFX Super Resolution 2.0,“ *Game Developers Conference (GDC)*, 2022. Online verfügbar: https://gpuopen.com/download/GDC_FidelityFX_Super_Resolution_2_0.pdf