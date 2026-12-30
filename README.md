<a href="https://abhilashshah.dev/">
<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/room-still-dark.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/room-still-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/room-dark.webp">
  <img src="assets/room-light.webp" width="100%" alt="A room drawn as a 3D point cloud. A person labelled Abhilash walks around a table while boxes track them, a shelf, a chair, a monitor and a plant, each with its distance from the camera.">
</picture>
</a>

# Abhilash Shah

**Lead Computer Vision Engineer** · [abhilashshah.dev](https://abhilashshah.dev/) · [LinkedIn](https://www.linkedin.com/in/shah-abhilash/)

I architect and build real-time vision systems that run live under strict latency and reliability limits, in C++, CUDA and TensorRT. That is me walking around the table, being tracked.

**[Walk around this room in 3D](room.stl)**: drag to turn it, scroll to zoom.

## Pick an object

<details open>
<summary><b>Abhilash</b>: multi-object tracking</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/person-dark.webp">
  <img src="assets/person-light.webp" width="440" alt="A person walking, held in a 3D tracking box">
</picture>

A detector misses people from one frame to the next. A tracker has to hold each identity through the gaps.

I architected and led the primary tracking and graphics platform for an entire live broadcast season, with 100% production uptime.

`C++` `CUDA` `TensorRT` `OpenGL` `Qt` `Docker`

</details>

<details>
<summary><b>Monitor</b>: low-latency video</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/monitor-dark.webp">
  <img src="assets/monitor-light.webp" width="440" alt="A monitor in a 3D box">
</picture>

Graphics on live video have to land on the right frame.

I built a 4K50 processing pipeline with 6 to 7 frames of end-to-end latency, run by a single operator.

`C++` `CUDA` `OpenGL` `SDI` `NDI` `RTSP` `WebRTC` `GStreamer` `FFmpeg`

</details>

<details>
<summary><b>Chair</b>: 6-DoF pose</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chair-dark.webp">
  <img src="assets/chair-light.webp" width="440" alt="An office chair in a 3D box">
</picture>

Three values for position and three for rotation describe exactly how an object sits in space.

I took 6-DoF object tracking from research prototype to real-time native code on Android XR devices.

`Native C++` `Android NDK` `OpenCV`

</details>

<details>
<summary><b>Shelf</b>: what I work with</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shelf-dark.webp">
  <img src="assets/shelf-light.webp" width="440" alt="A bookshelf in a 3D box">
</picture>

| Shelf | On it |
| :-- | :-- |
| Languages | C++ (primary), Python |
| Inference and GPU | TensorRT, CUDA, PyTorch, ONNX, GPU memory and latency optimization |
| 3D and perception | OpenCV, 6-DoF tracking, 3D reconstruction, Gaussian Splatting, SLAM (proof of concept) |
| Real-time video | RTSP, WebRTC, GStreamer, FFmpeg, SDI, NDI, multi-stream synchronization |
| Systems | Linux, Docker, multi-threaded C++, Android NDK, edge devices |

</details>

<details>
<summary><b>Plant</b>: what I want to grow into next</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/plant-dark.webp">
  <img src="assets/plant-light.webp" width="440" alt="A potted plant in a 3D box">
</picture>

- Robotics perception systems
- Multi-sensor fusion
- Edge AI deployment
- High-performance real-time architectures
- AI-first deep-tech products

</details>

<details>
<summary><b>Sofa</b>: sit down, let's talk</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sofa-dark.webp">
  <img src="assets/sofa-light.webp" width="440" alt="A sofa in a 3D box">
</picture>

For a role, a consulting project or a good vision problem:

- Website and contact form: [abhilashshah.dev](https://abhilashshah.dev/)
- LinkedIn: [shah-abhilash](https://www.linkedin.com/in/shah-abhilash/)
- Email: [98abhilash@gmail.com](mailto:98abhilash@gmail.com)

</details>

## The camera itself

I designed a synchronized 12-camera RGB and thermal 360° pipeline at 1080p60 that gives 4 people their own viewpoint at the same time.

<sub>The room is a simulated point cloud, drawn in Python with NumPy. No real scan or client data.</sub>
