# Modular Keyboard Tenting System (Roll & Pitch Control)

Welcome to the open-source repository for the **Modular Keyboard Tenting System**.

This project provides design instructions, and engineering concepts for building a highly adjustable, material-agnostic ergonomic stand specifically for split mechanical keyboards. Most tenting solutions only allow for fixed front-to-back tilt. This modular system introduces independent, micro-adjustable **Roll Control (side-to-side tenting)** and **Pitch Control (tilt angle)**, allowing users to dial in their ideal wrist ergonomics using easily accessible materials.

---

## Technical Overview (Blueprint)

The design is based on a variable triangle geometric relationship between the desk, footing, and intermediate plane.

![Modular Keyboard Tenting System Blueprint](blueprint.jpeg) *(Note: Blueprint graphics are generated for visual reference.)*

### Functional Components:

*   **[1] Footing Assembly (Roll Control):** Forms a variable triangle with the desk and the intermediate plane. Adjusting the footing height ($H$) or shifting its position ($X$) in/out directly alters the geometric angle, controlling the **Roll angle** ($\alpha$). Silicon pads on top provide friction against the plane.
*   **[2] Intermediate Plane:** Connects the roll footing to the upper pitch offset. Made from any flat, rigid sheet material. Features silicon rubber bumpers underneath where it makes contact with the desk to prevent slipping.
*   **[3] Tenting Offset (Pitch Control):** Custom-angled wedges mounted on top of the plane that control **Pitch angle** (front-to-back keyboard tilt).
*   **[4] Exemplar Keyboard Half (Reference):** The split mechanical keyboard half being mounted.

---

## Features & Advantages

*   **Independent Dual-Axis Adjustment:**
    *   **Roll System (Footing):** Fine-tune lateral tenting by adding/removing Lego layers ($H$) or sliding the footing relative to the plane ($X$).
    *   **Pitch System (Offset):** Swap or modify wedge angles (e.g., 5°, 10°, 15°) for custom tilt.
*   **Rapid Prototyping & Material Agnostic:** Start with low-cost materials like Lego and packaging foam to test angles before committing to permanent 3D prints or CNC parts.
*   **Friction-Based Stability:** Strategic silicon bumpers eliminate sliding while keeping the system easy to re-adjust without complex mechanical clamps.
*   **Axis Swapping ("The Flip"):** Invert the assembly positions (footing under keyboard, offset on desk) to seamlessly reverse which component controls pitch vs. roll. 
  
---

## Materials & Flexibility Options

You can build this project using whatever tools and materials are available to you:

| Component | Rapid Prototyping (Fast & Cheap) | Permanent Build Options |
| :--- | :--- | :--- |
| **Footing `[1]`** | Lego / Mini-Lego bricks (easy height stackable) | 3D Printed blocks, carved wood, or aluminum |
| **Plane `[2]`** | 3mm Laser-cut Clear Acrylic sheet | Polished Plywood, Acrylic, or Sheet Aluminum |
| **Offset `[3]`** | Packaging Foam (cut & hot-glued to plane) | 3D Printed PLA/ABS wedge, solid rubber |
| **Friction Pads** | Adhesive silicon rubber feet / bubble dots | Custom silicone strip matting |

---

## Bill of Materials (BOM)

To build a stand for one keyboard half:

### Fabrication:
*   Plane: A cut out of 3mm / 1/8in rigid sheet (Acrylic, Wood, or Aluminum).
*  Offset: 3D printable pitch wedge (optional if cutting out of wood or foam).

### Off-the-shelf Hardware & Parts:
*   **Lego Parts for Base:** 1x Baseplate (approx. 8x16 studs) + assorted bricks/plates for height adjustment.
*   **Packaging Foam / Wedge Material:** For fast prototyping of the pitch offset.
*   **Silicon Bumper Feet:** Adhesive silicon rubber pads (placed on top of Lego footing and under plane edge).
*   **Fasteners/Adhesive:** Hot glue (for foam), double-sided tape, or thin velcro dots to secure the offset to the plane.

---

## Build & Tuning Instructions

1.  **Assemble the Roll Footing:** Build the Lego structure according to the footing section in the blueprint. Stick silicon friction pads on the top studs.
2.  **Prepare the Plane:** Cut your chosen sheet material (Acrylic, Wood, Aluminum). Attach silicon rubber bumpers along the edge that rests on the desk.
3.  **Prototype the Pitch Offset:** Cut packaging foam to your preferred angle. Temporarily secure or hot-glue it onto the top surface of the plane.
4.  **Dial In Ergonomics:**
    *   **To adjust Roll:** Slide the footing in/out relative to the plane ($X$), or change Lego stack height ($H$).
    *   **To adjust Pitch:** Trim or swap out the foam/3D-printed wedge.
5.  **Mount Keyboard:** Place your keyboard half onto the offset.

---

## Demo

[![Watch on YouTube](https://img.youtube.com/vi/SkjElFwQtoU/hqdefault.jpg)](https://www.youtube.com/watch?v=SkjElFwQtoU)

▶️ **Video Overview & Demonstration:** [Watch on YouTube](https://www.youtube.com/watch?v=SkjElFwQtoU)

![Demo 1](IMG_3715.jpg)
![Demo 2](IMG_3714.jpg)

---

## License

This project is open-source hardware licensed under the **MIT License**. See the `LICENSE` file for details.

## Contributing

We welcome contributions! Please open an issue to discuss proposed changes or submit a Pull Request. We are particularly interested in alternative footing mechanisms, parametric CAD generators, and keyboard-specific wedge designs.
