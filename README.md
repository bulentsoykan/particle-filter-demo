# Particle Filter — Interactive Demo

A browser-based, interactive dashboard for teaching the **Predict → Update → Resample** loop of a Particle Filter. No installation, no server, no build step — open `index.html` and it runs.

**Live demo:** [bulentsoykan.github.io/particle-filter-demo](https://bulentsoykan.github.io/particle-filter-demo)

---

## What is this?

This is an **Identical Twin Experiment**: one dot moves in a circle (the *physical twin* / ground truth), and a cloud of N random guesses (the *particles*) learn to track it using only noisy sensor readings.

The three phases are shown side-by-side at every step so students can see exactly what each operation does to the particle cloud.

```
┌──────────────┬──────────────┬──────────────┐
│  1. PREDICT  │  2. UPDATE   │  3. RESAMPLE │
│  noise grows │  obs weights │  best survive│
│  the cloud   │  the cloud   │  & duplicate │
├──────────────┴──────────────┴──────────────┤
│         RMSE tracking error over time       │
└─────────────────────────────────────────────┘
```

---

## The Three Steps

### 1 · Predict
Each particle is moved forward by a **random-walk motion model** — a small Gaussian nudge is added to every position. The cloud spreads out; uncertainty grows. All weights stay uniform (1/N).

```
x_t  =  x_{t-1}  +  ε,    ε ~ N(0, σ²_q)
```

### 2 · Update
A noisy sensor reading **z** arrives. Each particle is re-weighted by how likely it is to have produced that reading — particles close to the observation become bright and large; distant ones fade to near-zero.

```
w_i  ∝  exp( −‖x_i − z‖²  /  2σ²_obs )
```

Weights are normalised so they sum to 1. The **Effective Sample Size (ESS)** measures how spread the weight mass is:

```
ESS  =  1 / Σ w²_i   ∈ [1, N]
```

Low ESS means weight has collapsed onto a few particles — time to resample.

### 3 · Resample
N new particles are drawn **with replacement**, proportional to the current weights. High-weight particles are duplicated; low-weight ones are discarded. Weights reset to 1/N.

---

## Interactive Controls

| Control | What to try |
|---|---|
| **▶ Play / ⏸ Pause** | Watch live convergence |
| **Step ▶** | Walk through one step at a time in class |
| **Speed slider** | Slow down to explain each panel; max out to skip to steady state |
| **↺ Reset** | Fresh start with new random particles |
| **N (particles)** | Compare N=50 (noisy) vs N=500 (smooth) |
| **σ_obs (sensor noise)** | High noise → big blue ring, RMSE rises |
| **σ_q (process noise)** | High process noise → cloud explodes after PREDICT |
| **ω (angular speed)** | Faster target → harder to track |

---

## Key Concepts to Point Out

- **At step 1 (PREDICT):** all dots are the same size and colour — the filter has no new information yet.
- **At step 2 (UPDATE):** watch the colour shift from black → red → yellow → white near the observation ×. The orange diamond (weighted mean) is your best estimate.
- **At step 3 (RESAMPLE):** the cloud snaps to where the good particles were. No memory of the low-weight regions remains.
- **RMSE plot:** starts high (particles scattered everywhere), drops in the first ~10 steps as the filter locks on, then hovers near the blue dashed sensor-noise floor — that is the theoretical best you can do.

---

## Deploy to GitHub Pages

1. Fork or clone this repository.
2. Go to **Settings → Pages → Source: Deploy from a branch → main / root**.
3. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>`.

The entire application is a single self-contained `index.html` (Chart.js loaded from CDN). No build tools, no Node.js, no Python.

---

## Files

```
index.html   — the complete interactive dashboard (open this)
README.md    — this file
LICENSE      — MIT
```

---

## Built With

- [Chart.js 4.4](https://www.chartjs.org/) — RMSE time-series plot
- HTML5 Canvas API — particle rendering
- Vanilla JavaScript — particle filter logic

---

## Author

**Bulent Soykan** · [soykanb@gmail.com](mailto:soykanb@gmail.com)
University of Leeds — Agent-Based Modelling & Data Assimilation

---

## License

MIT — see [LICENSE](LICENSE).
