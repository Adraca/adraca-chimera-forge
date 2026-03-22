# 🦅 Adraca Chimera Forge
> **Spatially-Aware AI Prompt Orchestration Layer.**

Chimera Forge is a specialized framework designed to bridge the gap between physical sensor data (LiDAR/Spatial Scans) and Large Language Model (LLM) reasoning. It enables the creation of "Spatially Aware" agents that can perceive and reason about their physical environment in real-time.

## 🚀 Key Innovations
- **Sensor-to-Prompt Fusing:** Automatically injects processed LiDAR point-cloud descriptions into LLM context windows.
- **Dynamic API Deployment:** Uses the Google AI Studio workflow to turn experimental prompts into production-ready endpoints instantly.
- **Fleet Integration:** Designed to run on the Oracle Fleet to provide situational awareness for autonomous vessels.

## 🛠️ Usage
- Define a `{spatial_context}` parameter in your prompt templates.
- Pipe in real-time environment data from your LiDAR scanner.
- The Forge will generate a grounded, contextually accurate response based on the literal surroundings.

---
*Created by Abhishek Khaparde | Adraca Ecosystem*
