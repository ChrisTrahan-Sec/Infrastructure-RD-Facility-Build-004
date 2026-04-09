# Infrastructure R&D Facility: Build-004 (Node Alpha)

## 1. Project Overview
**Node Alpha** represents a high-precision, structural modification of a **Belden 45U Industrial Server Cabinet**. This facility is engineered to serve as a hardened, 10GbE-ready R&D environment for the development and training of Autonomous Industrial Systems and AI Humanoid Welding Platforms.

## 2. Rack Inventory & Status

| Location (U) | Device | Purpose | Status & Notes |
| :--- | :--- | :--- | :--- |
| **U-1** | Custom-Built Server (Repurposed Gaming PC) | Primary NAS & Docker Host | **ACTIVE.** Running Ubuntu Server. Headless control established via SSH bridge from Windows workstation. Storage pool configured by combining 4x HDDs. Docker installation and network configuration are in progress via CLI. |
| **U-24** | Cisco Catalyst 3750-X Series Switch | Core Network Backbone (L3) | **TROUBLESHOOTING.** See "Known Issues" section below. |

## 3. Known Issues & Troubleshooting Log
*   **Device:** Cisco Catalyst 3750-X
*   **Issue:** The switch is experiencing continuous, intermittent power cycling.
*   **Hypothesis:** Potential failure in the power supply unit (PSU), the internal board component, or a faulty SFP module on the 1G 4-port network module.
*   **Action Plan:**
    1.  Monitor power draw and stability.
    2.  Test with an alternative, known-good PSU.
    3.  Replace the 1G 4-port module with an upgraded 10G module as the likely suspect.
    4.  Perform component-level inspection if PSU swap and module replacement are unsuccessful.

## 4. Advanced Structural Fabrication & Integration
To facilitate deployment within a residential-integrated lab environment, the 45U chassis underwent a comprehensive industrial re-engineering process:

*   **Precision Sectioning:** Disassembled the 45U chassis into three primary sections (Left, Right, and Base).
*   **Geometric Integrity:** Cuts were executed strategically away from corner datum points to preserve factory-square measurements and structural trueness.
*   **Re-Fabrication:** Executed a high-precision fit-up and restoration within the final lab space.
*   **Welding Specifications (Nuclear-Grade):**
    *   **TIG/MIG Hybrid Methodology:** Applied specialized TIG for high-precision control on critical seams and MIG for structural reinforcement.
    *   **HAZ Management:** Managed the Heat Affected Zone (HAZ) during the TIG process to ensure zero-tolerance rail parallelism (verified to EIA-310-E standards).

## 5. Project Roadmap (Phase-Gate Deployment)

| Phase | Milestone | Status |
| :--- | :--- | :--- |
| **Phase I** | Structural Weld & Rack Restoration | **COMPLETED** |
| **Phase II** | 20A Dedicated Circuit Installation (Eaton/Cisco Isolated) | **IN-PROGRESS** |
| **Phase III** | **Node Alpha Software Configuration** | **IN-PROGRESS** |
|  | - Ubuntu Server OS Installation | **COMPLETED** |
|  | - SSH Bridge for Headless Control | **COMPLETED** |
|  | - Storage Pool Configuration | **COMPLETED** |
|  | - Docker Environment Setup & Networking | **IN-PROGRESS** |
| **Phase IV** | Migration of Build-001/002 Multi-Node Headless Clusters | **PENDING** |
| **Phase V** | Rack-Mount LiFePO4 UPS Integration (1.2kW Pure Sine) | **PLANNED** |

---

### **Technical Fabrication Proof: XHM-Series Structural Cut Plan**
![Cabinet Cut Plan](./media/cut-plan-schematic.png)
