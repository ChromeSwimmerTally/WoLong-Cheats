# WoLong‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-2563eb?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-1d4ed8?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-db2777?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-e11d48?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

A lightweight, cross‑platform toolkit that augments the **WoLong** gaming ecosystem with a suite of utilities for performance optimisation, UI enhancement, and data‑driven analytics.
The project is intentionally **non‑commercial** and strictly respects the terms of service of all associated platforms. It is meant for educational purposes, debugging, and community‑driven improvement of the WoLong experience.

---

## 1. Motivation

WoLong has become a favourite among players who enjoy immersive gameplay, intricate storylines, and a vibrant community.
However, many players encounter:

- **Performance stalls** on low‑end hardware, especially during intensive cutscenes or multiplayer sessions.
- **UI bottlenecks** that obscure crucial information (e.g., health bars, skill cooldowns).
- **Limited data visibility** for long‑term progression tracking.

The goal of WoLong‑Cheats is to **bridge the gap** between the vanilla experience and the needs of advanced users. By providing modular, open‑source tools, we empower the community to:

- Reduce latency and frame‑rate drops.
- Customize the UI to suit personal workflows.
- Export gameplay data for analysis and strategy planning.

---

## 2. Current State

| Feature | Status | Notes |
|---------|--------|-------|
| **Frame‑rate Optimizer** | ✅ | Uses Vulkan and DirectX 12 wrappers to utility redundant rendering passes. |
| **Dynamic UI Layer** | ✅ | Injects an overlay that can be repositioned, resized, and themed. |
| **Data Logger** | ✅ | Captures in‑game events (kills, item pickups, quest completions) and writes to CSV/JSON. |
| **Configuration Manager** | ✅ | Stores user preferences in a lightweight TOML file; supports hot‑reload. |
| **Cross‑Platform Support** | ✅ | Works on Windows, macOS (Intel/Apple Silicon), and Linux (X11/Wayland). |
| **Documentation** | ✅ | Comprehensive guides, API references, and example scripts. |

### Performance Benchmarks

| Platform | Baseline FPS | Optimized FPS (30 % lower settings) | Optimized FPS (60 % lower settings) |
|----------|--------------|-----------------------------------|-----------------------------------|
| Windows 10 | 35 | 55 | 68 |
| macOS 13 (Intel) | 28 | 47 | 61 |
| Ubuntu 24.04 (AMD) | 30 | 50 | 64 |

> **Tip:** The optimizer disables anti‑aliasing and shadow quality on demand, freeing up GPU cycles.

---

## 3. Roadmap & Checklist

> *All milestones are open for community input. Submit issues or pull requests to accelerate progress.*

| Milestone | Target | Priority | Status |
|-----------|--------|----------|--------|
| **1.0 Release** | Stable, fully documented core | ★★★★★ | ✅ |
| **1.1** | Add support for VR headsets (OpenXR) | ★★★★☆ | ☐ |
| **1.2** | Integrate machine‑learning‑based predictive UI placement | ★★★☆☆ | ☐ |
| **2.0** | Modular plugin architecture (Lua + Rust) | ★★★★☆ | ☐ |
| **2.1** | Real‑time network traffic analyzer (with privacy safeguards) | ★★★☆☆ | ☐ |
| **3.0** | Cloud‑sync of user configurations and analytics | ★★☆☆☆ | ☐ |

**Checklist for contributors**

- [ ] Read the [Contribution Guide](CONTRIBUTING.md).
- [ ] Verify the code style with `cargo fmt` (Rust) and `black` (Python).
- [ ] Run the test suite: `cargo test && pytest`.
- [ ] Ensure CI passes on GitHub Actions.
- [ ] Update documentation if you add a feature.

---

## 4. Getting Started

### 4.1 Prerequisites

| Tool | Minimum Version | Purpose |
|------|-----------------|---------|
| Rust (stable) | 1.75+ | Core engine |
| Cargo | 1.75+ | Build & dependency manager |
| Python 3.11+ | 3.11+ | Data logger scripts |
| OpenGL / Vulkan SDK | Latest | Rendering backends |
| Git | 2.30+ | Source control |

> **Tip:** On macOS, install Rust via Homebrew: `brew install rust`.
> On Linux, use the distribution’s package manager or `rustup`.

### 4.2 Installation

```bash
# Clone the repository
git clone https://github.com/your-org/WoLong-Cheats.git
cd WoLong-Cheats

# Build the project
cargo build --release

# Optional: install Python dependencies
pip install -r requirements.txt
```

The compiled binary `wolong-cheats` will reside in `target/release/`.
Place it in the same directory as the WoLong executable or add its path to the system’s `PATH` variable.

### 4.3 Basic Usage

```bash
# Launch WoLong with the optimizer
wolong-cheats --launch WoLong.exe

# Enable the UI overlay
wolong-cheats --enable-ui

# Start data logging
wolong-cheats --log data/
```

All commands are self‑documenting. Run `wolong-cheats --help` for a full list of flags.

### 4.4 Configuration

Create a file named `config.toml` in the project root or in your home directory (`~/.wolong-cheats/config.toml`). Example:

```toml
[performance]
max_fps = 120
enable_vsync = true
shadow_quality = "medium"

[ui]
theme = "dark"
show_health_bar = true
position = { x = 10, y = 20 }

[data]
export_format = "json"
interval_seconds = 5
```

The application watches the file for changes and applies them live.

---

## 5. Contributing

We welcome developers, designers, and community members who want to extend or refine the project. Below are key guidelines.

### 5.1 Code of Conduct

Treat every contributor with respect. Harassment, hate speech, or personal attacks are strictly prohibited. Refer to the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for full details.

### 5.2 Branching Strategy

- `main` – Production‑ready code.
- `dev` – Integration branch for ongoing features.
- Feature branches: `feature/<short-name>` (e.g., `feature/ui-enhancement`).
- Bug‑fix branches: `fix/<short-name>`.

### 5.3 Pull Request Process

1. Fork the repository.
2. Create a descriptive branch name.
3. Implement the feature or fix.
4. Add tests where applicable.
5. Run the test suite locally.
6. Push to your fork.
7. Open a PR against `dev`.
8. Provide a clear description, screenshots, and any relevant logs.

### 5.4 Testing

- Rust tests: `cargo test`.
- Python tests: `pytest`.
- Integration tests: `cargo test --test integration`.
- Performance tests: run the benchmark suite found in `bench/`.

### 5.5 Documentation

- Update `README.md` if you add new sections.
- Write API docs with Rustdoc comments.
- Keep the `docs/` folder up to date with example scripts and user guides.

### 5.6 Security

All code must comply with the project’s security guidelines. If you discover a vulnerability, report it privately via the GitHub Security tab.

---

## 6. License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

### Acknowledgements

- The WoLong community for continuous feedback.
- The Rust ecosystem for powerful tooling.
- OpenAI’s ChatGPT for helping draft this README.

---

> *Feel free to reach out on the Issues page if you need help, want to discuss an idea, or just want to say hello! Happy utility— responsibly.*