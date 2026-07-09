<div align="center">

# 🚦 VehiCloud

**A Decentralized Vehicle-to-Vehicle (V2V) Data Network**

*Cars share road data directly with each other — faster, safer, rewarded.*

[![Status](https://img.shields.io/badge/Status-Research%20%2F%20In%20Progress-yellow)](#-current-status)
[![Type](https://img.shields.io/badge/Type-Research%20%26%20Venture%20Project-blue)](#-overview)
[![Focus](https://img.shields.io/badge/Focus-V2V%20Networking-teal)](#-the-solution)
[![Java](https://img.shields.io/badge/Java-11%2B-orange?logo=openjdk)](https://www.oracle.com/java/)
[![C++](https://img.shields.io/badge/C%2B%2B-Prototype-blue?logo=cplusplus)](https://isocpp.org/)

</div>

---

## 📌 Overview

**VehiCloud** is a research and venture-development project exploring a decentralized alternative to how autonomous and connected vehicles currently share safety-critical data. Instead of routing hazard alerts and road condition data through a central server, VehiCloud proposes a peer-to-peer (V2V) network where vehicles communicate directly — reducing latency, eliminating single points of failure, and rewarding drivers for contributing data through a token incentive system (**V-TAO**).

This repository contains the research, findings, and early technical prototyping behind the project.

## 🧩 The Problem

Self-driving and connected cars currently depend on centralized servers to relay hazard and road-condition data between vehicles. This introduces:

- **Server lag** — round-trip latency (~200ms in centralized models) too slow to react to fast-developing hazards
- **Single point of failure** — if the central server goes down, the whole safety layer goes with it
- **Privacy risk** — vehicle data is routed through and stored on third-party infrastructure
- **No incentive** — drivers have no reason to share data that benefits the broader network

## 💡 The Solution

VehiCloud replaces the centralized model with direct **V2V (vehicle-to-vehicle) communication**:

1. **Car detects hazard** — sudden braking, road hazard, etc.
2. **Shares with nearby cars** — direct peer-to-peer broadcast, no server round-trip
3. **Network validates data** — reputation/consensus mechanisms confirm the alert is legitimate
4. **Driver earns V-TAO** — token rewards for contributing verified data

In early modeling, direct V2V alerts cut warning latency from **~200ms (centralized)** down to **~11ms (peer-to-peer)** — the difference between a car being warned in time to safely react versus not.

## 🔬 Research & Customer Discovery

To validate the problem and demand, we conducted discovery interviews with real drivers:

| Finding | Result |
|---|---|
| Drivers unaware their car relies on a remote server | **9 of 11** |
| Willing to pay more for a V2V-based system | **7 of 11** |
| Rated purchase probability Medium-High or higher | **64%** |

Selected feedback:
- Drivers expressed that direct vehicle-to-vehicle communication felt more logical and trustworthy than routing safety data through a central server.
- Several interviewees, across different age groups and vehicle types, indicated they would pay a premium for a system that removed this single point of failure.

Full interview notes and discovery data are in [`docs/`](./docs).

## 💰 Business Model (Summary)

**Revenue streams:**
1. **B2B Embedded Protocol Licensing** (primary) — EV manufacturers pay to embed VehiCloud directly into vehicles
2. **Token Transaction Fees** — small fee on every V-TAO redemption
3. **API Access** — per-vehicle/per-call pricing for fleet operators

**Market sizing:**
| | Size | Description |
|---|---|---|
| TAM | $285B | Global connected car market (2024) |
| SAM | $48B | EV data sharing & V2V communication market |
| SOM | $8M | Realistic 5-year revenue target, North America fleets |

Full business model canvas and financial projections are available in [`docs/`](./docs).

## 🏗️ Repository Structure

```
VehiCloud/
├── docs/                          # Research materials, pitch deck, discovery data
│   └── VehiCloud-Slide-Deck.pdf
├── prototype/                     # Early/experimental code exploring the V2V concept
└── README.md
```

## ⚠️ Current Status

This project is in an **active research and prototyping phase**. The code in [`prototype/`](./prototype) — written in **Java and C++** — is early-stage and exploratory, used to test core V2V communication and latency concepts. It is being iterated on based on faculty feedback and is not a finished implementation. The core validated components so far are the **problem research, customer discovery, and business model**; the technical V2V protocol is the current focus of ongoing development.

## 👥 Team

| Name | Role |
|---|---|
| **Sadia Sultana** | CEO |
| **Puya Ghazizadeh, Ph.D.** | Faculty Lead — Professor at St. John's University, research direction & academic oversight |
| **Joseph Anthony Salvador** | CTO |

## 📄 License

Educational / research project.

