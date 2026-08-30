# Modular Keyboard Tenting System (Pitch & Yaw Control)

Welcome to the open-source repository for the **Modular Keyboard Tenting System**.

This project provides design files and instructions for building a highly adjustable ergonomic stand specifically for split mechanical keyboards. Most tenting solutions only allow for pitch (front-to-back tilt). This modular system introduces **Yaw Control (rotation)** and **Pitch Control (tilt)** independently, allowing users to find their perfect ergonomic angle.

The design utilizes a multi-layered approach combining:
1.  Standard **Lego-compatible** parts for the base (rapid prototyping and rotation).
2.  **Laser-cut Acrylic** for the main platform.
3.  **3D Printed Wedges** for angle control.

---

## Technical Overview (Blueprint)

This design is based on precise engineering principles. Refer to the drawing below for the component breakdown and functionality diagrams.

![Modular Keyboard Tenting System Blueprint](blueprint.jpeg) *(Note to Repo Owner: Replace this with your actual image path or host the image elsewhere)*

### Functional Components:

*   **[1] Lego Footing Assembly:** The foundation of the system. Recreates the specific pattern of studs and friction pads shown in the blueprint. It provides stable placement on a desk while acting as a rotational bearing.
*   **[2] Clear Acrylic Plane:** An intermediate platform with polished edges. It connects the lower footing to the upper offset. Its smooth surface facilitates yaw adjustment.
*   **[3] Black Tenting Offset (Wedges):** Custom-angled wedges (5°, 10°, 15° options) that determine the precise **Pitch Control** (keyboard tilt).
*   **[4] Exemplar Keyboard Half (Reference):** The keyboard being mounted.

---

## Features & Advantages

*   **Dual-Axis Adjustment:**
    *   **Yaw System (A):** The Acrylic Plane rotates freely on the Lego Footing, allowing +/- 10° of rotational adjustment for optimal wrist alignment.
    *   **Pitch System (B):** Swap different degree Wedges to control the keyboard's tilt angle (e.g., 5°, 10°, 15°).
*   **Rapid Prototyping & Low Cost:** Uses standard Lego parts for the core mechanical base.
*   **Modular Design:** Easily swap components or create new wedge angles.
*   **Open Hardware:** Fully customizable; download the files and tweak the design to fit your specific keyboard profile.

## Current Limitations (Cons)

*   **Stability:** Being multi-part and relying on friction for adjustments, it is not as rigid as a fixed metal stand and may have slight wobbles.
*   **Fabrication Required:** Requires access to a laser cutter and a 3D printer.

 
---

## Bill of Materials (BOM)

To build a full stand (for one half), you will need:

### Custom Parts (Use files in repo):
*   `Acrylic_Plane_V1.dxf`: Laser cut from 3mm/1/8in clear acrylic.
*   `Wedge_10deg_V1.stl`: 3D printed in black (PLA or ABS recommended). *Swap degree as needed.*

### Lego Parts (Refer to Footing Diagram [1] in Blueprint):
*   1x Standard Baseplate (approx. 8x16 studs).
*   Assorted grey or black plates and bricks to match the specific layout in the blueprint.
*   2x standard 2x2 round tiles with a friction surface (or use non-slip dots).

### Setup:
*   Double-sided tape, non-slip matting, or thin velcro dots to secure the keyboard to the wedge.

---

## Build Instructions

### Step 1: Lego Footing Assembly
Assemble the grey Lego structure on the baseplate according to the top-down and side-profile views in the "[1] FOOTING" blueprint section. Install the two friction pads level with the rest of the structure.

### Step 2: Install the Clear Acrylic Plane
Place the fabricated [2] Clear Acrylic Plane centrally over the stud pattern of the completed Footing.

### Step 3: Position the Black Tenting Offset
Select your desired angled wedge and place the [3] Black Tenting Offset on top of the Clear Acrylic Plane.

### Step 4: Mount the Keyboard
Apply double-sided tape or velcro to the "Friction Surface" of the wedge, and carefully place your [4] Keyboard Half onto it.

---

## How to Adjust

*   **Yaw (Rotation):** Grasp the edges of the Clear Acrylic Plane and rotate the entire upper assembly. The friction between the parts holds the position.
*   **Pitch (Tilt Angle):** Remove the current Wedge and swap it for a different degree version from your set.

---

## Demo

![Demo 1](IMG_3715.jpg)
![Demo 2](IMG_3714.jpg)
---

## License

This project is open-source hardware licensed under **[MIT]**. See the `LICENSE` file for details.

## Contributing

We welcome contributions! Please open an issue to discuss proposed changes or submit a Pull Request. We are particularly interested in alternative footing designs and keyboard-specific wedges.
