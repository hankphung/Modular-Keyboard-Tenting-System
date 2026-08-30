# Contributing to Modular Keyboard Tenting System

Thank you for your interest in contributing! This is an open-source DIY hardware project and all kinds of contributions are welcome — from fixing typos in the docs to sharing your own design variations.

---

## Ways to Contribute

| Contribution type | How |
|-------------------|-----|
| Bug reports / build issues | Open a GitHub Issue |
| Design improvements | Fork → modify → open a Pull Request |
| New keyboard mount adapters | Open a Pull Request with STL + CAD source |
| Documentation / photos | Open a Pull Request |
| Bill-of-materials corrections | Open a Pull Request or Issue |

---

## Reporting Issues

When opening an issue please include:

- A clear description of the problem.
- Which part(s) are affected (e.g., `tenting_arm.stl`).
- Your printer / cutter settings if it is a fabrication issue.
- Photos if possible.

---

## Submitting a Pull Request

1. **Fork** the repository and create a new branch from `main`:
   ```bash
   git checkout -b feature/my-improvement
   ```

2. Make your changes. Follow the guidelines below.

3. Commit with a descriptive message:
   ```bash
   git commit -m "Add Dactyl Manuform mount adapter"
   ```

4. Open a Pull Request against `main` and describe what you changed and why.

---

## Design File Guidelines

- **Source CAD files** — Fusion 360 (`.f3d`) is preferred. STEP (`.step`) is also accepted.
- **STL exports** — export at a resolution suitable for FDM printing (0.01 mm chord deviation / 0.1 mm angle tolerance is a good starting point).
- **Laser cut files** — DXF (AutoCAD 2013) and SVG are both accepted. Ensure all paths are closed.
- Keep file names lowercase with underscores (e.g., `tenting_arm_v2.stl`).
- Place files in the correct directory: `cad/`, `stl/`, or `laser/`.

---

## Documentation Guidelines

- Write in clear, plain English.
- Use Markdown formatting consistent with the existing `README.md`.
- Include photos or diagrams where helpful (place them in `docs/`).

---

## Code of Conduct

Be respectful and constructive. This project follows the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

---

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).
