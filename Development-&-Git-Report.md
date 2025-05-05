# **Development & Git Report**

This page documents my project's step-by-step development journey, version control practices, and workflow using Git and GitHub.

## **Development Timeline and Progress**

Throughout the project, I followed [Sebastian Lague's "Coding Adventure: Ray Tracing"](https://www.youtube.com/watch?v=Qz0KTGYJtUk) tutorial on YouTube, supplemented by insights from the book ["Ray Tracing in One Weekend" by Peter Shirley](https://raytracing.github.io/books/RayTracingInOneWeekend.html).

### **Initial Setup**
<img width="300" alt="Снимок экрана 2025-05-04 в 16 39 23" src="https://github.com/user-attachments/assets/8cdc6402-f33e-4de5-a3c7-2bc5c00512dd" />

I started by setting up an empty project in Unity's built-in rendering pipeline. I have to credit amazing work Sebastian did by providing the tutorial. I used some of his code for reference, mainly for setting up the shader and helper functions - as it wasn't the focus of this project. The focus was understanding the core features used for rendering, and the math and logics behind Ray-Tracing. Running a bit forward - I must say that by reading and following the tutorial and book (mentioned above), I successfully accomplished my goal.

### **First steps implementing the Ray-Casting logics**
<img width="300" alt="Снимок экрана 2025-05-04 в 21 27 39" src="https://github.com/user-attachments/assets/7ae27763-ecba-494c-a54c-d7e55eacf09c" />




Sphere intersection and basic shading.

Camera and Rays:

Implemented camera and ray generation logic.

Shader and Material System:

Set up HLSL shaders for ray tracing.

Added support for material properties (diffuse, specular, emissive).

Sphere and Mesh Rendering:

Implemented correct handling of sphere buffers and mesh chunking for GPU rendering.

Accumulation Buffer:

Added frame accumulation logic to progressively refine rendered images.

Environmental Lighting:

Implemented sky gradient and sun disk lighting.

Anti-Aliasing (Jitter):

Added and fine-tuned per-pixel jitter to improve rendering quality.

Depth of Field:

Completed implementation of depth-of-field effect via aperture sampling for realistic image blur.

