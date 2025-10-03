# Hazard Hunter — Dyna-Q Grid Simulation

## Overview
This project implements **Hazard Hunter**, a reinforcement learning simulation that demonstrates **Dyna-Q** on a 10×10 grid world. The agent must navigate from start to goal while avoiding hazards and collecting coins. It highlights the difference between pure model-free Q-learning and Dyna-Q planning with a learned model.

---

## 350-Character Description
Hazard Hunter is a Dyna-Q reinforcement learning simulation on a 10×10 grid. The agent must reach the goal while avoiding hazards and collecting coins. Sliders adjust ε, α, γ, and planning steps, showing the contrast between model-free learning and planning with a learned model in real time.

---

## Gameplay
- The agent starts at the bottom-left corner and must reach the goal at the top-right.  
- Hazards (red tiles) cause large penalties, safe paths yield neutral rewards, and coins give bonus rewards.  
- Exploration vs exploitation is managed through ε-greedy action selection.  
- Agents can use **planning steps (n)** to simulate additional updates from a learned model.  

---

## Features
- Adjustable parameters:  
  - **ε (exploration rate)**  
  - **α (learning rate)**  
  - **γ (discount factor)**  
  - **Planning steps n** (number of simulated updates per step)  
- Speed control for steps per second.  
- Optional reward shaping: +1 for discovering new safe tiles.  
- Visualizations:  
  - Grid world with hazards, goal, coins, and start.  
  - Visit heatmap (where the agent explores).  
  - Risk heatmap from the model’s hazard estimates.  
- Real-time episode stats: success rate, average steps, and returns.  

---

## How to Run
1. Open `HazzardHuntGrid.html` in a modern web browser.  
2. Adjust parameters using sliders.  
3. Observe how model-free Q-learning vs Dyna-Q planning affects convergence speed.  
4. Toggle options to visualize hazard risks and safe tile discovery.  

---

## Educational Value
This simulation demonstrates:  
- How **Dyna-Q combines TD learning with planning**.  
- The trade-off between **exploration and exploitation**.  
- How reward shaping impacts learning efficiency.  
- Visualization of risk estimation and agent learning dynamics.  

---

## File
- `HazzardHuntGrid.html` → Full interactive Dyna-Q hazard hunting grid simulation.  
