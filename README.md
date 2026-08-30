# Modular Keyboard Tenting System

A modular, highly adjustable tenting system for split mechanical keyboards. Provides independent **pitch (tilt)** and **yaw (rotation)** control using a mix of fabricated (3D-printed / laser-cut) and off-the-shelf parts.

> **Open-source DIY build** — all design files, instructions, and a full bill of materials are provided so anyone can build one at home.

---

## Table of Contents

1. [Features](#features)
2. [Repository Structure](#repository-structure)
3. [Bill of Materials (BOM)](#bill-of-materials-bom)
4. [3D Printing & Laser Cutting](#3d-printing--laser-cutting)
5. [Assembly Instructions](#assembly-instructions)
6. [Customization](#customization)
7. [Contributing](#contributing)
8. [License](#license)

---

## Features

- **Modular design** — works with most split keyboards that have a flat bottom.
- **Independent pitch control** — tilt each half of the keyboard to your preferred angle (0°–45°+).
- **Independent yaw control** — rotate each half for a more natural wrist position.
- **Mix of fabricated + off-the-shelf hardware** — only common M3/M4 fasteners and standard threaded inserts are required.
- **Fully printable** — all structural parts can be printed on a standard FDM printer (no supports required for most parts).
- **Laser-cut option** — flat base plates can alternatively be laser-cut from 3 mm acrylic or plywood.

---

## Repository Structure

```
Modular-Keyboard-Tenting-System/
├── cad/                        # Source CAD files (Fusion 360 / STEP)
│   ├── tenting_arm.f3d
│   ├── tenting_base.f3d
│   └── pivot_bracket.f3d
├── stl/                        # Ready-to-print STL files
│   ├── tenting_arm.stl
│   ├── tenting_base.stl
│   └── pivot_bracket.stl
├── laser/                      # DXF / SVG files for laser cutting
│   ├── base_plate.dxf
│   └── base_plate.svg
├── docs/                       # Photos and diagrams
│   └── assembly_diagram.png
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

> **Note:** CAD source files and STLs will be added in subsequent releases. Track progress in the [Issues](../../issues) tab.

---

## Bill of Materials (BOM)

### Fabricated Parts (per keyboard half)

| Part | Qty | Method | File |
|------|-----|--------|------|
| Tenting arm | 2 | 3D print | `stl/tenting_arm.stl` |
| Base plate | 1 | 3D print or laser cut | `stl/tenting_base.stl` / `laser/base_plate.dxf` |
| Pivot bracket | 2 | 3D print | `stl/pivot_bracket.stl` |

### Off-the-Shelf Hardware (per keyboard half)

| Part | Qty | Spec |
|------|-----|------|
| M3 × 8 mm socket cap screw | 8 | ISO 4762 |
| M3 × 16 mm socket cap screw | 4 | ISO 4762 |
| M3 hex nut | 8 | ISO 4032 |
| M3 heat-set threaded insert | 4 | OD 4.5 mm, L 4 mm |
| M4 × 20 mm thumb screw | 4 | for angle locking |
| M4 hex nut | 4 | ISO 4032 |
| Rubber foot / anti-slip pad | 4 | ~10 mm diameter |

---

## 3D Printing & Laser Cutting

### Recommended Print Settings

| Setting | Value |
|---------|-------|
| Layer height | 0.2 mm |
| Infill | 40 % (gyroid or grid) |
| Walls / perimeters | 4 |
| Material | PETG or PLA+ |
| Supports | None required (parts designed to print flat) |

### Heat-Set Inserts

Use a soldering iron set to **180–220 °C** (for PLA+) or **220–240 °C** (for PETG) to press M3 heat-set inserts flush into the designated holes on the base plate before assembly.

### Laser Cutting

Base plates can be cut from **3 mm acrylic** or **3 mm birch plywood**. Import `laser/base_plate.dxf` into your laser cutter software. Recommended settings vary by machine — do a test cut first.

---

## Assembly Instructions

> Full step-by-step photos will be added to `docs/` in the next release. The overview below describes the assembly sequence.

### Step 1 — Install heat-set inserts

Press four M3 heat-set inserts into the corresponding holes on the **base plate** while it is warm off the bed (or reheat with a soldering iron).

### Step 2 — Attach pivot brackets

Secure one **pivot bracket** to each end of the base plate using M3 × 8 mm screws and M3 nuts. Tighten until snug but not overtorqued — the bracket should still rotate freely on its pivot axis.

### Step 3 — Attach tenting arms

Slide a **tenting arm** into each pivot bracket and fix it at the desired tilt angle using an M4 × 20 mm thumb screw and M4 nut. Loosen the thumb screw to adjust, then re-tighten to lock.

### Step 4 — Mount your keyboard

Place your keyboard on the base plate. If your keyboard has standard M3 mounting holes (or you can use double-sided tape / rubber bands as a non-permanent method), secure it to the base plate.

### Step 5 — Adjust and lock angles

1. Loosen the pitch thumb screws on both tenting arms.
2. Tilt each arm to your desired angle.
3. Re-tighten the thumb screws firmly.
4. Rotate the base plate on the desk for yaw adjustment (no hardware needed — friction feet hold it in place).

### Step 6 — Attach rubber feet

Press rubber anti-slip pads onto the bottom of each tenting arm tip to protect your desk.

---

## Customization

All CAD source files are provided in **Fusion 360 (.f3d)** and **STEP (.step)** formats so you can modify any dimension. Common customizations include:

- **Maximum tilt angle** — change the arc slot length in `tenting_arm.f3d`.
- **Keyboard mount pattern** — modify the mounting hole pattern in `tenting_base.f3d` to match your keyboard.
- **Arm length** — extend the arm length for taller tenting positions.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) if you want to share your modifications with the community.

---

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting issues, design files, and pull requests.

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

Copyright © 2026 Phùng Đông Hưng (Hank)
