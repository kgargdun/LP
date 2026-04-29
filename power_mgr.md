# Power-Aware On-Device Training — Leadership Story (Final)

---

## **STAR Story**

### **Situation**

* We introduced **on-device training** into our AI framework, initially rolled out on devices like ACs and stick cleaners at Samsung.
* Training is **long-running (10–30 mins), CPU-intensive**, and runs in the background.
* Early testing (especially on stick cleaners) showed:

  * **~3–4× higher battery drain** vs baseline
  * **~5–7°C temperature increase**
* Existing power manager:

  * handled **device-level states** (sleep, battery saver)
  * but had **no awareness of workload-specific cost**
* Additionally:

  * devices undergo **third-party certification** for power and thermal safety
  * these tests are **static**, while training is a **dynamic workload**
* This created two risks:

  * training could **fail certification** if unbounded
  * or **pass certification but degrade user experience post-deployment**
* There were **no prior guidelines**, and we needed to **roll out quickly**.

---

### **Task**

* Enable safe rollout of on-device training by:

  * keeping battery and thermal impact within safe bounds
  * ensuring compatibility with certification requirements
  * adapting to different devices (including older ones via updates)
* At the same time:

  * avoid over-engineering due to limited initial data
  * balance **personalization benefit vs power cost**
  * provide **user-visible feedback**

---

### **Action**

#### **1. Chose a lightweight guardrail approach**

* Since this was a new capability with limited data, I **did not build a full policy engine**
* Instead, designed a **lightweight, data-driven guardrail system**:

  * fast to implement
  * safe for rollout
  * extensible over time

---

#### **2. Built measurement and profiling pipeline**

* Instrumented training to capture per-session:

  * battery drop (start vs end)
  * duration
  * avg and peak temperature
  * execution context (charging / battery)

* Also collected **baseline (no training)** data for comparison

---

#### **3. Derived device-specific impact metrics**

* Computed:

  * drain rate per minute
  * relative impact (training vs baseline)

* Example (stick cleaner):

  * baseline: ~0.2%/min
  * training: ~0.7–0.8%/min
    → **~3–4× increase**

* Thermal:

  * ~+5–7°C rise

👉 Established that **impact varies per device**, so policy must be **per-device**

---

#### **4. Identified empirical breakpoints**

From observed data:

* R < ~1.5 → negligible

* R ~2–3 → noticeable

* R > ~3 → user-visible degradation

* Thermal:

  * > 5°C → noticeable heating

---

#### **5. Introduced data sufficiency gating**

* Applied policy only when:

  * sufficient sessions collected (~5–10)
  * multi-day coverage (~3–5 days)
  * baseline available

* Otherwise:

  * used **conservative fallback**
  * restricted training to charging / idle

---

#### **6. Designed per-device guardrail policy**

* Aggregated data over ~1 week

* Bucketed devices into tiers:

  * safe, moderate, high, severe

* Mapped tiers to constraints:

  * when training runs (charging / idle)
  * how frequently
  * whether to disable

---

#### **7. Ensured certification-safe behavior**

* Used guardrails to **bound training impact before certification**
* Ensured:

  * predictable power profile during testing
  * no unexpected spikes

👉 This reduced risk of both:

* false positives (blocking rollout)
* false negatives (passing but degrading later)

---

#### **8. Handled updates on older devices**

* For devices receiving training via updates:

  * profiled post-update behavior
  * applied stricter policies if needed

* Example:

  * newer devices → moderate restrictions
  * older devices → restricted or disabled

---

#### **9. Runtime execution (stable, minimal control)**

* No aggressive real-time throttling
* Training controller:

  * checks policy before session start
  * only stops at **safe checkpoints** on critical conditions

---

#### **10. User feedback via power manager**

* Integrated with existing power manager hooks

* Surfaced states:

  * training delayed
  * training restricted
  * training disabled

* Communicated tradeoff:

  * **personalization vs battery usage**

---

#### **11. Cross-team alignment**

* Presented:

  * empirical data
  * observed breakpoints
  * guardrail strategy

* Aligned with product teams before rollout

---

### **Result**

* Enabled **safe rollout of on-device training** on initial devices

* Prevented:

  * excessive battery drain
  * thermal issues
  * certification risks

* Built a **practical, scalable guardrail system**:

  * per-device adaptive
  * reusable across devices
  * safe for updates on older devices

* Balanced:

  * personalization benefits
  * system constraints
  * user experience

---

### **Key Insight**

> Instead of over-engineering upfront, we built a **lightweight guardrail system** that bridged static certification constraints and dynamic real-world behavior, and evolved based on actual device data.

---

---

## **Technical Deep Dive**

### **1. System Architecture**

* Power Manager → raw signals (battery, charging, thermal)
* Guardrail Policy Layer → decision logic
* Training Controller → execution

---

### **2. Data Collection**

* Sampled every ~1–5 minutes:

  * battery %
  * charging state
  * temperature

* Per training session:

  * start/end battery
  * duration
  * avg / peak temp

---

### **3. Baseline Construction**

* Identified idle (no training) windows
* Computed:

  * baseline drain (~0.2%/min for stick cleaner)
  * baseline temperature

---

### **4. Metric Computation**

* Drain rate = battery drop / duration
* Relative impact (R) = training drain / baseline drain
* Thermal delta (T) = training temp – baseline temp

---

### **5. Data Sufficiency Gate**

* Require:

  * ≥5–10 sessions
  * ≥3–5 days coverage
  * baseline available

* Else:

  * fallback policy (charging / idle only)

---

### **6. Aggregation**

* Sliding window (~5–7 days)
* Weighted averages (recent data prioritized)

---

### **7. Policy Derivation (example: stick cleaner)**

* Observed:

  * R ≈ 3–4
  * T ≈ +5–7°C

→ classified as **high impact**

---

### **8. Policy Representation**

Per device:

* allow_training
* allowed_modes (charging / idle / always)
* max_session_duration
* max_sessions_per_day

---

### **9. Runtime Enforcement**

* Before session:

  * check policy + device state

* During:

  * no continuous control
  * only critical stop conditions

---

### **10. Checkpoint Handling**

* Safe pause between batches
* rollback if interrupted mid-epoch

---

### **11. Certification Alignment**

* Guardrails ensure:

  * bounded power profile during testing
  * consistency across runs

* Complements static third-party validation with:

  * dynamic post-deployment control

---

### **12. Key Design Decisions**

* Lightweight guardrails over full policy engine
* Per-device adaptation
* Data sufficiency gating
* No real-time control (stability)

---

## **Summary**

* Converted training from:

  * uncontrolled background compute
    → **bounded, adaptive workload**

* Delivered:

  * safe rollout
  * certification-aligned behavior
  * scalable system across devices

---
