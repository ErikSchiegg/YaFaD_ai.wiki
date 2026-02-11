# 🧠 Welcome to the YaFaD_ai Wiki

**YaFaD_ai** ist eine homeostatische, KI-gesteuerte Daten-Tiering-Middleware. Sie nutzt einen PID-Controller und eine Rust-beschleunigte Verfallslogik (Lambda), um Datenmassen autonom durch verschiedene Temperatur-Zonen zu migrieren und dabei einen perfekten Goldenen Schnitt (Phi) in der Speicherverteilung aufrechtzuerhalten.

---

## 🎯 The Vision: Homeostatic Data Tiering
Herkömmliche Speichersysteme verschieben Daten nach starren Zeitplänen (z.B. "alles älter als 30 Tage"). YaFaD_ai betrachtet Daten stattdessen als **Biomasse** in einem lebenden System. 

Das System strebt kontinuierlich nach **Harmonie** (ausgedrückt durch die Annäherung an den Goldenen Schnitt). Ein intelligenter Cortex berechnet permanent die Fließgeschwindigkeit (Lambda) zwischen den heißen und kalten Speicher-Tiers, um das System im perfekten Gleichgewicht zu halten.

## 🛠️ Tech Stack & Architecture
YaFaD_ai verbindet die Stärken verschiedener Ökosysteme zu einer hochperformanten Pipeline:
* **Go (Golang):** Das Rückgrat. Übernimmt das asynchrone Routing, die Worker-Pools und die Datenbank-Transaktionen.
* **Rust (via FFI):** Der Cortex. Führt die komplexe, mathematische Verfallslogik und die PID-Controller-Berechnungen mit maximaler Geschwindigkeit und Speichersicherheit durch.
* **PostgreSQL:** Die robuste Persistenzschicht für die Daten-Tiers (`t0` bis `t4` und `deep_archive`).
* **Prometheus & Grafana:** Das Nervensystem für Observability in Echtzeit.

---

## 📚 Wiki Navigation

* 🚀 **[Getting Started / Quickstart](Getting-Started)** - Systemvoraussetzungen, Setup Wizard und der erste Start.
* 🧠 **[Core Concepts](Core-Concepts)** - Das Tiering-Modell, Homeostasis, Lambda und die Phi-Berechnung im Detail.
* 🏗️ **[System Architecture](System-Architecture)** - Wie Go und Rust über CGO/FFI miteinander kommunizieren.
* 📊 **[Monitoring & Observability](Monitoring)** - Grafana-Dashboards, Metriken und das System-Puls-Tracking.
