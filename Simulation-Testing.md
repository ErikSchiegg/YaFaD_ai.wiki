# 🧪 Simulation Testing YaFaD_ai

To observe the homeostatic tiering engine and the Rust Cortex in action, YaFaD_ai includes a complete local simulation suite. This allows developers to generate artificial data pressure (biomass) and monitor how the PID controller negotiates the flow velocity (Lambda) to maintain the Golden Ratio (Phi).

Running the full simulation requires orchestrating four separate components in parallel.

---

## 🤝 The Startup Negotiation Procedure

Before the data flows, the core engine must establish the physical boundaries of its environment. When you start the core (`main.go`), the system initiates an interactive Setup Wizard. This is the **Resource Negotiation Phase**:

![alt](<img width="2199" height="718" alt="simulation_negociation" src="https://github.com/user-attachments/assets/e5bd2c15-11d1-480a-984a-c2612ac8c0b5" />)

1. **State Reset:** The system prompts `❓ Flush tables? [y/N]`. Typing `y` truncates all PostgreSQL tables (`t0` through `deep_archive`), ensuring a clean slate for the Grafana visualizer.
2. **Capacity Declaration:** The wizard requests the maximum storage capacities for your hot and warm tiers.
3. **Homeostatic Target Lock:** Based on the provided capacities, the Rust Cortex calculates the theoretical maximum biomass and establishes the baseline **Target Phi** (the perfect ratio it will strive to maintain). 
4. **Lambda Initialization:** The PID controller sets the initial flow velocity (Lambda) to prepare for incoming data pressure.

---
<img width="2199" height="718" alt="simulation_negociation" src="https://github.com/user-attachments/assets/ef3bfc5b-24b2-4ba9-afc0-5837c635b78e" />

## 🚀 Running the Simulation Suite

To simulate a real-world microservice architecture, you will need to open **four separate terminal windows** and start the components in the following order.

### Terminal 1: The Core Engine
This initializes the Rust Cortex, the PID controller, and the Setup Wizard. 
```bash
# Start the core router and complete the Negotiation Procedure
go run main.go
```

### Terminal 2: The Ingress Proxy
The proxy acts as the load balancer and entry point, routing incoming data streams securely into the ```t0``` (hot) tier.
```bash
# Start the API gateway / proxy layer
go run proxy.go
```

### Terminal 3: The Decay Worker
This is the background processor. It continuously polls the Cortex for the current Lambda value and physically migrates the biomass (database rows) from ```t0``` -> ```t1``` -> ```t2```, all the way down to the ```deep_archive```.
```bash
# Start the asynchronous migration engine
go run fractal_decay.go
```

### Terminal 4: The User Simulator
Finally, we apply pressure to the system. The simulator acts as thousands of concurrent users, hammering the proxy with data inserts to spike the biomass in ```t0```.
```bash
# Generate artificial load to trigger the homeostatic response
go run user_simulator.go
```

### 📊 Observing the Results
Once the User Simulator begins pumping data into ```t0```, the system's equilibrium will violently shift.

Switch to your Grafana Control Center. You will immediately see:

The Logs/sec spiking as the proxy handles the load.

The Biomass Tiers graph showing t0 rapidly filling (Red line), while the Decay Worker begins bleeding data into ```t1``` (Orange line) based on the Cortex's instructions.

The Phi Deviation graph reacting as the PID controller aggressively adjusts the flow rate to pull the chaotic system back into harmony.