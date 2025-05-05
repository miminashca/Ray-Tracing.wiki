# **Development**

This page documents my project's step-by-step development journey.

## **Development Timeline and Progress**

Throughout the project, I followed [Sebastian Lague's "Coding Adventure: Ray Tracing"](https://www.youtube.com/watch?v=Qz0KTGYJtUk) tutorial on YouTube, supported by insights from the book ["Ray Tracing in One Weekend" by Peter Shirley](https://raytracing.github.io/books/RayTracingInOneWeekend.html).

### **Initial Setup**
<img width="300" alt="Снимок экрана 2025-05-04 в 16 39 23" src="https://github.com/user-attachments/assets/8cdc6402-f33e-4de5-a3c7-2bc5c00512dd" />

I started by setting up an empty project in Unity's built-in rendering pipeline. I have to credit amazing work Sebastian did by providing the tutorial. I used some of his code for reference, mainly for setting up the shader and helper functions - as it wasn't the focus of this project. The focus was understanding the core features used for rendering, and the math and logics behind Ray-Tracing. Running a bit forward - I must say that by reading and following the tutorial and book (mentioned above), I successfully accomplished my goal.

### **Steps implementing the Ray-Trasing (and ray-casting) logics**

First I created the sphere intersection and basic shading. The book describes in detail the math behind it. 
After that - I wrote first iteration on "Trace" function - it traced the ray, and after reaching the max bounce count (or entering the void) it output the result - ("didHit" true or false) - did it reach the light source, or not.

<img width="300" alt="Снимок экрана 2025-05-04 в 21 27 39" src="https://github.com/user-attachments/assets/7430103a-0c29-4f49-a30e-361f80aef5d2" />

The result was already convincing, but very noisy. At that point I implemented the multiple rays per pixel logics. The result came out very nice - but I had to carefully manage the max number of rays allowed per pixel - as it began to be very laggy.

In order to eventually get a smooth render - I made an accumulate shader, which basically layered frames - allowing me to get nice results (after some time, half-a-minute to minute), without raising the num of rays per pixel drastically.

<img width="300" alt="Снимок экрана 2025-05-04 в 21 29 14" src="https://github.com/user-attachments/assets/0beb90b3-2a33-42c7-b95d-b4372a756d73" />

Next step - Environment lighting contribution

<img width="300" alt="Снимок экрана 2025-05-04 в 23 30 44" src="https://github.com/user-attachments/assets/f976bc96-6a56-40cf-a0a2-0a3bf5b1cff0" />

And adding diffuse:

<img width="300" alt="Снимок экрана 2025-05-05 в 00 44 18" src="https://github.com/user-attachments/assets/50571506-bc65-48a5-b6f0-e1036d6d312e" />
<img width="300" alt="Снимок экрана 2025-05-05 в 00 42 30" src="https://github.com/user-attachments/assets/c8a651aa-2a05-422c-b673-ac85b622dab8" />


Next - adding meshes intersection logics to ray-tracing shader. That was quite a pain. First - the mesh dividing logics made by Sebastian didn't work properly for me - so with some debugging, ChatGPT and a bit of stress I had to fix it. But good news - I managed. Bad news - at that point it began almost impossible to render the images. Because of meshes, my tiny MacBook started having real hard time just running Unity. I did make some renders - but quite low quality (to render that it already was taking approx 5 minutes, and periodically crashing Unity - forcing me to restart the laptop).
<img width="825" alt="Снимок экрана 2025-05-05 в 11 08 42" src="https://github.com/user-attachments/assets/8aab98ac-d450-48f6-9874-a94d1e4b12e6" />

I have to mention - lowering Max Bounce Count or Num Rays Per Pixel (even better) did help the situation - but the image this way was turning out not pretty(.

Next - adding smoothness value to material.

<img width="300" alt="Снимок экрана 2025-05-05 в 11 41 12" src="https://github.com/user-attachments/assets/b831e423-bdde-4770-9d97-53655a6a8935" />

And specular probability + specular color:

<img width="300" alt="Снимок экрана 2025-05-05 в 11 50 17" src="https://github.com/user-attachments/assets/a09d7d63-a12d-483d-9403-8c88aa7d6abb" />

Diverge (Jitter) for anti-aliasing:

<img width="1680" alt="Снимок экрана 2025-05-05 в 14 16 10" src="https://github.com/user-attachments/assets/8ed255a7-50fa-4ba0-94f7-774ec7857ca0" />
<img width="1680" alt="Снимок экрана 2025-05-05 в 14 15 58" src="https://github.com/user-attachments/assets/f46808ee-d039-4417-abc0-179c94298464" />

And finally - Depth of Field:

<img width="500" alt="Снимок экрана 2025-05-05 в 14 25 33" src="https://github.com/user-attachments/assets/111bc9ea-a79d-4766-9da5-a6d1dac274a9" />
<img width="500" alt="Снимок экрана 2025-05-05 в 16 39 13" src="https://github.com/user-attachments/assets/7129087b-3a53-4927-b5ad-159bfff7e646" />

## **Conclusion**

That rounds-up the process of implementing my slow but beautiful ray-tracer in Unity :).
I didn't count exact hours - but I spent ~60 hours (4 days) on this (including this documentation, analysis, evaluation).

For future perspective - I am planning on optimising it, and adding more complex features (maybe subsurface scattering?). It will be pretty easy to iterate on this project - all code is modular, well structured and commented - to put it short - ready for future experiments! I will read next parts of book and watch a follow-up tutorial by Sebastian, and hopefully that will lead me to even more impressive results. 

