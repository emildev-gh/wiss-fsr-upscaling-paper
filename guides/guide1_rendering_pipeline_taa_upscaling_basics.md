# 3D Rendering Pipeline, TAA & Upscaling Basics

An introductory reference covering how a GPU transforms 3D geometry into 2D pixels, why high-resolution rendering creates performance bottlenecks, and how Temporal Anti-Aliasing (TAA) establishes the architectural foundation for temporal upscalers like **AMD FidelityFX Super Resolution 2.0 (FSR 2.0)**.

---

## 1. The Real-Time 3D Rendering Pipeline

A modern GPU renders a 3D frame through a one-directional assembly line divided into a **geometry front end** (per-vertex/triangle), a **fixed-function rasterizer**, and a **pixel back end** (per-pixel).

```text
[Vertex & Index Buffers] ──► [1. Vertex Shader] ──► [Clipping & Culling]
                                                              ▼
                                                   [2. Rasterizer (Hardware)]
                                                              │
                                                    (Spawns Fragments)
                                                              ▼
[Framebuffer, Off-Screen Buffers] ◄── [4. Output Merger] ◄── [3. Fragment Shader]
```

### A. Geometry Front End (Per-Vertex & Per-Triangle)
1. **Input Assembly (Vertex & Index Buffers):**
   * **Vertex Buffer:** A contiguous array of multi-attribute vertex structs in VRAM. Each vertex stores local 3D position $(x, y, z)$, surface normal $(n_x, n_y, n_z)$, 2D texture coordinates $(u, v)$, and optional attributes (tangents, vertex colors, bone weights).
   * **Index Buffer:** A flat array of integer pointers (`uint16`/`uint32`) specifying which three vertices form each triangle and defining their winding order. Indexing avoids duplicating shared corners across adjacent triangles—reducing VRAM bandwidth by roughly $75\%$ and enabling reuse via the GPU's **post-transform vertex cache**. *(Vertices cannot share an index if any attribute differs, such as hard-edge normals or UV seams.)*
2. **Vertex Shader (Programmable):** Executes once per vertex to transform 3D coordinates across spaces:
   $$\text{Local Space} \xrightarrow{\text{Model}} \text{World Space} \xrightarrow{\text{View}} \text{View Space} \xrightarrow{\text{Projection}} \text{Clip Space} \xrightarrow{\div w} \text{NDC } [-1, 1] \xrightarrow{\text{Viewport}} \text{Screen Space}$$
3. **Primitive Assembly, Clipping & Culling (Fixed-Function):** Groups transformed vertices into triangles, clips triangles extending outside the view frustum, and discards triangles facing away from the camera (**back-face culling**).

### B. The Bridge: Rasterization (Fixed-Function Hardware)
Rasterization is dedicated hardware—not a programmable shader—that converts continuous 2D screen-space triangles into discrete candidate pixels:
1. **Triangle Setup:** Computes edge equations for the triangle's three sides and establishes a tight screen-space bounding box.
2. **Coverage Sampling:** Tests which discrete pixel centers (or sub-pixel sample points) fall inside the triangle's edges.
3. **Fragment Generation:** Spawns a **fragment** for each covered location. A fragment is a *candidate pixel* carrying screen coordinates $(x, y)$, depth ($z$), and interpolated attributes—not yet a final pixel, as overlapping triangles generate competing fragments (**overdraw**) that may later be discarded or blended.
4. **Barycentric Attribute Interpolation:** Uses barycentric weights to smoothly blend corner attributes (UVs, normals, colors) across the triangle's surface.

### C. Pixel Back End (Per-Pixel)
1. **Fragment / Pixel Shader (Programmable):** Executes massively in parallel for every fragment—sampling textures (albedo, normal, roughness/metallic maps) and evaluating Physically Based Rendering (PBR) lighting equations to output an RGBA color.
2. **Output Merger / ROPs (Fixed-Function):** Performs depth testing against the Z-buffer (often accelerated via **Early-Z** before shading) to discard occluded fragments, blends semi-transparent surfaces, and writes surviving pixels to off-screen render targets.

---

## 2. Resolution Scaling & Why Native 4K Is Expensive

Rendering natively at **4K ($3840 \times 2160$)** requires processing **four times as many pixels** per frame as **1080p ($1920 \times 1080$)**. While the geometry front end performs the exact same work regardless of resolution, every stage from rasterization onward scales directly with pixel count.

| Pipeline Metric | 1080p ($1920 \times 1080$) | 4K ($3840 \times 2160$) | Scaling Factor |
| :--- | :--- | :--- | :--- |
| **Total Output Pixels** | $2,073,600$ ($\approx 2.07\text{ M}$) | $8,294,400$ ($\approx 8.29\text{ M}$) | **$4\times$** |
| **Vertex Shader Runs** | Scales with 3D mesh complexity | Scales with 3D mesh complexity | **$1\times$ (Unchanged)** |
| **Fragment Shader Runs** | $\ge 2.07\text{ M}$ (multiplied by overdraw) | $\ge 8.29\text{ M}$ (multiplied by overdraw) | **$4\times$** |
| **Render Target Memory** | Baseline | $4\times$ bytes per buffer | **$4\times$** |

* **Rasterization & Fragment Shading:** Triangles cover $4\times$ as many pixel centers at 4K. With typical scene overdraw (e.g., $3\times$ overlapping layers), fragment shader invocations jump from $\approx 6.2\text{ M}$ at 1080p to nearly **$25\text{ M}$** at 4K, saturating shader cores on complex PBR lighting and ray-traced passes.
* **VRAM Bandwidth & Cache Pressure:** Every G-buffer, HDR color target, and depth buffer quadruples in byte size (e.g., a 64-bit HDR buffer grows from $\approx 16.6\text{ MB}$ to $\approx 66.3\text{ MB}$), quadrupling read/write traffic and increasing L1/L2 texture cache misses.
* **GPU Frame Time Impact:** Frame rate is inversely proportional to frame time ($\text{FPS} = \frac{1000}{\text{Frame Time (ms)}}$). Hitting $60\text{ FPS}$ requires a $\le 16.67\text{ ms}$ budget. If a 1080p frame takes $6.0\text{ ms}$ ($1.5\text{ ms}$ geometry + $4.5\text{ ms}$ pixel work), native 4K keeps geometry at $1.5\text{ ms}$ but pushes pixel work to $\approx 18.0\text{ ms}$ ($19.5\text{ ms}$ total $\approx 51\text{ FPS}$). Rendering at 1080p internally and upscaling to 4K eliminates roughly $75\%$ of that pixel-bound workload.

---

## 3. Auxiliary Frame Buffers

Modern deferred and hybrid engines output multiple per-pixel 2D textures alongside the color image during a frame. Temporal upscalers like FSR 2.0 rely directly on these buffers to understand 3D scene geometry and movement:

* **Depth Buffer (Z-Buffer):** A single-channel distance map storing how far the visible surface at each pixel is from the camera ($0.0$ at the near plane to $1.0$ at the far plane). Used for occlusion culling and reconstructing 3D surface boundaries/edges.
* **Screen-Space Motion Vectors (Velocity Buffer):** A 2D vector texture storing $(\Delta x, \Delta y)$ per pixel, recording where that surface point moved between frame $t-1$ and frame $t$ (computed by comparing each vertex's current and previous clip-space positions, capturing both camera and object motion).

Some more examples:

| Auxiliary Buffer | Stored Data Per Pixel | Role in Rendering & Upscaling |
| :--- | :--- | :--- |
| **Albedo / Normals / PBR** | Unlit base color, 3D surface normal $(n_x, n_y, n_z)$, roughness/metallic scalars | Decouples surface properties from lighting in deferred shading passes |
| **Stencil Buffer** | 8-bit integer mask (typically packed with 24-bit depth) | Masks portals, mirrors, decals, or object outlines |
| **Reactive / Transparency Masks** | Per-pixel scalar weights flagging translucent or animated surfaces | Alerts temporal upscalers not to trust stale history on smoke, water, sparks, or scrolling textures that lack solid-surface motion vectors |

---

## 4. Aliasing on Discrete Pixel Grids

**Aliasing** occurs when continuous 3D geometry and high-frequency textures are point-sampled at discrete pixel centers below the Nyquist limit:

* **Spatial Aliasing (Single-Frame):** Because rasterization makes binary inside/outside coverage checks at pixel centers, slanted edges form **stair-stepping ("jaggies")**, while thin sub-pixel geometry (distant power lines, fences, foliage) falls into the blind spots *between* pixel centers and breaks apart or vanishes.
* **Temporal Aliasing (Across Frames):** As the camera or objects move across a fixed pixel grid, pixel centers repeatedly cross in and out of triangle edges and thin features—causing **crawling edges ("marching ants")**, rapid on-off **flickering** on thin wires, and **specular/texture shimmer**.

Lowering internal render resolution doubles pixel spacing (e.g., 1080p vs. 4K), creating larger stair-steps and wider blind spots that upscalers must reconstruct.

---

## 5. Anti-Aliasing: Spatial Methods vs. TAA

Anti-aliasing eliminates jagged edges and shimmer by replacing binary pixel coverage with multi-sample blending across space or time.

| Technique | Domain | Mechanism | Strengths & Limitations |
| :--- | :--- | :--- | :--- |
| **SSAA** (Supersampling) | Spatial (1 frame) | Renders at $2\times$–$4\times$ resolution and downsamples | Highest quality; prohibitively slow ($4\times$ fragment shading) |
| **MSAA** (Multisampling) | Spatial (1 frame) | Tests edge coverage at 4–8 sub-pixel points; shades once per pixel | Smooths polygon edges; misses shader/texture aliasing and struggles with deferred rendering |
| **FXAA / SMAA** | Spatial (1 frame) | Post-process 2D filter that blurs high-contrast stair-steps | Very fast; cannot recover thin geometry missed between pixel centers |
| **TAA** (Temporal AA) | Spatio-Temporal (Multi-frame) | Jitters camera projection per frame and accumulates history via motion vectors | Smooths edges, shimmer, and sub-pixel detail cheaply; prone to slight motion blur and ghosting |

### How Temporal Anti-Aliasing (TAA) Works
1. **Artificial Sub-Pixel Camera Jitter:** Even when the player's camera is completely stationary, the engine injects a deterministic sub-pixel offset ($\pm 0.5\text{ px}$, e.g., an 8- or 16-frame **Halton sequence**) directly into the **Projection matrix** on every frame. Consecutive frames sample slightly different sub-pixel positions, hitting thin geometry that fell into blind spots on prior frames. *(Jitter is subtracted from motion vectors and reversed during accumulation so the image remains rock-steady; jitter is disabled when only spatial AA/upscaling is active.)*
2. **Motion-Vector Reprojection:** TAA reads the depth buffer and motion vectors to warp (**reproject**) the previous frame's history buffer ($H_{t-1}$) so historical pixels align with their new positions in frame $t$.
3. **Temporal Accumulation:** Blends the newly jittered sample ($C_t$) with reprojected history using an exponential moving average:
   $$H_t = \alpha \cdot C_t + (1 - \alpha) \cdot H_{t-1}$$

### TAA Failure Modes & Bridge to FSR 2.0
* **Resampling Softness:** Repeatedly interpolating reprojected samples between pixel centers slightly softens fine textures during motion.
* **Disocclusion & Ghosting:** When a moving foreground object uncovers previously hidden background pixels (**disocclusion**), invalid historical colors bleed through as trailing afterimages (**ghosting**). TAA suppresses this spatially via **neighborhood color clamping** (clamping history against the local $3 \times 3$ pixel min/max color range in the current frame).
* **Connection to FSR 2.0:** FSR 2.0 directly replaces the engine's TAA pass. Instead of accumulating jittered samples onto a $1.0\times$ native grid, it accumulates lower-resolution jittered samples into a persistent **high-resolution history buffer**—using depth/luminance disocclusion checks, thin-feature locking, reactive masks, and a final spatial sharpening pass (RCAS) to reconstruct native-like detail.

---

## 6. Basic 3D Rendering Pipeline with TAA

### Pipeline Overview Diagram

In an introductory graphics textbook, Stage 4 (Output Merger) sends finished pixels straight to the monitor. To support TAA, Stage 4 instead writes into **off-screen textures**, and TAA steps in immediately afterward as a full-screen 2D pass before post-processing and UI rendering:

```text
═══════════════════════ PART 1: 3D SCENE RENDERING ═══════════════════════

  ┌── (Sub-pixel jitter added to Projection Matrix)
  ▼
[1. Input Assembly & Vertex Shader]
  │   Transforms 3D vertices to screen space; tracks current & previous positions
  ▼
[2. Primitive Assembly & Rasterization]
  │   Converts 2D triangles into discrete fragments (candidate pixels)
  ▼
[3. Fragment (Pixel) Shading]
  │   Samples textures and computes lighting (output is still jagged/aliased)
  ▼
[4. Output Merger & Off-Screen Buffers]
      Runs Z-buffer depth tests and saves three 2D textures in VRAM:
        ├── Color Buffer (lit, jagged, slightly jittered 3D scene)
        ├── Depth Buffer / Z-Buffer (per-pixel distance from camera)
        └── Motion Vector Buffer (per-pixel 2D movement from previous frame)

═══════════════════════ PART 2: TEMPORAL RESOLVE & 2D PASSES ═════════════

  │
  ▼
[5. TAA Pass  <--  WHERE TAA STEPS IN (Replaced by FSR 2.0 when upscaling)]
  │   Aligns History Buffer via Depth & Motion Vectors, blends with current frame,
  │   and saves the smoothed result back into the History Buffer for Frame t+1
  │     ▲   │
  │     │   ▼
  │   [History Buffer] (Saved TAA output from Frame t-1)
  ▼
[6. Post-Processing & 2D UI / HUD]
      Applies lens effects (bloom, motion blur, film grain, tone mapping)
      and draws crisp 2D UI/HUD elements on top
  │
  ▼
[Monitor / Display]
```

---

### Step-by-Step Breakdown

#### 1. Input Assembly & Vertex Shader *(TAA Setup Hook)*
* **Standard Role:** Reads vertex and index buffers and transforms 3D vertices from local object space into 2D clip/screen space using the Model, View, and Projection matrices.
* **TAA Connection:** Before vertices are transformed, the engine injects a microscopic **sub-pixel jitter offset** (within $\pm 0.5\text{ pixels}$, typically following an 8- or 16-frame Halton sequence) into the Projection matrix. Even when the camera is stationary, each frame samples slightly different sub-pixel locations. The shader also records each vertex's current and previous screen positions to compute per-pixel motion vectors.

#### 2. Primitive Assembly & Rasterization *(Unchanged)*
* **Standard Role:** Assembles transformed vertices into triangles, culls back-facing or off-screen triangles, and point-samples the pixel grid to spawn **fragments** (candidate pixels) with interpolated UVs, normals, and depth ($z$).
* **TAA Connection:** Because rasterization still checks binary coverage at discrete pixel centers, diagonal edges remain stair-stepped ("jagged") at this stage.

#### 3. Fragment (Pixel) Shading *(Unchanged)*
* **Standard Role:** Executes massively in parallel for every fragment to sample material textures and compute lighting.
* **TAA Connection:** TAA does **not** run inside the fragment shader. The shaded colors produced here are still raw, aliased, and shifted by the camera jitter.

#### 4. Output Merger & Off-Screen Buffers *(Data Hand-Off)*
* **Standard Role:** Performs Z-buffer depth tests to discard occluded fragments and blends transparent surfaces.
* **TAA Connection:** Instead of presenting directly to the display, Stage 4 outputs three render-resolution textures to VRAM:
  1. **Color Buffer:** The raw, lit 3D scene.
  2. **Depth Buffer (Z-Buffer):** Finalized per-pixel distance values ($0.0$ to $1.0$).
  3. **Motion Vector Buffer:** Per-pixel 2D velocity vectors $(\Delta x, \Delta y)$ describing surface movement since the previous frame.

#### 5. The TAA Pass *(Where TAA Executes)*
* **Core Mechanism:** Once all 3D geometry finishes Stages 1–4, TAA runs as a full-screen 2D shader pass:
  1. **Reprojection:** Uses the Depth Buffer and Motion Vectors to warp (**reproject**) the previous frame's **History Buffer** ($H_{t-1}$) so historical pixels line up with their new positions in frame $t$.
  2. **History Validation:** Clamps historical colors against the current frame's local $3 \times 3$ pixel neighborhood to prevent trailing **ghosting** artifacts when moving objects uncover hidden background pixels (disocclusion).
  3. **Accumulation:** Blends the newly jittered pixel ($C_t$) with the aligned history ($H_{t-1}$) using an exponential moving average:
     $$H_t = \alpha \cdot C_t + (1 - \alpha) \cdot H_{t-1}$$
  4. **History Update:** Stores the newly smoothed image as the History Buffer for the next frame and passes the clean image forward.

#### 6. Post-Processing & 2D UI / HUD *(Final Frame Output)*
* **Standard Role:** Applies screen-space camera effects (Bloom, Depth of Field, Motion Blur, Film Grain, Tone Mapping) and composites 2D HUD elements (menus, crosshairs, text) before sending the framebuffer to the monitor.
* **Why This Order Matters:** Camera lens effects and 2D UI elements lack 3D vertex motion vectors. Running them *after* Stage 5 ensures they do not corrupt TAA's motion-vector history validation or get smeared across the screen during camera movement.

---

### Summary: How This Maps to FSR 2.0

* **Position in the Frame:** TAA (and FSR 2.0) sits at the **end of 3D scene rendering** (immediately after Stage 4), which places it in the **middle of the complete game frame**—well before late-pipeline spatial filters like FSR 1.0.
* **Direct Replacement:** When a game enables **FSR 2.0**, it disables the engine's built-in TAA pass at **Stage 5** and slots FSR 2.0 into that exact position—consuming the same jittered Color, Depth, and Motion Vector buffers to simultaneously anti-alias and reconstruct a high-resolution output frame.