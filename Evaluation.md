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

### **Iteration 1 (1 cube, 1 plane, 1 directional light)**

**Unity Built-In:**

Render Time: 2.4ms (424 FPS)

Memory Usage: 254 MB

**Ray Tracing:**

Render Time: 38.9ms (25.7 FPS) — ~16× slower

Memory Usage: 278 MB — ~9% higher

**Result:** Even with the simplest scene, ray tracing introduces significant performance overhead. The FPS drops drastically despite the same number of triangles (3k). This shows the cost of ray tracing’s physically accurate lighting model, even when geometry is minimal.

### **Iteration 2 (3 cubes, 1 plane, 1 directional light, 2 point lights)**

**Unity Built-In:**

Render Time: 2.6ms (381 FPS)

Memory Usage: 255 MB

**Ray Tracing:**

Render Time: 70.9ms (14.1 FPS) — ~27× slower

Memory Usage: 280 MB — ~10% higher

**Result:** Adding lights and objects worsens performance more steeply for ray tracing. Despite fewer triangles (12.3k vs 15.9k), the ray-traced version is significantly slower, suggesting ray count, bounce handling, and lighting computations are the main bottlenecks.

### **Visual Quality Evaluation**

![Screenshot_2025-05-06_040505](https://github.com/user-attachments/assets/3b8f965f-b4b6-4bed-8a34-11e09ccd1095)

![Screenshot_2025-05-06_041543](https://github.com/user-attachments/assets/2c2ff8ea-0df6-4628-8945-ff2f68c63bd0)

It is obvious - ray tracer does much better job at creating photo-realistic renders. It can be observed by how the light behaves in pictures above: Ray-tracer creates softer shadows, allows for environment contribution, creates natural reflections, diffuse. Also allows features like anti-aliasing, depth of field. But it does come at a high cost of calculating close to real-life light behaviour.

### **Big O Notation**

**Ray-Tracing:**

Rays per pixel (R);

Number of pixels (P);

Ray bounces (B);

Scene objects (N);

**Total complexity: O(P × R × B × N)**

**Rasterization (Unity built-in):**

Total number of pixels (screen resolution) (P);

Total number of vertices in scene (V);

Number of triangles (T);

Average overdraw factor (usually small constant: 1–4) (D);

**Total Complexity ≈ O(V + T × A + P × D)**

Rasterization is several times cheaper in complexity — which explains its privilege in efficiency.
