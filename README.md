# btc-peres-liquidation-bias-coefficient
Measures how Bitcoin price action interacts with leveraged liquidation zones to detect market manipulation bias.

---

## Description
The **Peres BTC Liquidation Bias Coefficient (PBLBC)** quantifies the directional bias of Bitcoin price movements relative to the distribution of leveraged liquidation clusters.  

It measures how price action aligns or diverges from regions of high liquidation density — exposing **manipulation tendencies**, **liquidity sweeps**, and **contrarian market behavior**.

This repository provides tools and models for computing and visualizing the coefficient using live or historical BTC liquidation map data.

---

## Language and Environment
- **Language:** Java  
- **Tested Version:** Java 21 (OpenJDK 21 LTS)  
- **Dependencies:**  
  - `java.net.http` for API requests  
  - `org.json` (or Jackson) for JSON parsing  
  - Optional: `JFreeChart` or similar for data visualization  

---

## Core Idea
The **PBLBC** analyzes how often BTC price gravitates toward high liquidation zones (clusters of leveraged long/short positions).  
When the coefficient trends positive, it indicates **price manipulation bias** — i.e., markets moving *toward* liquidation pools.  
Negative values suggest **organic or contrarian flow** — markets *avoiding* heavily leveraged areas.

---

## Example Formula (Conceptual)
