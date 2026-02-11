# 📊 How to Integrate Grafana

YaFaD_ai provides a "Dashboard as Code" experience. Instead of building monitoring panels from scratch, you can import our official, pre-configured dashboard to instantly visualize the homeostatic tiering engine in action.

## 🛑 Prerequisites
Before setting up Grafana, ensure that your observability pipeline is active:
1. **YaFaD_ai is running** and exposing metrics at `http://localhost:2112/metrics`.
2. **Prometheus is running** and configured to scrape the YaFaD_ai endpoint.
3. **Grafana is installed** and accessible (usually via `http://localhost:3000`).

---

## 🔗 Step 1: Add Prometheus as a Data Source
Grafana needs to know where your metrics are stored. If you haven't connected Prometheus yet:

1. Open Grafana and navigate to **Connections** -> **Data sources** in the left sidebar.
2. Click the **+ Add new data source** button and select **Prometheus**.
3. In the **Prometheus server URL** field, enter the address of your Prometheus instance (e.g., `http://localhost:9090`).
4. Scroll to the bottom and click **Save & test**. You must receive a green "Data source is working" notification.

---

## 📥 Step 2: Import the YaFaD_ai Control Center
We have mapped the optimal layout—including the thermal color palette for the storage tiers—into a single JSON file.

1. Locate the officially exported dashboard file in this repository: `grafana/grafana.json`.
2. In Grafana, click the **+** (Create) icon in the top navigation bar and select **Import dashboard**.
3. You have two options to import the layout:
   * **File Upload:** Click "Upload dashboard JSON file" and select the downloaded `grafana.json`.
   * **Raw JSON:** Open `grafana.json` in a text editor, copy the raw JSON code, and paste it into the "Import via panel json" text box, then click **Load**.
4. In the final import screen, Grafana will ask you to map the required data source. Select the **Prometheus** connection you created in Step 1 from the dropdown menu.
5. Click **Import**.

---

## 🕹️ Understanding the Telemetry
Once imported, your dashboard will immediately populate with live data. The Control Center is divided into three critical panels:

* **YaFaD_ai Biomass Tiers (T0-T4 & Deep Archive):** Visualizes the physical migration of data. You can watch hot data (T0 / Red) cool down as it cascades through the tiers, eventually resting in the Deep Archive (Amber).
* **Phi Diff / Lambda:** The intelligence of the system. Watch the Phi Deviation curve drop towards zero as the Rust Cortex autonomously adjusts the flow velocity (Lambda) to achieve perfect structural harmony.
* **Logs/sec (System Pulse):** A `rate()` calculation tracking the throughput and activity of the Go routing engine and worker pools.