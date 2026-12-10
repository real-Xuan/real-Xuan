# Xuan (Shawn) Zhao · 赵暄

**Radar Signal Processing · Differentiable & Physics-Informed AI · Research Software**

I'm a Ph.D. researcher developing differentiable electromagnetic solvers, physics-informed inversion methods, and uncertainty-aware reconstruction tools for ground-penetrating radar (GPR). I turn radar measurements into subsurface reconstructions and dielectric-property estimates, and build reliable software and ML diagnostics tooling around those workflows.

**Open to radar perception, algorithm research, and research engineering roles.** Available to start now; Ph.D. completion expected **June 2027**.

[Email me](mailto:zhao.xuan@ieee.org) · [Selected work](#selected-work) · [Publications](#selected-publications)

## Selected work

### TRiS-GPR — Physics-informed GPR imaging and 3D reconstruction platform

**Algorithm & architecture lead · April 2024 – November 2026**

Built a cross-platform Python desktop application (`PySide6` / `PyVista`) connecting multi-format radar import, 2D signal preprocessing, physics-informed variational inversion with Monte Carlo uncertainty estimation, 3D root-system reconstruction, and quantitative reporting.

<p align="center">
  <img src="assets/tris_3d.jpg" alt="TRiS-GPR 3D root reconstruction" width="80%">
</p>

[Explore TRiS-GPR](https://tris.realxuan.site)

### gprTorch — Differentiable GPR FDTD simulator and full-waveform inversion toolbox

**Author · 2026**

Built a pure-PyTorch 2D/3D Yee-FDTD electromagnetic simulator and 2D full-waveform inversion (FWI) research library running natively on CPU, CUDA, and Apple Silicon MPS with zero custom C++/CUDA compilation. Supports heterogeneous media, multi-pole Debye dispersion, PEC masks, and medium-adaptive CPML boundaries; quantitatively validated against `gprMax 3.1.7` (`< 0.1%` relative L2 waveform error, Pearson `r = 0.9999998`), with exact time-segment gradient checkpointing (~1.4–1.6 GiB peak RAM on 60-trace FWI benchmarks), multi-scale frequency continuation, projected box constraints, and 98 automated physics and gradient tests.

| Forward validation vs. `gprMax 3.1.7` (`Ez` rel. L2 = `0.070%`) | 60-trace 2D FWI subsurface air-void recovery (`1.56 GiB` peak RAM) |
| :---: | :---: |
| <img src="assets/gprtorch_bscan_compare.png" alt="gprTorch vs gprMax 3.1.7 B-scan validation" width="100%" height="240" style="object-fit: contain;"> | <img src="assets/gprtorch_fwi_void.png" alt="gprTorch 60-trace 2D FWI void recovery" width="100%" height="240" style="object-fit: contain;"> |

### DLPreflight — Preflight checks and runtime diagnostics for deep learning

**Author · 2026**

Built a non-invasive CLI, sidecar Python library, and native MCP server (`pip install dlpreflight`) that catches silent training failures before multi-hour GPU runs. Combines a zero-dependency standard-library core with lazy PyTorch/Vision/MCP extras for streaming `SHA-256` + 64-bit `dHash` split-leakage auditing, 1-batch overfit and gradient-flow smoke tests, binary-search max safe `batch_size` probing, LR range tests, and layer-level `NaN`/`Inf` watchdog hooks—guaranteeing zero state pollution (`preserve_state` restores weights, module modes, gradients, and RNG states).

![DLPreflight 30-second sabotage demo](assets/dlpreflight_demo.svg)

[Explore DLPreflight on GitHub (`real-Xuan/DLPreflights`)](https://github.com/real-Xuan/DLPreflights)

### Multisource sensing and validation

Conducted joint analysis and cross-validation across GPR data, LiDAR point clouds, vision-reconstructed point clouds, soil temperature/moisture and dielectric measurements, and spectrometer-based chlorophyll measurements. My responsibilities cover algorithm design, software implementation, and system architecture.

## Selected publications

| Research | Venue · Year |
| --- | --- |
| [Uncertainty-aware root reconstruction with physics-informed variational networks](https://doi.org/10.1109/TGRS.2026.3670339) | IEEE TGRS · 2026 |
| [GPR inversion with a prior physical velocity field](https://doi.org/10.1109/TGRS.2025.3553688) | IEEE TGRS · 2025 |
| [GPR-CUNet: spatio-temporal feature fusion for forward and inverse modeling](https://doi.org/10.1109/JSEN.2024.3522888) | IEEE Sensors Journal · 2025 |
| [Physics-guided permittivity reconstruction in root–soil environments](https://doi.org/10.1016/j.eswa.2026.134713) | Expert Systems with Applications · 2026 |
| [GPR deep-learning inversion for soil moisture assessment](https://doi.org/10.1016/j.measurement.2026.120594) | Measurement · 2026 |

## Education and teaching

- **Ph.D. in progress, Mechanical Engineering (Intelligent Detection Technology)** — Beijing Forestry University, 2023–present.
- **M.S., Electrical and Computer Engineering** — Binghamton University, State University of New York, 2017–2019.
- **Lecturer, Computer Science and Technology** — Yanching Institute of Technology, 2021–present, including during my doctoral studies. Teach AI and its Applications, and Linux and network server deployment. Recipient of an Outstanding Teacher Award.
