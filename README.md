# ❄️ FrostBlossom — Recursive Canvas Art

An interactive **recursive drawing** project built in pure **HTML + JavaScript**, visualizing tree-like frost blossoms and stars using the HTML5 `<canvas>` API.

---

## 🌸 Overview
**FrostBlossom** demonstrates how recursion can generate complex, organic patterns such as fractal trees, flowers, and stars — all drawn procedurally from mathematical geometry.

The artwork evolves with **levels (1–8)** and two **modes**:
- **Level 1–5** → Recursive tree branches  
- **Level 6** → Single flower petals at each tip  
- **Level 7** → Multi-petal flower clusters  
- **Level 8** → Adds central star and child stars  

Modes:
- **One** → A single tree drawn upward  
- **Many** → Six trees arranged in a circular formation  

---

## 🎞️ Main Demo Animation

![Main Demo](demo/demo.gif)

---

## 🖼️ Static Showcase (JPG)

| ![demo_01](demo/demo_01.jpg) | ![demo_02](demo/demo_02.jpg) |
|:--:|:--:|
| *Level 8 – Tree Formation* | *Level 7 – Branch Expansion* |

| ![demo_03](demo/demo_03.jpg) | ![demo_04](demo/demo_04.jpg) |
|:--:|:--:|
| *Level 6 – Single Flowers* | *Level 8 – Star + Flowers* |

---

## 🧩 Controls
| Control | Description |
|----------|-------------|
| `<` `>` | Decrease or increase recursion **Level** (1–8) |
| Switch Version | Toggle between **One** and **Many** blossom layouts |

At higher levels, more visual elements appear automatically.

---

## 🧠 Core Concepts
- **Recursive geometry**: Each branch spawns two sub-branches at fixed angles (±60°).  
- **Polar → Cartesian conversion** for branch endpoints:  
  ```js
  x2 = x1 + Math.cos(θ) * radius;
  y2 = y1 + Math.sin(θ) * radius;

## 🧩 How it works?
This project uses **recursive geometry** and **polar-to-Cartesian coordinate conversion** to generate symmetrical fractal structures.

**Simply open the file in any modern web browser — no installation required.**

```bash
# Example
open FrostBlossom.html   # macOS
start FrostBlossom.html  # Windows