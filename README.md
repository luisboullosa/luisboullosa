# Luis Boullosa

**Research Software Engineer & Scientific Programmer**  
*Groningen, Netherlands* · [Website](https://luisboullosa.me/) · [LinkedIn](https://www.linkedin.com/in/luis-boullosa)

I build high-performance scientific software, simulation models, and reproducible data pipelines. My background combines computational biology, systems programming (`C++`, `Rust`, `CUDA`), and rigorous statistical data engineering (`R`, `Python`, `SAS`) across academic and regulated environments.

---

### Core Technical Focus

| Domain | Key Technologies | Methodologies & Standards |
| :--- | :--- | :--- |
| **Scientific & Native Systems** | C++20, Rust, CUDA, C# (.NET 8/WPF) | GPU acceleration, Laplacian pyramids, SIMD, profiling |
| **Computational Modeling** | Python, R, Dash, NumPy, PyTorch | Eco-evolutionary dynamics, GLMs, neural simulations |
| **Data Pipelines & Biostatistics** | R, Python, SAS (PROC SQL, Macros), SQL | Open-data harmonization, CDISC (SDTM/ADaM), validation |
| **Systems & Edge Infrastructure** | Linux, Docker Compose, Caddy, Bash | Low-power ARM homelabs, local MCP services, privacy-by-design |

---

### Featured Systems & Work

#### 🔬 [Evolution_of_Movement](https://github.com/luisboullosa/Evolution_of_Movement)
> **Neural network eco-evolutionary dynamics simulation**  
> `C++` · `Rust` · `CUDA` · `Python` · `Dash`
* High-performance spatial simulation modeling how environmental geometry and neural topologies drive the evolution of movement in digital organisms.
* Hand-tuned memory layouts and CUDA kernels for massive parallel agent evaluation, coupled with Python/Dash telemetry for phase-space visualization.

#### 📷 [FoStack](https://github.com/luisboullosa/FoStack)
> **GPU-accelerated Windows focus-stacking desktop app**  
> `C#` · `.NET 8 (WPF)` · `C++20` · `CUDA + NPP` · `llama.cpp`
* **Custom GPU Pipeline:** Merges 16-bit TIFF/DNG focus-bracketed macro and product photography stacks via a planar `float32` CUDA + NPP Laplacian-pyramid pipeline with weighted energy fusion, optional stack-order depth prior, and 16-bit WIC TIFF/JPG export.
* **Native Telemetry & Viewer:** Tracks per-stage execution timings and peak GPU VRAM allocations across a P/Invoke C ABI, paired with a side-by-side comparison viewer.
* **Local-First AI Review:** Integrates with `llama.cpp` server (default), Ollama, or any OpenAI-compatible `/v1` endpoint for automated frame curation and artifact evaluation.

<p align="center">
  <a href="https://github.com/luisboullosa/FoStack">
    <img src="https://raw.githubusercontent.com/luisboullosa/FoStack/main/docs/images/before-after.gif" alt="FoStack before and after focus stacking comparison" width="720" />
  </a>
</p>

#### 🎧 [audio32](https://github.com/luisboullosa/audio32)
> **Custom firmware turning an ESP32 board into a Bluetooth headphone receiver & wireless microphone**  
> `C++` · `ESP-IDF` · `Arduino` · `PlatformIO` · `Python`
* Turns a compact ESP32 audio board into a multi-mode device: switch with a button press between streaming Bluetooth audio to wired headphones, using it as a wireless microphone on Windows and Android, or local wired mic passthrough.
* Cleans up voice audio in real time directly on the microcontroller — removing Bluetooth radio buzz, background noise, and clipping — paired with Python desktop tools for live tuning and testing.

#### 📊 Open Data & Clinical Pipeline Engineering
> **Burden-of-disease modeling & regulatory-grade data infrastructure**  
> `R` · `SAS` · `Python` · `CDISC`
* **Public Health & Epidemiological Analytics:** Automated pipelines ingesting open statistics (CBS/morbidity data) to model burden-of-disease indicators (YLL/YLD/DALY) across demographic strata.
* **Biostatistics & Research:** Reproducible Generalized Linear Models (GLMs) and time-series modeling at UMCG examining trait distributions.
* **Regulated Clinical Systems:** Formal double-programming, verification toolsets, and automated metadata validation engines enforcing FDA and CDISC integrity standards across multi-phase trials.

---

### Collaboration & Opportunities

I am currently open to **Research Software Engineering (RSE)**, **Scientific Programming**, and **Academic/Clinical Data Engineering** roles:
* **Format:** Remote, hybrid, or local to Groningen / Northern Netherlands.
* **Scope:** 24–32 hours/week or predictable flexible arrangements.
* **Topics of interest:** Scientific simulation, high-performance computing, open-data tooling, computational biology, and local-first software.

Feel free to reach out via [LinkedIn](https://www.linkedin.com/in/luis-boullosa) or the contact form on [luisboullosa.me](https://luisboullosa.me/).
