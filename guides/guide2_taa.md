# Wie Temporal Anti-Aliasing (TAA) funktioniert: Pipeline-Integration, Algorithmen & Kompromisse

Ein technischer Begleitleitfaden, der auf den **Grundlagen der Echtzeit-3D-Rendering-Pipeline** aufbaut und erläutert, wie **Temporal Anti-Aliasing (TAA)** – formal definiert als **zeitlich amortisiertes Supersampling** (*temporally-amortized supersampling*) – in die bestehenden Pipeline-Stufen integriert wird, wie der TAA-Pass in seinen drei Stufen arbeitet und wie es das Problem steigender Pixel-Back-End-Lasten durch **Temporal Upsampling** adressiert [1, 2].

---

## 1. Ausgangslage in der 3D-Pipeline: Warum TAA MSAA abgelöst hat

Wie in den Pipeline-Grundlagen beschrieben, entscheidet die fest verdrahtete **Rasterisierungseinheit** durch eine diskrete Abdeckungsprüfung an den Pixelzentren, welche Fragmente erzeugt werden, bevor der **Fragment-Shader** und die **Raster-Operationen (ROPs)** das Pixel-Back-End belasten [1]. Diese diskrete Abtastung führt zu räumlichem und zeitlichem Aliasing (Treppeneffekten und Kantenflimmern) [2].

Historisch wurde diesem Problem mit **Multisample Anti-Aliasing (MSAA)** begegnet, bei dem die Rasterisierung die Sichtbarkeit an mehreren Sub-Pixel-Abtastpunkten prüft, der Fragment-Shader aber weiterhin nur einmal pro Primitiv und Pixel ausgeführt wird [1, 2]. Moderne Rendering-Architekturen machten MSAA jedoch ineffizient [2]:

1. **Verlust der Entkopplung beim Deferred Shading:** Bei verzögerter Beleuchtungsberechnung (*Deferred Shading*) werden Oberflächenattribute zunächst in Off-Screen-Render-Targets (G-Buffer) geschrieben und die Beleuchtung erst anschließend als Screen-Space-Pass berechnet [1, 2]. Dadurch geht die hardwareseitige Zuordnung zwischen Sub-Pixel-Sichtbarkeit und Shading verloren – MSAA muss jedes Sub-Pixel-Sample einzeln schattieren und degradiert zu rechenintensivem **Supersampling Anti-Aliasing (SSAA)** [2].
2. **Bandbreiten- und Speicherexplosion im Pixel-Back-End:** Mehrfach abgetastete G-Buffer vervielfachen den Speicherbedarf im VRAM sowie die Lese- und Schreibzugriffe der ROPs, wodurch Leistungsvorteile zunichtegemacht werden [1, 2].
3. **Zeitliche Instabilität von Einzelbild-Post-Processing-Filtern:** Räumliche Post-Processing-Filter (wie MLAA, FXAA oder SMAA) arbeiten ausschließlich auf dem fertigen 2D-Bild eines einzelnen Frames [2]. Da ihnen Informationen über Sub-Pixel-Details zwischen den diskreten Pixelzentren fehlen, leiden sie unter zeitlichem Flimmern (*Shimmering*) [2].

### Die Grundidee: Zeitlich amortisiertes Supersampling

TAA löst dieses Dilemma, indem es die Kosten des Supersamplings nicht räumlich innerhalb eines einzelnen Frames vervielfacht, sondern **über aufeinanderfolgende Frames hinweg amortisiert** [2]:

- **Konstante Pixel-Back-End-Last:** Die Pipeline rendert pro Frame weiterhin nur **$1\text{ Sample pro Pixel}$ (spp)** – die Anzahl der Fragment-Shader-Aufrufe und ROP-Zugriffe bleibt gegenüber dem Rendering ohne Kantenglättung praktisch unverändert [1, 2].
- **Akkumulation über die Zeit:** Durch einen minimalen Subpixel-Versatz pro Frame und die Rückprojektion vergangener Frames über Bewegungsvektoren entsteht schrittweise ein hochaufgelöster Multi-Sample-Durchschnitt [2].

---

## 2. Integration von TAA in die Echtzeit-3D-Rendering-Pipeline

In der klassischen Pipeline schreibt der **Output Merger (ROPs)** die fertigen Pixel direkt in den sichtbaren Framebuffer [1]. Für den Einsatz von TAA wird diese Ausgabe in **Off-Screen-Render-Targets** umgeleitet [1, 2], und TAA schaltet sich als eigenständiger Full-Screen-Shader-Pass (Compute- oder Pixel-Shader) zwischen das **Pixel-Back-End** und die nachfolgenden **Post-Processing-Effekte** [2]:

```mermaid
flowchart TD
    subgraph FE ["Geometrie-Front-End (Pro Vertex & Pro Primitiv)"]
        J["Subpixel-Jitter-Offset<br/>(in Projektionsmatrix)"] --> VS["1. Vertex-Shader<br/>(Aktuelle & vorherige Position)"]
        VS --> PA["Primitiven-Assemblierung,<br/>Clipping & Back-Face-Culling"]
    end

    subgraph RAST ["Brücke: Fixed-Function-Hardware"]
        PA --> R["2. Rasterisierung<br/>(Diskrete Abdeckungsprüfung mit Jitter)"]
    end

    subgraph BE ["Pixel-Back-End (Pro Fragment & Pro Pixel)"]
        R -->|Erzeugt Fragmente| FS["3. Fragment-Shader<br/>(Textur-Sampling & Beleuchtung)"]
        FS --> OM["4. Output Merger (ROPs)<br/>(Early-Z / Z-Buffer & Off-Screen-Targets)"]
    end

    OM --> CB["Color Buffer (s_n)<br/>(Aliased, HDR)"]
    OM --> DB["Depth Buffer (z)<br/>(Tiefenwerte)"]
    OM --> MV["Motion Vector Buffer<br/>(2D-Verschiebung)"]
    HIST_IN[("History Buffer (f_{n-1})<br/>Ausgabe aus Frame n-1")]

    subgraph TAA ["5. TAA-Pass (Full-Screen Compute / Pixel Shader)"]
        REP["Schritt A: Reprojektion & Resampling"] --> VAL["Schritt B: History Validation<br/>(Rejection / Rectification)"]
        VAL --> ACC["Schritt C: Sample-Akkumulation<br/>(Blending)"]
    end

    DB & MV & HIST_IN --> REP
    CB & DB --> VAL
    CB --> ACC

    ACC -->|Speichert neue Historie| HIST_OUT[("History Buffer (f_n)<br/>Ausgabe für Frame n+1")]
    ACC --> PP["6. Post-Processing (Bloom, Tone-Mapping) & Display"]
```

### Zusammenspiel mit den Pipeline-Stufen

- **Geometrie-Front-End (Vertex-Shader):** Vor der Transformation vom lokalen Objektkoordinatensystem in den Clip-Space [1] addiert die Engine einen Subpixel-Versatz (*Jitter Offset*) auf die Kameraprojektionsmatrix [2]. Zudem werden bewegte Vertices sowohl mit der aktuellen als auch mit der vorherigen Transformationsmatrix ausgewertet, um die 2D-Bewegung im Bildschirmraum zu bestimmen [2].
- **Rasterisierung & Fragment-Shader:** Beide Stufen arbeiten unverändert mit $1\text{ Sample pro Pixel}$ [1, 2]. Da die Rasterisierung weiterhin eine binäre Abdeckungsprüfung an diskreten Pixelzentren durchführt [1], ist das im Fragment-Shader berechnete Bild noch ungeglättet (*aliased*), aber durch den Jitter leicht verschoben [2].
- **Output Merger (ROPs):** Statt eines einzelnen Framebuffers schreibt das Pixel-Back-End nun drei Off-Screen-Render-Targets [1, 2]: den rohen **Color Buffer** ($s_n$), den **Depth Buffer** ($z$) sowie den **Motion Vector Buffer** [2].
- **TAA-Pass & Position vor dem Post-Processing:** TAA läuft im linearen HDR-Farbraum *vor* Kamera-Effekten wie Bloom, Lens Flares oder nicht-linearem Tone-Mapping [2]. Würden diese Effekte vorher berechnet, würden ungeglättete, extrem helle Subpixel-Glanzlichter unkontrolliert verstärkt und könnten nicht mehr sauber zeitlich geglättet werden [2].

---

## 3. Aufbau der TAA-Pipeline: Vorbereitung und die drei Stufen des TAA-Passes

Während das räumlich-zeitliche Abtasten konzeptionell vier Mechanismen umfasst (Jittering, Reprojektion, Validierung und Akkumulation), verteilt sich deren Ausführung in einer realen GPU-Pipeline auf zwei Bereiche [1, 2]: Das **Subpixel-Jittering** greift bereits ganz am Anfang der 3D-Rendering-Pipeline im Geometrie-Front-End (Stufe 1) ein, während der eigentliche **TAA-Pass (Stufe 5)** nach dem Output Merger (Stufe 4) als eigenständiger Full-Screen-Shader in genau **drei aufeinanderfolgenden Stufen (Schritte A bis C)** abläuft [1, 2].

### Vorbereitung in der 3D-Rendering-Pipeline (Stufen 1–4)

Bevor der eigentliche TAA-Pass startet, legt die reguläre 3D-Pipeline die benötigten Eingangsdaten an [1, 2]:

- **Subpixel-Jittering im Geometrie-Front-End (Stufe 1):** Damit die fest verdrahtete Rasterisierung (Stufe 2) nicht in jedem Frame exakt dieselben Pixelzentren abtastet, addiert die Engine vor der Vertex-Transformation einen winzigen Subpixel-Versatz (*Jitter-Offset* innerhalb von $[-0{,}5, +0{,}5]\text{ Pixeln}$) auf die Kameraprojektionsmatrix [1, 2]. Damit nach Verdeckungsänderungen jede beliebige Teilfolge von Frames die Pixel-Fläche gleichmäßig abdeckt, stammen diese Offsets aus Sequenzen mit geringer Diskrepanz (*Low-Discrepancy Sequences* wie **Halton** oder **Sobol**, etwa eine $\text{Halton}(2,3)$-Sequenz mit $8$ Samples in der Unreal Engine 4 oder $16$ Samples in *Inside*, Quincunx-Muster in SMAA T2x oder rotierte Raster in *Quantum Break*), die bei Bedarf leicht randomisiert werden, um ungünstige Sample-Ballungen bei gleichförmigen Objektbewegungen zu vermeiden [2]. Auf GPUs mit programmierbaren Sample-Positionen (Direct3D Tier 2) lassen sich zudem Muster über $2\times2$-Pixelblöcke variieren (etwa bei NVIDIA MFAA oder FLIPQUAD), um Interferenzmuster zu reduzieren [2]. Da Texturen im Fragment-Shader bereits per Mipmapping vorgefiltert werden, wird beim Textur-Sampling häufig ein negativer Mipmap-LOD-Bias gesetzt, um die erhöhte effektive Sample-Dichte $N_{\text{eff}}$ auszugleichen [1, 2]:
  $$\text{LOD-Bias} = -\frac{1}{2} \log_2\left(N_{\text{eff}}\right)$$
  (z. B. $-1{,}0$ bei $N_{\text{eff}} = 4$, in der Praxis oft etwas konservativer zwischen $-1{,}0$ und $0$, um die Textur-Cache-Effizienz nicht zu beeinträchtigen) [2]. Über das reine Kantenglätten hinaus nutzt TAA diese zeitliche Integration auch, um stochastisch abgetastete Effekte (Ambient Occlusion, weiche Schatten, Reflexionen, globale Beleuchtung) zu entrauschen [2].
- **Bereitstellung der Off-Screen-Render-Targets am Output Merger (Stufe 4):** Anstatt das Bild direkt an den Monitor auszugeben, schreiben die ROPs am Ende des Pixel-Back-Ends drei Puffer auf Zielauflösung in den Grafikspeicher [1, 2]:
  1. **Color Buffer ($s_n$):** Das frisch beleuchtete, aber durch die diskrete Abdeckungsprüfung noch ungeglättete (*aliased*) und leicht gejitterte HDR-Farbbild des aktuellen Frames [1, 2].
  2. **Depth Buffer ($z$):** Die finalen Pro-Pixel-Tiefenwerte nach dem Z-Buffer-Test [1, 2].
  3. **Motion Vector Buffer:** Die 2D-Bildschirmverschiebung jedes Pixels zwischen vorherigem und aktuellem Frame, die im Vertex-Shader aus der Transformation der Geometrie mit den Matrizen beider Frames berechnet wird [1, 2].

---

### Schritt A: Reprojektion & Resampling

**Eingänge aus dem Diagramm:** `Depth Buffer (z)`, `Motion Vector Buffer` und `History Buffer (f_{n-1})` [2].

In Schritt A ermittelt der TAA-Shader für jedes Pixel $p$ des aktuellen Frames $n$, an welcher Stelle $\pi(p)$ derselbe 3D-Oberflächenpunkt im vorherigen Frame $n-1$ lag, und liest den dort gespeicherten Farbwert aus dem *History Buffer* aus [2]. Den aktuellen *Color Buffer* ($s_n$) benötigt dieser Schritt noch nicht, da es hier rein um die geometrische Rückverfolgung (*Reverse Reprojection*) und Textur-Interpolation geht [2]:

1. **Bewegungsvektor-Dilatation an Objektkanten:** Da Bewegungsvektoren nicht wie Farben geglättet werden können, bilden sie an den Rändern bewegter Objekte abgestufte Kanten [1, 2]. Würde der Shader blind den Bewegungsvektor exakt in der Pixelmitte auslesen, würden einzelne Randpixel eines bewegten Vordergrundobjekts fälschlicherweise die Historie des statischen Hintergrunds abfragen und glatte Kanten wieder treppenförmig aufreißen [2]. Deshalb prüft TAA ein kleines Nachbarschaftsfenster (typischerweise $4$-Tap) und übernimmt mithilfe des *Depth Buffers* den Bewegungsvektor des am weitesten vorne liegenden Pixels, sodass die gesamte Objektkante gemeinsam reprojiziert wird [2].
2. **Tiefenbasierte Reprojektion statischer Geometrie:** Um Speicherbandbreite im Pixel-Back-End zu sparen, schreiben viele Engines (wie Unreal Engine 4) explizite Bewegungsvektoren nur für bewegte Objekte und markieren diese per Stencil-Buffer [1, 2]. Für alle unbewegten Hintergrundpixel rekonstruiert Schritt A die 3D-Clip-Space-Position $p_n = \left(\frac{2x}{w} - 1,\, \frac{2y}{h} - 1,\, z,\, 1\right)$ direkt aus dem *Depth Buffer* ($z$) und berechnet die vorherige Position über die View-Projection-Matrizen des aktuellen ($M_n$) und vorherigen ($M_{n-1}$) Frames [1, 2]:
   $$p_{n-1} = M_{n-1} M_n^{-1} p_n$$
   Nach der perspektivischen Division ($\div w$) ergibt sich die gesuchte Koordinate $\pi(p)$ im *History Buffer* $f_{n-1}$ [1, 2].
3. **Subpixel-Resampling:** Weil $\pi(p)$ fast immer auf eine gebrochene Subpixel-Position zwischen den diskreten Pixelzentren von $f_{n-1}$ fällt, wird der Farbwert $f_{n-1}(\pi(p))$ per Texturfilterung rekonstruiert [2]. Eine einfache hardwarebeschleunigte **bilineare Filterung** über die $4$ nächsten Pixel ist sehr schnell, führt bei wiederholter Reprojektion über viele Frames aber zu einer sichtbaren Aufweichung (*Resampling Blur*) [2]. Hochwertigere Implementierungen verwenden daher schärfere Rekonstruktionsverfahren wie einen optimierten $5$-Tap-**Catmull-Rom**-Spline-Filter (z. B. in UE4 und SMAA T2x), **BFECC** (*Back and Forth Error Compensation and Correction*) oder **verallgemeinerte Quasi-Interpolatoren** [2].

---

### Schritt B: History Validation (Rejection & Rectification)

**Eingänge aus dem Diagramm:** Reprojizierter Historienwert aus `Schritt A`, `Color Buffer (s_n)` und `Depth Buffer (z)` [2].

Da sich zwischen Frame $n-1$ und Frame $n$ die Sichtbarkeit, Beleuchtung oder Schattierung geändert haben kann, darf der in Schritt A ausgelesene Historienwert niemals ungeprüft übernommen werden [2]. Gibt beispielsweise ein bewegtes Vordergrundobjekt einen zuvor verdeckten Hintergrundbereich frei (**Disocclusion**), zeigt der *History Buffer* an dieser Stelle noch die Farbe des Vordergrundobjekts und würde ohne Korrektur Geisterbilder (**Ghosting**) erzeugen [2]. Da als Referenz aus der Gegenwart nur der dünn abgetastete aktuelle Frame zur Verfügung steht, kombiniert Schritt B zwei Verfahren [2]:

1. **History Rejection (Verwerfen ungültiger Historienwerte):** Bei einem eindeutigen Bruch zwischen Vergangenheit und Gegenwart wird der alte Farbwert komplett verworfen (indem das Mischgewicht in Schritt C auf $\alpha = 1$ gesetzt wird) oder über eine erhöhte Untergrenze für $\alpha$ beschleunigt aufgefrischt [2]. Hierzu vergleicht der Shader vor allem den aktuellen Tiefenwert aus dem `Depth Buffer (z)` mit der reprojizierten Tiefe aus dem vorherigen Frame (optional ergänzt durch Oberflächennormalen, Objekt-IDs oder Bewegungsvektor-Divergenz), um Disocclusion-Sprünge zu erkennen [2]. Da Geometriedaten jedoch keine Änderungen an Schatten, Lichtquellen oder Spiegelungen erfassen und an glatten Kanten neue Brüche erzeugen können, werden zusätzlich farbbasierte Fehlermaße (etwa räumlich geglättete Fehlerfilter $\epsilon_n(p) = B_3 * (f_{n-1} - s_n)(p)$, zeitliche Farbgradienten oder alternierende Sample-Muster in geraden/ungeraden Frames wie in *Killzone: Shadow Fall*) herangezogen [2].
2. **History Rectification (Farbkorrektur über die Pixelnachbarschaft):** Weil das ständige Wegwerfen der Historie die zeitliche Glättung zurücksetzt und Flimmern begünstigt, gleichen moderne TAA-Verfahren abweichende Historienfarben stattdessen an die lokale Farbverteilung des aktuellen `Color Buffers (s_n)` an [2]. Dazu wird angenommen, dass eine **$3\times3$-Pixelnachbarschaft** (oder ein $5$-Tap-Kreuz) um das Zielpixel im aktuellen Rohbild $s_n$ das gültige Farbspektrum abbildet [2]. Anstatt die rechenintensive exakte konvexe Hülle dieser Farbwerte im Farbraum zu bestimmen, spannt der Shader per Min/Max-Filter eine achsenparallele Bounding Box (*AABB*) aus Minimum $C_{\min}$ und Maximum $C_{\max}$ auf – bevorzugt im **YCoCg-Farbraum**, da die Trennung von Luminanz ($Y$) und Chrominanz ($Co, Cg$) eine deutlich engere Box liefert als der RGB-Raum [2]. Liegt die Historienfarbe außerhalb dieser Box, wird sie entweder achsenweise auf die Box-Grenzen begrenzt (**Clamping**) oder entlang der Verbindungslinie zum aktuellen Farbwert $s_n(p)$ auf die Box-Oberfläche abgeschnitten (**Clipping**), was realistischere Mischfarben und weniger Ghosting erzeugt [2]. Um zu verhindern, dass einzelne extreme Helligkeitsausreißer die Box unnötig aufblähen, nutzt das **Variance Clipping** stattdessen den lokalen Mittelwert $\mu$ und die Standardabweichung $\sigma$ der Nachbarschaft zur Begrenzung [2]:
   $$C_{\min} = \mu - \gamma\sigma, \qquad C_{\max} = \mu + \gamma\sigma \quad (\text{mit } \gamma \in [0{,}75,\, 1{,}25])$$

---

### Schritt C: Sample-Akkumulation (Blending)

**Eingänge aus dem Diagramm:** Validierte Historienfarbe aus `Schritt B` und `Color Buffer (s_n)` [2].  
**Ausgänge im Diagramm:** Neuer `History Buffer (f_n)` für Frame $n+1$ sowie Weitergabe an `6. Post-Processing & Display` [2].

Im letzten Schritt des TAA-Passes verschmilzt der Shader das neue Farb-Sample $s_n(p)$ aus dem aktuellen `Color Buffer` mit der reprojizierten und bereinigten Historienfarbe $f_{n-1}(\pi(p))$ zu einem einzigen geglätteten Ausgabepixel $f_n(p)$ [2]. Da das Speichern aller bisherigen Einzelsamples pro Pixel zu viel Speicher und Bandbreite kosten würde, erfolgt die Akkumulation rekursiv als exponentiell gleitender Durchschnitt [2]:

$$f_n(p) = \alpha \cdot s_n(p) + (1 - \alpha) \cdot f_{n-1}(\pi(p))$$

- **Steuerung über den Blending-Faktor $\alpha$:** Ein fester Faktor $\alpha$ (häufig $\alpha = 0{,}1$) wirkt als exponentieller Glättungsfilter, bei dem ältere Frames mit jedem Schritt um den Faktor $(1-\alpha)$ abgewichtet werden [2]. Das sorgt zwar dafür, dass veraltete Informationen von selbst verblassen, erreicht aber nicht die optimale Varianzreduktion einer Gleichgewichtung: Bei $\alpha = 0{,}1$ entspricht die Rausch- und Treppchenreduktion nach $5$ Frames rund $2{,}2$ gleichgewichteten Samples, nach $10$ Frames rund $5{,}1$ Samples und im stationären Zustand (*Steady State*) maximal $19$ Samples [2]. Alternativ kann pro Pixel die Anzahl akkumulierter Samples $N_t(p)$ im Alpha-Kanal gespeichert und $\alpha = 1/N_t(p)$ gesetzt werden, was nach einer Disocclusion eine optimale Konvergenzrate ermöglicht, aber bei jeder Korrektur in Schritt B angepasst werden muss [2]. Bei schnellen Bewegungen wird $\alpha$ zudem oft nach unten begrenzt, um Resampling-Unschärfen und zeitliche Verzögerungen (*Temporal Lag*) zu vermeiden [2].
- **Akkumulation im linearen HDR-Farbraum:** Da der TAA-Pass vor dem Post-Processing (Stufe 6) im linearen HDR-Raum läuft, damit aliased Kontrastkanten nicht durch Effekte wie *Bloom* oder *Lens Flare* übersteigert werden, können extrem helle Subpixel-Samples (*Fireflies*) den gewichteten Durchschnitt verzerren [2]. Um die visuelle Kantenglättung eines nicht-linearen Tonemapping-Raums nachzubilden, werden die Farbwerte vor dem Blending häufig per invertierbarem Tonemapping (etwa dem Reinhard-Operator $\frac{1}{1+x}$) komprimiert und danach wieder in den HDR-Raum zurückgerechnet, oder es kommt eine luminanzadaptive Gewichtung über die Luminanz $L(c)$ zum Einsatz, die extreme Helligkeitsausreißer gezielt dämpft [2]:
  $$w(c) = \frac{1}{1 + L(c)}$$
- **Doppelte Ausgabe zum Abschluss des TAA-Passes:** Das berechnete Ergebnis $f_n(p)$ wird gleichzeitig in den neuen `History Buffer (f_n)` geschrieben (in der Praxis über zwei Texturen im Ping-Pong-Wechsel, um gleichzeitiges Lesen und Schreiben derselben Ressource zu vermeiden) und an `6. Post-Processing & Display` weitergegeben, wo Effekte wie Bloom, Motion Blur, das finale Tone-Mapping sowie die 2D-Benutzeroberfläche angewendet werden [1, 2].

---

## 4. Brücke zum Temporal Upsampling: Entlastung des Pixel-Back-Ends

Wie in den Pipeline-Grundlagen gezeigt, vervierfacht der Sprung von **1080p** auf **4K** die Anzahl der abgedeckten Bildpunkte im Pixel-Back-End – und damit Fragment-Shader-Aufrufe, Textur-Lookups sowie ROP-Bandbreite –, während das Geometrie-Front-End unverändert bleibt [1]. **Temporal Upsampling** (z. B. TAAU in der Unreal Engine 4) nutzt die Architektur von TAA, um genau diesen Flaschenhals zu umgehen [1, 2]:

- **Sub-Pixel-Abtastrate ($< 1\text{ spp}$):** Die Stufen 1 bis 4 der 3D-Pipeline (Rasterisierung, Fragment-Shader, ROPs) werden in einer deutlich niedrigeren internen Auflösung ausgeführt, während der TAAU-Pass die gejitterten Samples über mehrere Frames hinweg in einen **hochauflösenden Ziel-Historien-Puffer** akkumuliert [1, 2].
- **Skalierungsbewusste Akkumulation mit Konfidenzfaktor $\beta(p)$:** Da nicht jedes Zielpixel in jedem Frame direkt von einem niedrig aufgelösten Sample getroffen wird, rekonstruiert TAAU zunächst über einen gewichteten Filter-Kernel $\delta(o_i)$ (Gauß- oder Tent-Filter) eine hochaufgelöste Schätzung $\overline{s}_n(p)$ und steuert deren Einfluss über einen Qualitäts-Konfidenzfaktor $\beta(p) \in [0, 1]$ [2]:
  $$f_n(p) = \alpha \beta(p) \overline{s}_n(p) + \left(1 - \alpha \beta(p)\right) f_{n-1}(\pi(p)), \qquad \beta(p) = \max_{i \in \Omega(p)} \delta(o_i)$$
  Landet ein Sample nahe am Zentrum des hochaufgelösten Zielpixels ($\beta(p) \approx 1$), wird dieses stark aktualisiert; liegt kein Sample in der Nähe ($\beta(p) \approx 0$), bleibt die scharfe Historie unverändert erhalten [2].
- **Checkerboard Rendering (CBR):** Eine spezialisierte $1:2$-Variante (bekannt von Konsolen wie PS4 Pro und Xbox One X), bei der in jedem $2\times2$-Pixelblock deterministisch abwechselnd nur zwei diagonale Pixel im Fragment-Shader berechnet und die fehlenden Pixel zeitlich ergänzt werden [1, 2].

---

## 5. Bildqualitäts-Kompromisse & Performance-Bilanz

| Herausforderung / Aspekt | Ursache in der TAA-Pipeline | Typische Gegenmaßnahmen |
| :--- | :--- | :--- |
| **Unschärfe (*Blurriness*)** | 1. Wiederholtes bilineares Resampling bei Subpixel-Bewegungen.<br>2. Wegfiltern feiner Subpixel-Details durch zu enge Farb-Bounding-Boxen bei der History Rectification [2]. | Catmull-Rom- oder BFECC-Resampling-Filter; geschwindigkeitsabhängige Untergrenze für $\alpha$; nachgeschaltete adaptive Schärfungsfilter (z. B. FidelityFX CAS) [2]. |
| **Ghosting & Temporal Lag** | Veraltete Historie in neu aufgedeckten Bereichen (Disocclusion), bei schnellen Schattenwechseln oder fehlerhaften Bewegungsvektoren (Transparenz, Partikel, Spiegelungen); zu große AABBs an kontrastreichen Kanten [2]. | YCoCg-Variance-Clipping; Stencil-Masken für bewegte/transluzente Materialien („Responsive AA“); Kombination aus Tiefen-Rejection und Clamping [2]. |
| **Zeitliche Instabilität (Flimmern)** | Starkes Aliasing (z. B. Moiré-Muster) verändert die lokale Nachbarschaft von Frame zu Frame so stark, dass die History Rectification die Historie permanent verwirft [2]. | Bewegungskohärenz-Tests; Absenkung von $\alpha$ nahe der Clamping-Grenze; Überwachung räumlicher Kontraständerungen [2]. |
| **Undersampling nach Schnitten** | Nach harten Kameraschnitten oder in frisch aufgedeckten Regionen sind noch kaum Samples akkumuliert [2]. | Räumliche Tiefpassfilter auf neuen Samples, vorgeschaltetes SMAA/FXAA oder adaptives Supersampling [2]. |

### Performance-Einordnung in der Gesamtpipeline

Als reiner Image-Space-Pass skaliert der Rechenaufwand von TAA und Temporal Upsampling ausschließlich mit der **Zielauflösung** und ist – abgesehen von der Bewegungsvektor-Erzeugung für dynamische Objekte – unabhängig von der Geometrie-Komplexität der Szene [2]. Auf einer NVIDIA RTX 2080 Ti benötigt der TAA- bzw. TAAU-Pass in der Unreal Engine 4 lediglich **0,14–0,15 ms** bei $1920\times1080$, **0,24 ms** bei $2560\times1440$ und **0,50–0,52 ms** bei $3840\times2160$ Pixeln [2]. Damit spart Temporal Upsampling ein Vielfaches an Rechenzeit im teuren Pixel-Back-End (Fragment-Shading und ROP-Bandbreite) ein, auch wenn nachfolgende Post-Processing-Effekte bereits in der hochskalierten Zielauflösung berechnet werden müssen [1, 2].

---

## Quellenverzeichnis

- **[1]** J. D. Owens, M. Houston, D. Luebke, S. Green, J. E. Stone, und J. C. Phillips, „GPU Computing,“ *Proceedings of the IEEE*, Bd. 96, Nr. 5, S. 879–899, Mai 2008, doi: 10.1109/JPROC.2008.917757.
- **[2]** L. Yang, S. Liu, und M. Salvi, „A Survey of Temporal Antialiasing Techniques,“ *Computer Graphics Forum*, Bd. 39, Nr. 2, S. 607–621, 2020, doi: 10.1111/cgf.14018.