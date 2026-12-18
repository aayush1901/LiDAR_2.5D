# Project Sanjay — Adaptive Variable-Resolution 2.5D LiDAR Perception

**Track / Focus:** Dynamic Environment Perception & Real-Time Edge LiDAR Mapping  

Project Sanjay is an edge-oriented LiDAR perception pipeline that reduces compute, memory, and streaming overhead from dense point clouds (100K–200K+ points/frame) while preserving elevation cues needed to distinguish curbs, potholes, drivable ground, and overhead structures[cite: 1, 2, 3, 4].

---

## How It Works

1. **Spatial Foveation (Square Cartesian + Chebyshev Grid)**
   * Compresses incoming LiDAR point clouds into a variable-resolution 2.5D grid using Chebyshev distance ($D = \max(\vert{}X\vert{}, \vert{}Y\vert{})$) instead of radial/trigonometric transforms[cite: 1, 3, 4, 5].
   * Allocates finer resolution near the ego platform (e.g., `5 cm` at `0–10 m`), balanced detail mid-range (`10–20 cm`), and coarser cells farther out (`50 cm` at `40–100 m`)[cite: 1, 2, 3].
2. **Semantic Filtering**
   * Uses a lightweight **PolarNet** semantic segmentation model (trained on **SemanticKITTI**, with `PolarSeg` / `Cylinder3D` / `CENet` as ecosystem references) to classify points and filter out static background noise before downstream tracking[cite: 1, 3, 4, 5].
3. **Geometric 2.5D Elevation Analysis ($\Delta Z$)**
   * Evaluates local height statistics (`Zmax`, `Zmin`, `Zavg`, or `Zextreme - Zavg`) and variance to flag ground hazards (curbs, potholes) while suppressing false positives from overhead objects[cite: 1, 3, 4, 5].
4. **Temporal Memory, Clustering & TTC Estimation**
   * Applies **DBSCAN** clustering on dynamic/candidate points with bounding-box association and life counters to maintain temporal consistency[cite: 1, 3, 4].
   * Estimates relative velocity from frame-to-frame displacement and computes **Time-to-Collision** ($\text{TTC} = X / \vert{}V_x\vert{}$) for threat prioritization[cite: 1, 3, 4, 5].
5. **Zero-Latency Binary Streaming & UI**
   * Serializes perception frames into compact `Float32Array` buffers over WebSockets (avoiding JSON parse overhead) and renders them in a **React + Vite + Three.js** dashboard[cite: 1, 2, 3].

---

## Architecture Overview

```text
Raw Point Cloud (100K+ pts)
        │
        ▼
[1] Spatial Foveation (Cartesian / Chebyshev 2.5D Grid: 5 cm → 50 cm)
        │
        ▼
[2] Semantic Filter (PolarNet / SemanticKITTI)
        │
        ▼
[3] Geometric 2.5D Mapping (ΔZ Curb / Pothole & Overhead Check)
        │
        ▼
[4] Temporal Memory & TTC Engine (DBSCAN + Life Counters)
        │
        ▼
[5] Binary Serialization (Float32Array over WebSockets)
        │
        ▼
[6] Visualization UI (React + Three.js)
```

## Tech Stack

* **ML & Perception:** PyTorch, PolarNet / PolarSeg, SemanticKITTI, NumPy, Scikit-learn[cite: 1, 3]
* **Backend & Streaming:** Python `asyncio`, WebSockets, binary `Float32Array` payloads[cite: 1, 3]
* **Frontend / Viz:** React, Vite, JavaScript, Three.js[cite: 1, 3]

---

## Reported Deck Benchmarks (vs. Baseline 3D LiDAR)

* **Frame Rate:** `30 FPS` vs. `4 FPS`[cite: 1, 4, 5]
* **Network Latency:** `30 ms` (streaming range `30–120 ms`) vs. `250 ms`[cite: 1, 4, 5]
* **Payload Size:** `400 KB/frame` vs. `1.92 MB/frame` (`79%` savings)[cite: 1, 4, 5]
* **Point Filtering:** `23,000` retained semantic points from `120,000` (`81%` reduction)[cite: 1, 4, 5]
* **Reported TTC Accuracy:** `74%`[cite: 1, 5]

---

## Planned Next Steps

* Velocity-aware dynamic foveation (replacing static distance tiers)[cite: 1, 6]
* Persistent multi-object ID tracking under occlusion and weather shifts[cite: 1, 6]
* Extended panoptic segmentation for instance-level separation[cite: 1, 6]
* Feedback/correction logging for drift and sensor-degradation monitoring[cite: 1, 6]
* TensorRT/CUDA edge deployment (e.g., NVIDIA Jetson Orin)[cite: 1, 6]
