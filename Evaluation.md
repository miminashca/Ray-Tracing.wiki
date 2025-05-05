# **Evaluation**

This page provides an evaluation of the custom GPU Ray-Tracer developed in Unity compared to Unity's built-in renderer. The evaluation criteria focus on performance metrics and visual quality differences measured using built-in Unity tools: Unity Profiler and Unity Stats.

## **Evaluation Criteria**

The evaluation covers two main aspects:

**Performance:** GPU and CPU memory usage, and render timings (measured in milliseconds per frame) across varying complexities.

**Visual Quality:** Assessment based on clarity, realism, and overall rendering fidelity.

## **Evaluation Methodology**

To perform the evaluation, two scenarios were defined:

**Scene Complexity Scaling:** Different numbers of light objects were tested in the scenes.

**Mesh Complexity Scaling:** Evaluated the renderers' performance and image quality with different mesh complexities (triangles count).

## **Tools Used**

**Unity Profiler:** Provides detailed timing information on CPU/GPU load, draw calls, and memory usage.

**Unity Stats Window:** Offers quick runtime insights into FPS and triangles count.

## **Results**