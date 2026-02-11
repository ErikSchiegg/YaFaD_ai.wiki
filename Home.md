# 🧠 Welcome to the YaFaD_ai Wiki

**YaFaD_ai** is a homeostatic, AI-driven data tiering middleware. It utilizes a PID controller and Rust-accelerated decay logic (Lambda) to autonomously migrate data masses across various temperature zones, constantly maintaining a perfect Golden Ratio (Phi) in its storage distribution.

---

## 🎯 The Vision: Homeostatic Data Tiering
Traditional storage systems usually move data based on rigid, static schedules (e.g., "move everything older than 30 days"). YaFaD_ai takes a different approach: it treats data as **biomass** within a living ecosystem. 

The system continuously strives for **harmony** (expressed by converging towards the Golden Ratio). An intelligent Cortex constantly calculates the flow rate (Lambda) between hot and cold storage tiers to keep the entire system in perfect equilibrium.

## 🛠️ Tech Stack & Architecture
YaFaD_ai combines the strengths of multiple ecosystems into a single, high-performance pipeline:
* **Go (Golang):** The backbone. Handles asynchronous routing, worker pools, and database transactions.
* **Rust (via FFI):** The Cortex. Executes the complex mathematical decay logic and PID controller calculations with maximum speed and memory safety.
* **PostgreSQL:** The robust persistence layer for the data tiers (`t0` through `t4` and `deep_archive`).
* **Prometheus & Grafana:** The nervous system for real-time observability.

---

## 📚 Wiki Navigation

* 🚀 **[Getting Started](Getting-Started)** - System requirements, Setup Wizard, and first launch.
* 🧠 **[Core Concepts](Core-Concepts)** - The tiering model, homeostasis, Lambda, and Phi calculation in detail.
* 🏗️ **[System Architecture](System-Architecture)** - How Go and Rust communicate via CGO/FFI.
* 📊 **[Monitoring & Observability](Monitoring)** - Grafana dashboards, metrics, and system pulse tracking.