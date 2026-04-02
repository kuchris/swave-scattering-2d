# 2D S-Wave Quantum Scattering Simulation

Solves the **time-dependent Schrödinger equation** (TDSE) in 2D using the **Split-Step Fourier (SSF)** method.

## Physics

$$i\hbar \frac{\partial \psi}{\partial t} = \left[ -\frac{\hbar^2}{2m}\nabla^2 + V(\mathbf{r}) \right] \psi$$

- A Gaussian wave packet is launched toward a radially symmetric potential at the origin
- The potential is circularly symmetric → S-wave scattering → isotropic outgoing wave
- Natural units: ℏ = m = 1

## Numerical Method (Split-Step Fourier)

1. **Half-step potential:** $\psi \leftarrow e^{-i V \Delta t/2}\,\psi$
2. **Full kinetic step in k-space:** $\tilde\psi \leftarrow e^{-i k^2 \Delta t/2}\,\tilde\psi$
3. **Half-step potential:** $\psi \leftarrow e^{-i V \Delta t/2}\,\psi$

Absorbing boundaries prevent reflections from the grid edges.

## Setup Visualization

### Initial State & Potential

![Setup](setup.png)

*Initial wave packet, scattering potential, and absorbing boundary layers.*

## Results

### Snapshot Grid — Time Evolution

![Snapshot Grid](snapshot_grid.png)

*Wave function evolution: incoming wave packet → collision → isotropic scattered wave.*

### Animation

![Scattering Animation](swave_scattering.gif)

*Full animation of the 2D S-wave scattering process.*

### Norm Conservation

![Norm Conservation](norm_conservation.png)

*Probability norm vs time — shows absorption at simulation boundaries.*

### Radial Analysis — S-Wave Isotropy

![Radial Analysis](radial_analysis.png)

*Radial profiles at various angles overlap, confirming isotropic S-wave scattering.*

## Quick Start

### Requirements

```
numpy
matplotlib
scipy
IPython
```

### Run

Open `swave_scattering_2d.ipynb` in Jupyter and run all cells, or:

```bash
jupyter notebook swave_scattering_2d.ipynb
```

## Configuration

All tunable parameters are in one place in the notebook:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `N` | 512 | Grid points per side (power of 2) |
| `L` | 20.0 | Half-domain size (grid spans [-L, L]) |
| `x0`, `y0` | -8.0, 0.0 | Initial wave packet position |
| `sigma` | 1.5 | Spatial width of packet |
| `k0x`, `k0y` | 5.0, 0.0 | Incident momentum |
| `POTENTIAL` | 'gaussian' | 'gaussian' / 'hard_disk' / 'ring' |
| `V0` | 25.0 | Potential height |
| `a` | 0.8 | Potential width / radius |
| `dt` | 0.004 | Time step |
| `n_steps` | 700 | Total propagation steps |
| `abs_width` | 3.0 | Absorbing boundary width |

## What to Explore

- **Change `k0x`**: Lower k → longer wavelength → more pronounced diffraction rings
- **Change `V0`**: Below-barrier vs above-barrier scattering look very different
- **Change `POTENTIAL`** to `'hard_disk'` or `'ring'`: Ring potential gives resonance trapping
- **Break symmetry**: Set `k0y = 1.0` — no longer pure S-wave, you'll see forward/backward asymmetry
- **Extend to Bogoliubov**: Replace V with nonlinear GPE term `g|ψ|²` for BEC physics

## Output Files

The notebook generates the following files:

| File | Description |
|------|-------------|
| `setup.png` | Initial state and potential visualization |
| `snapshot_grid.png` | Grid of time-evolution snapshots |
| `swave_scattering.gif` | Animated scattering simulation |
| `norm_conservation.png` | Probability norm conservation check |
| `radial_analysis.png` | Radial profile analysis for isotropy |