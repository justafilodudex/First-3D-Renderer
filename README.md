# First 3D Renderer

A 3D software renderer written from scratch in **pure Java**. There's no OpenGL, no game engine and no 3D library. Every step, from rotating the points to deciding the colour of each pixel, is done by hand in a single file using only Java's built-in Swing toolkit.

The demo shows a sphere made of coloured patches that you can spin around with two sliders.

<img width="401" height="396" alt="3DRender" src="https://github.com/user-attachments/assets/5f5a3bdd-d9b4-463c-b762-d31e5f49c01d" />

## Table of Contents

- [Features](#features)
- [Controls](#controls)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [How It Works](#how-it-works)
- [Customising the Demo](#customising-the-demo)
- [Project Structure](#project-structure)
- [Limitations and Ideas for Improvement](#limitations-and-ideas-for-improvement)
- [Acknowledgements](#acknowledgements)

## Features

- **Fully software-rendered.** Every pixel is calculated on the CPU and written into a `BufferedImage`.
- **Real 3D rotation** using hand-written 3x3 rotation matrices.
- **Z-buffering**, so triangles in front correctly hide the ones behind them.
- **Triangle rasterisation with barycentric coordinates** to work out which pixels each triangle covers.
- **Shaded surfaces.** Faces turn darker as they angle away from the viewer, using gamma-aware colour maths.
- **Procedural geometry.** A tetrahedron is repeatedly subdivided and pushed outwards to approximate a sphere.
- **No dependencies.** Only the Java standard library (`javax.swing`, `java.awt`).

## Controls

| Control | Effect |
|---------|--------|
| **Bottom slider** | Heading: rotates the model left and right (0° to 360°) |
| **Right slider** | Pitch: tilts the model up and down (-90° to 90°) |

The scene redraws every time you move a slider.

## Requirements

- **Java Development Kit (JDK) 8 or newer**

Check that it's installed:

```bash
java -version
javac -version
```

If not, install a JDK such as [Eclipse Temurin](https://adoptium.net/) or, on macOS with Homebrew, `brew install openjdk`.

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/s4251447/First-3D-Renderer.git
cd First-3D-Renderer

# 2. Compile
javac DemoViewer.java

# 3. Run
java DemoViewer
```

A 400x400 window opens. Drag the sliders to rotate the shape.

You can also open `DemoViewer.java` in an IDE such as VS Code, IntelliJ IDEA or Eclipse and run it from there.

## How It Works

Each time the window repaints, the renderer runs this pipeline:

1. **Build the geometry.** The scene starts as a tetrahedron with 4 triangles (white, red, green and blue). Each triangle is made of three `Vertex` points.
2. **Inflate into a sphere.** Every triangle is split into four smaller ones by adding a new vertex at the midpoint of each edge. Each vertex is then pushed out to the same distance from the centre, so the flat shape becomes rounder. Doing this 3 times turns 4 triangles into **256**.
3. **Build the rotation.** The two slider values become a *heading* matrix (spinning around the vertical axis) and a *pitch* matrix (tilting around the horizontal axis). Multiplying them gives a single transform:

   ```
   heading = | cos(h)  0  sin(h) |      pitch = | 1    0       0    |
             |   0     1    0    |              | 0  cos(p)  sin(p) |
             | -sin(h) 0  cos(h) |              | 0  -sin(p) cos(p) |
   ```

4. **Transform every vertex** by multiplying its position by that matrix.
5. **Shade the triangle.** The surface normal is found with a cross product of two edges. The more directly the triangle faces the viewer, the brighter its colour. The scaling is done in a gamma-aware way (`getShade`) so the brightness looks natural.
6. **Move to screen space.** Coordinates are shifted so the model sits in the centre of the panel.
7. **Find the pixels to fill.** A bounding box around the triangle limits the search. For each pixel inside it, the barycentric coordinates `b1`, `b2`, `b3` are calculated. If all three are between 0 and 1, the pixel is inside the triangle.
8. **Depth test.** The pixel's depth is interpolated from the three vertices as `b1*z1 + b2*z2 + b3*z3`. It's only drawn if it's closer than whatever is already stored in the z-buffer at that position.
9. **Display.** The finished image is drawn onto the panel.

## Customising the Demo

Open `DemoViewer.java` and try changing these:

| What | Where | Effect |
|------|-------|--------|
| Sphere smoothness | `INFLATE_STEPS` (default `3`) | `0` keeps the plain tetrahedron. Higher values are rounder but slower to render. |
| Colours | The four `Triangle` definitions in `main` | Change `Color.WHITE`, `Color.RED`, etc. |
| Window size | `frame.setSize(400, 400)` | Larger windows mean more pixels to calculate. |
| Slider defaults | `new JSlider(0, 360, 180)` and `new JSlider(..., -90, 90, 0)` | Starting rotation and range. |

## Project Structure

```
First-3D-Renderer/
├── DemoViewer.java   # The whole renderer and demo app
├── screenshots/
│   └── demo.png      # Image shown at the top of this README
└── README.md
```

Everything lives in `DemoViewer.java`:

| Piece | Role |
|-------|------|
| `main` | Sets up the window and sliders, builds the geometry, and contains the paint and rasterisation code |
| `Vertex` | A point in 3D space (`x`, `y`, `z`) |
| `Triangle` | Three vertices plus a colour |
| `Matrix3` | A 3x3 matrix with `multiply` and `transform` methods |
| `normal` | Calculates a triangle's surface normal |
| `getShade` / `clamp` | Gamma-aware brightness scaling, kept within 0 to 255 |
| `inflate` | Subdivides triangles and pushes vertices onto a sphere |

## Limitations and Ideas for Improvement

This is a first renderer, so it keeps things simple on purpose:

- **Orthographic projection.** There's no perspective, so distant parts of the model don't look smaller.
- **Simple lighting.** Brightness depends only on how much a face points at the viewer. There are no light sources, highlights or shadows.
- **Flat shading.** Each triangle has one solid colour, with no smooth blending across the surface.
- **Slider-only input.** There's no mouse drag rotation.
- **Hard-coded scene.** The model is built in code rather than loaded from a file.

Some next steps to try:

- Add perspective projection
- Rotate with mouse dragging
- Add a movable light source and Gouraud or Phong shading
- Load models from `.obj` files
- Add backface culling to skip triangles facing away from the viewer
- Redraw on a timer for automatic spinning

## Acknowledgements

Built as a learning project to understand how 3D graphics work under the hood.

