# Priority Inversion Causing Audio Playback Glitches — Debugging Story

---

## **STAR Story**

### **Situation**

* We received a **customer escalation from an OEM** building a **voice-enabled embedded device with a 7-inch UI** on Qualcomm’s media framework.
* The issue was:

  * **intermittent missing/partial audio playback**
  * occurred in **~3–4% of runs**
  * triggered under **UI-heavy interaction + concurrent audio usage**
* The system involved:

  * app-driven audio production
  * framework-managed realtime playback
* Due to the layered stack (app → framework → audio engine → hardware), the root cause was not immediately clear.

---

### **Task**

* Identify and resolve the cause of **intermittent playback glitches**:

  * ensure **realtime audio deadlines are always met**
  * make the framework **robust to application-side scheduling behavior**
* Do this despite:

  * low reproducibility
  * multiple possible failure points

---

### **Action**

#### **1. Narrowed down symptom origin**

* Confirmed issue:

  * **not deterministic**
  * occurred under **concurrent workloads**
* Verified:

  * data was being produced correctly
  * ruled out obvious buffer underflow from app side

---

#### **2. Investigated data and processing paths**

* Checked:

  * buffer fill rates
  * queue sizes
  * processing latency
* Observed:

  * data was available
  * but **not consumed in time**

👉 shifted focus from **data correctness → timing issue**

---

#### **3. Analyzed synchronization and blocking**

* Identified:

  * shared buffer/state protected by a lock
* Observed:

  * realtime thread occasionally **blocked on lock longer than expected**

👉 unexpected, since critical section was small

---

#### **4. Shifted to scheduling analysis (key turning point)**

* Noticed:

  * lock hold time should be short
  * but blocking duration was significantly longer

👉 insight:

> delay was not due to work, but due to **thread not getting CPU**

---

#### **5. Identified priority inversion scenario**

Thread model:

* **A (App writer thread, low priority)**
  → writes audio data, holds buffer lock

* **B (App UI thread, medium priority)**
  → handles UI events on 7-inch display

* **C (Framework realtime thread, high priority)**
  → consumes buffer, must meet strict deadlines

Failure:

* A acquires lock
* B preempts A
* C wakes for audio callback
* C blocks on lock
* B continues running
* A cannot release lock

👉 **realtime thread misses deadline → playback glitch**

---

#### **6. Explained why issue was hard to reproduce**

* Occurred only when:

  * UI activity + audio workload overlapped
  * specific timing alignment happened
* More visible on:

  * **single-core configurations**
* On dual-core:

  * reduced frequency
  * but still occurred due to shared lock contention

---

#### **7. Implemented fix (framework-level robustness)**

* Adjusted:

  * **thread priorities / scheduling policy**

* Ensured:

  * lock-holding thread (A) could **complete quickly**
  * realtime thread (C) would not be blocked excessively

* Also:

  * minimized critical section duration where possible

---

### **Result**

* Eliminated **audio glitches / missed playback**
* Improved system robustness under:

  * concurrent UI + audio workloads
* Reduced audio jitter/noise by **~15% under load**
* Strengthened framework to handle **real-world application behavior**, not just ideal usage

---

### **Key Insight**

> The issue was not heavy computation or incorrect data, but a scheduling problem where a low-priority thread holding a shared resource was prevented from progressing, blocking a realtime thread.

---

---

## **Technical Deep Dive**

### **1. System Model**

```text
App Writer Thread (A, low priority)
    → produces audio data
    → locks shared buffer

App UI Thread (B, medium priority)
    → handles UI events
    → scheduled frequently

Framework Realtime Thread (C, high priority)
    → consumes audio buffer
    → deadline-driven
```

---

### **2. Shared Resource**

* Lock on:

  * audio buffer queue
  * stream/session state

Accessed by:

* A (producer)
* C (consumer)

---

### **3. Failure Mechanism (Priority Inversion)**

```text
A takes lock
↓
B preempts A (lock still held)
↓
C wakes → tries lock → blocked
↓
B continues running
↓
A cannot run → lock not released
↓
C misses deadline → buffer underrun → glitch
```

---

### **4. Why playback is missed**

* Realtime thread (C) must deliver buffer periodically
* Lock delay → buffer not ready
* Hardware receives:

  * stale / empty buffer

👉 results in:

* audio drop
* partial playback
* click/pop

---

### **5. Single vs Dual Core Behavior**

* **Single-core:**

  * strict preemption
  * issue reproducible

* **Dual-core:**

  * threads may run in parallel
  * but:

    * shared lock still serializes access
  * issue becomes:

    * intermittent
    * timing-dependent

---

### **6. Why issue surfaced at customer**

* specific workload:

  * UI activity + audio playback
* timing-sensitive
* RTOS scheduling varies across deployments

---

### **7. Root Cause**

> Lack of priority-aware synchronization in presence of shared lock between producer and realtime consumer

---

### **8. Fix Strategy**

* ensured:

  * lock holder not starved
  * realtime path not blocked

* approaches:

  * priority tuning
  * reducing critical section
  * improving scheduling behavior

---

### **9. Key Takeaways**

* real-time systems must avoid:

  * blocking on shared locks
* multi-core does NOT eliminate:

  * synchronization bottlenecks
* framework must be resilient to:

  * unpredictable application scheduling

---

## **Summary**

* Diagnosed a **timing-dependent priority inversion issue**
* Bridged:

  * application behavior
  * framework scheduling
  * realtime constraints
* Delivered a **robust fix improving audio reliability under load**

---
