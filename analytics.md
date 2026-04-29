# SAL (Samsung Analytics Logging) — Flash-Aware Analytics Pipeline

---

## **STAR Story**

### **Situation**

* While building SAL for a **7-inch UI IoT appliance**, we needed to log user interactions and feature usage.
* Multiple stakeholders involved:

  * **Analytics / KPI team** → wanted **high-fidelity, reliable logging (minimal loss)**
  * **Product team** → wanted **insights for feature decisions**
  * **Framework team (me)** → responsible for **system performance and device health**
* Initial discussions leaned toward:

  * frequent logging
  * persistence to flash-backed filesystem

---

### **Task**

* Design an analytics pipeline that:

  * provides **useful data to analytics team**
  * **does not degrade device performance or longevity**
* Resolve tradeoffs between:

  * **data reliability vs device health**
  * **analytics completeness vs system constraints**

---

### **Action**

#### **1. Identified system-level risk**

* Instrumented SAL pipeline:

  * measured **events/day (~100–300)**
  * observed **small batch sizes (~10–20 events)**
  * resulting in **~20–100 disk writes/day**
* Recognized:

  * flash has **limited write cycles (few thousand per block)**
  * small frequent writes cause **write amplification (5–10×)**

👉 Insight:

> Even moderate analytics can create inefficient write patterns that contribute to long-term flash wear.

---

#### **2. Expanded scope beyond analytics**

* Highlighted that:

  * analytics is **not the only disk writer**
  * system already has:

    * system logs
    * config/state writes
    * OTA updates

👉 Argument:

> analytics adds continuous write pressure on top of existing system load.

---

#### **3. Pushed back on disk-first design (Have Backbone)**

* Raised concern:

  * frequent persistence could **impact device longevity**
* Counter-arguments from stakeholders:

  * **Analytics team:**

    * “We need reliable data, in-memory risks loss”
  * **Product team:**

    * “These are high-end devices, longevity may not be critical”
  * **Infra concern:**

    * “Fallback like edge device (Family Hub) not available everywhere”

---

#### **4. Proposed alternative architecture (Be Frugal + Customer Obsession)**

Instead of rejecting requirements, designed:

### **Memory-first pipeline**

* large in-memory buffer (**~10× increase**)
* eliminates disk writes in steady state

---

### **Smart batching + triggers**

* event-based:

  * end of wash cycle
  * end of cleaning
* lifecycle:

  * boot / idle

---

### **Edge offloading (when available)**

* offload logs to **Family Hub (Android-based device)**
* FHUB handles:

  * storage
  * upload

---

### **Policy-driven uploads**

* server-configurable policy (~15 days validity)

---

#### **5. Addressed tradeoffs explicitly**

Accepted:

* **controlled data loss risk** (on crash)

Mitigations:

* event-based flush
* periodic upload
* lifecycle triggers

---

#### **6. Drove alignment**

* Framed decision as:

  * analytics = **non-critical data**
  * device health = **long-term customer impact**
* Aligned with product:

  * prioritize **reliability + longevity over perfect logging**

---

### **Result**

* Achieved:

  * **near-zero disk writes in steady state**
  * reduced overall system write pressure
* Built:

  * scalable, policy-driven analytics pipeline
* Established:

  * framework that balances:

    * analytics needs
    * hardware constraints

---

### **Key Insight**

> The problem was not data volume, but inefficient write patterns — small frequent writes that are costly for flash-backed storage.

---

### **One-line summary**

> I redesigned the analytics pipeline to eliminate steady-state disk writes by using memory-first buffering, smart triggers, and edge offloading, balancing data reliability with long-term device health.

---

---

## **Technical Deep Dive**

### **1. Original Risk Model**

```text
Event (~150B)
  ↓
Batch (~10–20 events)
  ↓
Append → flash file
  ↓
Repeat frequently
```

* ~100–300 events/day
* → ~20–100 writes/day
* small append pattern

---

### **2. Flash Constraints**

* limited write cycles:

  * ~3K–10K per block
* write amplification:

  * ~5–10× for small writes
* wear leveling:

  * distributes writes
  * does NOT reduce total writes

---

### **3. Problem**

* small frequent writes
* append-heavy workload
* cumulative system writes

👉 leads to:

* inefficient flash usage
* long-term wear risk

---

### **4. Redesigned Pipeline**

```text
UI Event
  ↓
SAL Client (compact encoding)
  ↓
SAL Service
  ├── Large in-memory buffer
  ├── Policy engine
  ├── Upload manager
  └── Edge offload manager

        ↓

    ├── Direct upload
    ├── Edge offload (FHUB)
    └── Disk (fallback only)
```

---

### **5. Key Design Decisions**

#### **Memory-first buffering**

* increased buffer size ~10×
* reduces write frequency

---

#### **Disk elimination**

* disk not used in steady state
* fallback only

---

#### **Event-driven flushing**

* semantic triggers (cycle completion)
* lifecycle triggers

---

#### **Edge offloading**

* shifts persistence to FHUB
* reduces device load

---

### **6. Tradeoffs**

| Aspect                 | Decision                     |
| ---------------------- | ---------------------------- |
| Data durability        | Reduced (accepted loss risk) |
| Device longevity       | Improved                     |
| Analytics completeness | Slightly reduced             |
| System efficiency      | Improved                     |

---

### **7. Why this design works**

* avoids inefficient flash patterns
* reduces cumulative system writes
* aligns with:

  * embedded constraints
  * long device lifetimes

---

### **8. Final Technical Position**

> Flash lifetime depends on total write volume and pattern. Eliminating frequent small writes is more effective than optimizing them.

---

## **Summary**

* Identified inefficiency in logging pattern
* backed argument with measured write frequency
* balanced stakeholder requirements
* delivered a system-level solution

---
