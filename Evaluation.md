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

## **Hardware Used**
(I couldn't test it on MacBook - Unity's GPU profiler said it's not going to work there. So I borrowed my friend's Windows laptop)

LENOVO LOQ 15APH8 - 15.6 inch - AMD Ryzen 7 - 16 GB - 512 GB - GeForce RTX 4060

<img width="300" alt="Снимок экрана 2025-05-05 в 22 36 06" src="https://github.com/user-attachments/assets/3d189e7d-e921-4fd5-a8d4-545395318a77" />


## **Test Scene setup**

I made a scene ("TestScene"), where I conducted my evaluation. **It contains:**

* **1 directional light** - used both by the shader, and by the standard rendering setup.
* **2 point lights** - for second iteration. For testing my shader they will be represented by small spheres with emission (spheres don't add much computing complexity, as they are not "meshes" in my setup). For builtin - those will be typical point lights, provided by Unity.
* **1 cube** for first iteration -> **3 cubes** for second iteration. I chose cubes - as they are already treated as meshes by the shader, but still moderate complexity and don't freeze out my laptop. Spheres are treated as meshes by Unity, and by my shader they are treated more as a "mathematical representation of a shape", thus the calculations are going to be different, and I am not sure if it will be a fair comparison. 
* **1 plane** to have cubes standing on it, to see shadows, reflections.

## **Elapsed time**

Each test-session takes same time for the clarity of testing. I run the setup for 30s straight each iteration. After that - I note down the stats, and process them.

Note: my laptop will be on charge at all times.

## **Results**


