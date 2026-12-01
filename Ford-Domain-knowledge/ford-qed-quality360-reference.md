# Automotive Quality & Telemetry Reference: Ford QED & Quality 360 Ecosystem

## 1. Executive Overview
* **Primary Platform:** Quality Early Detection (QED) Tool / Quality 360 Platform
* **Primary Users:** ~2,000 users (predominantly automotive & quality engineers)
* **Reporting Volume:** ~40,000 analytical reports generated per month
* **Core Mission:** Spot, detect, investigate, report, and track vehicle defects early in the product lifecycle to reduce warranty costs, prevent safety recalls, and improve **QNPS (Quality Net Promoter Score)**.
* **Key Stakeholders:**
  * **FCSD (Ford Customer Service Division):** After-sales service, dealer repair operations, and customer satisfaction.
  * **Safety Office:** Regulatory compliance, safety-critical DTC monitoring, and recall investigation.
  * **Engineering & Powertrain Teams:** Root-cause resolution across vehicle subsystems.

---

## 2. End-to-End Data Architecture

```text
[ Connected Vehicles ] ──(Every 5 min: DTCs + SQLite Sensor Files)──┐
[ Dealerships / FCSD ] ──(WSC Warranty Claims, CCC, Sales)──────────┼──► [ Hadoop HDFS Data Lake ]
[ Quality / ML Feeds ] ──(MWATS, CANARY, TADM, CDR, MILO)───────────┼──►          │
[ Testing Labs ]       ──(Dyno, Wind Tunnel, Track, Crash Lab)──────┤     (ETL / Data Pipeline)
[ VoC & Regulators ]   ──(Hotlines, Surveys, iPerceptions, EPA)─────┘             ▼
                                                                          [ MSSQL Data Warehouse ]
                                                                                  │
                                                                                  ▼
                                                                    [ QED / Quality 360 UI & Reports ]
                                                                      (2,000 Users | 40k Reports/Mo)

```
These terms describe **Ford’s enterprise Quality Early Detection (QED) and Quality 360 ecosystem**—a high-volume telemetry, warranty, engineering, and customer-feedback platform designed to catch vehicle defects early before they become massive recalls or severe customer satisfaction drops.

Here is how every piece connects, followed by a clean, structured reference document you can save directly to your engineering notes or GitHub/Obsidian vault.

---

## 1. How These Concepts Are Connected (The Big Picture)

Think of this system as an **Early Warning & Root-Cause Engine** connecting four layers:

1. **The Core Objective & Business Stakeholders:**
* **QED (Quality Early Detection Tool)** and the broader **Quality 360 Platform** serve roughly **2,000 mostly engineering users** generating **~40,000 reports/month**.
* Key organizational consumers include **FCSD (Ford Customer Service Division)**, the **Safety Office** (monitoring safety-critical DTCs/defects), and product engineering teams tracking **QNPS (Quality Net Promoter Score)**—how vehicle quality impacts customer loyalty.
* **Goal:** Spot, investigate, report, and track defects as early as possible in the vehicle lifecycle.


2. **Three Streams of Signal Ingestion (Before & After Sale):**
* **Pre-Production / Lab Testing:** Vehicles and subsystems are stressed in **Dynamometer Labs** (engine testing), **Wind Tunnels** (climatic/aerodynamics), **Race Tracks** (durability/fatigue), and **Crash Labs** (crash safety).
* **Real-Time Field Telemetry (Connected Vehicles):** Vehicles transmit **DTCs (Diagnostic Trouble Codes)** every **5 minutes**—scaling from **1 billion records/week toward 1 billion records/day**—alongside edge sensor payloads packaged in **SQLite binary database files** (`sqlite.org/fileformat.html`) for compact, structured, offline-resilient transmission.
* **Post-Sale Service, Quality & Voice of Customer (VoC):**
* **Warranty Claims (WSC - Warranty Sent Data):** ~40M records/week from dealerships.
* **Specialized Quality Feeds:** **MWATS** (root-cause analysis data), **CANARY** (powertrain issue detection), **TADM** (Transmission Anomaly Detection ML), **CDR** (Constraint Driven Resources), and **MILO** (internal Ford quality/field tracking system).
* **Customer & Regulatory Signals:** Customer hotline logs, Quality Surveys, **Voice of Customer** tools (such as **iPerceptions** used by The Henry Ford / ecosystem feedback), and regulatory feeds like the **EPA** (Environmental Protection Agency for emissions compliance).




3. **Data Platform & Ingestion Pipeline:**
* Raw high-velocity streams (DTCs, SQLite sensor blobs, warranty, lab, and survey feeds) land in a **Hadoop HDFS Data Lake**.
* ETL/ELT pipelines aggregate, normalize, and load curated relational tables into **MSSQL**, powering QED's analytical queries, anomaly detection, and the 40,000 monthly engineering reports.


4. **The Master Entity Model (Anchored on `VIN`):**
* Every signal joins back to a single **Vehicle (`VIN`)**, linking static build attributes (**Manufacturer**, **Model**, **Model Year**, **Market Segment**, **Dealer**, **Vehicle Function Groups [VFG]** like Interior/Exterior) with dynamic lifecycle events (**DTCs**, **Claims**, **Customer Concern Codes [CCC]**, **Surveys**, and **Sales**).


### Storage & Edge Serialization

* **Edge Transmission Format:** Vehicle sensor data is bundled and transmitted using the **SQLite file format** (`https://www.sqlite.org/fileformat.html`), enabling compact, self-contained, atomic relational payloads over cellular links.
* **Ingestion & Storage:** Raw telemetry and enterprise feeds land in a **Hadoop HDFS Data Lake**, then move via scheduled/streaming data pipelines into **MSSQL** for structured querying and reporting.

---

## 3. Data Scale & Volume Benchmarks

| Data Domain / Entity | Volume / Frequency | Notes |
| --- | --- | --- |
| **DTC (Diagnostic Trouble Codes)** | **1B records/week $\rightarrow$ 1B records/day** | Sent every **5 minutes** from connected vehicles |
| **CDR (Constraint Driven Resources)** | **~120 Million records** | Supply/build/resource constraint records |
| **Warranty Claims** | **~40 Million records/week** | Dealership repair & reimbursement records |
| **Sales Records** | **~40 Million records** | Vehicle retail/fleet ownership & dealer linkage |
| **QED Reports** | **~40,000 reports/month** | Generated by ~2,000 engineering users |

---

## 4. Core Domain Glossary & Acronyms

### Platforms, Divisions & Metrics

* **QED (Quality Early Detection):** Engineering analytics tool used to detect emerging field and lab defects early.
* **Quality 360 Platform:** Unified enterprise quality ecosystem consolidating telemetry, warranty, lab, and customer sentiment data.
* **FCSD (Ford Customer Service Division):** Division managing service engineering, parts, dealer technical support, and customer care.
* **QNPS (Quality Net Promoter Score):** Customer loyalty and satisfaction metric specifically tied to vehicle quality and defect-free ownership.
* **VoC (Voice of Customer):** Structured and unstructured customer feedback captured via surveys, hotlines, and digital feedback tools (e.g., **iPerceptions** used by The Henry Ford).
* **EPA (Environmental Protection Agency):** U.S. regulatory body governing vehicle emissions, fuel economy, and OBD/emissions defect reporting.

### Quality, Telemetry & ML Feeds

* **DTC (Diagnostic Trouble Code):** Standardized fault codes emitted by vehicle ECUs every 5 minutes when sensors or subsystems detect anomalies.
* **WSC (Warranty Sent Data):** Transmitted warranty claim datasets from dealerships.
* **MWATS:** Root-cause investigation and engineering issue-tracking data feed.
* **CANARY:** Early-warning analytics feed focused on **Powertrain** issues.
* **TADM (Transmission Anomaly Detection Machine Learning):** ML pipeline detecting anomalous transmission behavior before catastrophic failure.
* **CDR (Constraint Driven Resources):** Data tracking part/resource/production constraints affecting vehicle builds or repairs.
* **CCC (Customer Concern Code):** Standardized code categorizing the symptom reported by the customer at the dealership/hotline.
* **VFG (Vehicle Function Group):** Hierarchical classification of vehicle systems (e.g., Exterior, Interior, Powertrain, Chassis).
* **MILO:** Internal tracking/quality management dataset integrated into QED workflows.

### Physical & Lab Testing Sources

* **Dynamometer (Dyno) Labs:** Controlled engine and powertrain load/performance/emissions testing.
* **Wind Tunnel Labs:** Aerodynamic drag and extreme climatic/thermal testing.
* **Race Track Testing:** High-stress vehicle durability, handling, and component fatigue testing.
* **Crash Labs:** Controlled impact testing for passive/active safety validation.

---

## 5. Canonical Entity-Relationship Model (VIN-Centric)

In backend schemas, RAG indexes, and AI agent tools, **VIN** is the primary join key linking manufacturing metadata with field events:

* **Vehicle (`VIN` - Primary Key)**
* **Static / Build Attributes:**
* `Manufacturer` (e.g., Ford Motor Company)
* `Model` (e.g., Explorer)
* `Model Year` (e.g., 2021)
* `Market Segment` (e.g., Mid-size SUV, Commercial, Retail)
* `Dealer` (e.g., Suburban Dealer — selling/servicing dealership)
* `Vehicle Function Groups (VFG)` (e.g., Exterior, Interior)


* **Transactional & Event Streams (1-to-Many per VIN):**
* `Sales` (Purchase date, owner/fleet segment, delivery dealer)
* `DTCs` (5-minute connected vehicle fault codes + timestamps)
* `Sensor Payloads` (SQLite binary telemetry snapshots)
* `Claims (WSC)` (Repair date, failed part number, labor op code, CCC)
* `Surveys / VoC` (QNPS scores, customer verbatims, hotline tickets)





---

## 6. Engineering & AI Agent Design Takeaways

1. **High-Cardinality Time-Series Join:** Joining **1B/day DTC streams** against **40M/week Warranty Claims** requires pre-aggregated VIN rollups and indexed lookup keys (`VIN`, `Model_Year`, `VFG`, `DTC_Code`, `CCC`).
2. **Symptom-to-Root-Cause Mapping:** AI agents investigating quality spikes should correlate **Customer Concern Codes (CCC)** + **Surveys (QNPS)** $\rightarrow$ **DTCs / TADM / CANARY alerts** $\rightarrow$ **WSC Claims & MWATS root-cause records**.
3. **Edge-to-Cloud Parsing:** Any ingestion or diagnostic agent handling raw connected-vehicle uploads must support parsing **SQLite binary files** directly into structured relational/lake tables.
```
