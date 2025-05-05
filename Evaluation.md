Evaluation

This page provides a detailed evaluation of the custom GPU Path Tracer developed in Unity compared to Unity's built-in renderer. The evaluation criteria focus on performance metrics and visual quality differences measured using built-in Unity tools: Unity Profiler and Unity Stats.

Evaluation Criteria

The evaluation covers two main aspects:

Performance: GPU and CPU render timings, measured in milliseconds per frame.

Visual Quality: Subjective assessment based on clarity, realism, and overall rendering fidelity across varying complexities.

Evaluation Methodology

To perform the evaluation, two scenarios were defined:

Scene Complexity Scaling:

Different numbers of objects (triangles) were tested in the scenes (e.g., 10,000, 50,000, 100,000 triangles).

Mesh Complexity Scaling:

Evaluated the renderers' performance and image quality with different mesh complexities (low-poly to high-poly meshes).

Tools Used:

Unity Profiler: Provides detailed timing information on CPU/GPU load, draw calls, and memory usage.

Unity Stats Window: Offers quick runtime insights into FPS, draw calls, and memory footprint during live runs.

Results