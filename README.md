# Compound-Microscope-Simulator

A physics-accurate interactive simulation of a compound microscope built using **HTML, CSS, and JavaScript (Canvas API)**.  

---

## Live Features

- Dual-lens system (Objective + Eyepiece)
- Real-time physics computation:
  - Lens equation
  - Magnification (linear & angular)
- Fully interactive controls:
  - Focal length (f₁, f₂)
  - Object distance (u₁)
  - Object height (h₀)
  - Tube length (L)
- Physics validation system (invalid optical configurations are blocked)
- Eyepiece field-of-view simulation
- Virtual + real image visualization
- Live system diagnostics panel

---

### Lens Equation

\[
\frac{1}{f} = \frac{1}{v} - \frac{1}{u}
\]


## Optical Pipeline

1. Object emits rays
2. Objective lens forms **real inverted image**
3. Intermediate image acts as object for eyepiece
4. Eyepiece produces **virtual magnified image**
5. Final image is visualized with angular magnification

---

## Physical Constraints

The system enforces realistic optical conditions:

- Object must form a **real image at objective lens**
- Intermediate image must lie **within eyepiece focal length**
- Invalid configurations trigger warnings instead of fake rendering

---

## Controls

| Parameter | Description |
|----------|-------------|
| f₁ | Objective focal length |
| f₂ | Eyepiece focal length |
| u₁ | Object distance |
| h₀ | Object height |
| L | Tube length |

Additional toggles:
- Eyepiece FOV visualization

---

## Output Metrics

- Image distances (v₁, v₂)
- Magnifications (m₁, m₂)
- Total linear magnification
- Angular magnification (visual perception model)

---

## Tech Stack

- HTML5 Canvas API
- Vanilla JavaScript (Physics Engine)
- CSS3 (Dark scientific UI)

---

## Project Highlights

- No external libraries used
- Fully procedural physics engine
- Strict sign convention enforcement
- Real-time optical validation system
- Designed for educational + research visualization

---

## Future Improvements

- Diffraction & Airy disk simulation
- Chromatic aberration modeling
- Lens aperture and intensity falloff
- Fourier optics-based imaging model
- Multi-lens extensible optical system (camera/telescope support)

---
