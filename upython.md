# AI Framework Developer Experience Transformation (Python Runtime Integration)

---

## STAR Story

### **Situation**

* The AI framework required model logic (pre-processing, post-processing, orchestration) to be written in **C++**, while model developers across global teams primarily worked in Python.
* These teams focused on model accuracy and experimentation, and C++ integration was not aligned with their workflow.
* As a result:

  * Model developers depended on platform engineers for integration
  * Iteration cycles took **2 days to up to a week**
* This created a **system-wide bottleneck** across multiple device AI teams (AC, washer, refrigerator, etc.), slowing development velocity.

---

### **Task**

* Remove the dependency on platform teams and make the framework **self-serve for model developers**
* Enable:

  * Direct integration of model logic
  * Faster iteration cycles
* While ensuring:

  * Compatibility with constrained on-device systems
  * No impact on production performance

---

### **Action**

* Reframed the issue as a **developer experience bottleneck**, not just a tooling gap

* Evaluated multiple approaches:

  * improving C++ tooling
  * automated/GenAI-based conversion pipelines
    → rejected due to lack of control, poor standardization, and integration limitations

* Designed a **hybrid execution model**:

  * Introduced a lightweight Python scripting layer for development-time flexibility
  * Retained C++ as the core execution engine for performance-critical paths

* Embedded a Python runtime into the framework and built:

  * A **controlled API layer** exposing only required pipeline hooks
  * A **bidirectional bridge**:

    * C++ → Python (invoke model logic)
    * Python → C++ (call framework functions)

* Ensured compatibility and safety:

  * Validated operator support (~95%) based on real model usage
  * Ensured execution within **<100 ms constraints**
  * Managed runtime lifecycle and memory constraints

* Addressed tradeoffs:

  * Handled pushback around binary size increase
  * Positioned solution as a **development-time layer**, not production execution path

---

### **Result**

* Reduced iteration time from:

  * **~1 week → a few hours**

* Eliminated dependency on platform team for most workflows

* Adopted across:

  * **all new model development efforts**

* Impact:

  * significantly improved experimentation speed
  * allowed model developers to focus on core ML work

---

### **Key Insight**

* The problem was not language mismatch, but **workflow misalignment**
* By introducing a controlled scripting layer, the framework evolved into a **self-serve platform**

---

## Technical Implementation (Detailed)

### **1. Porting MicroPython Runtime**

* Integrated MicroPython source into existing **C++ build system**

  * Compiled as part of firmware (static integration)
  * Disabled unused modules to reduce footprint
* Configured runtime for constrained environment:

  * Limited heap allocation
  * Removed unsupported features (filesystem, networking if not needed)
* Initialized runtime during **device boot**

  * Created persistent interpreter instance
  * Allocated dedicated heap for Python
  * Ensured runtime lifecycle aligned with system lifecycle

---

### **2. Script Handling and Execution Model**

* Model developers write logic in Python:

  * preprocessing
  * postprocessing
  * orchestration

* Python code:

  * compiled to bytecode (MicroPython execution model)
  * loaded as modules within runtime

* Supported packaging approaches:

  * dynamic loading (development)
  * frozen modules / precompiled bytecode (optimized deployment)

---

### **3. C++ ↔ Python Integration Layer**

#### C++ → Python

* C++ pipeline invokes Python functions at runtime:

  * passes sensor/input data
  * triggers processing stages

#### Python → C++

* Exposed native C++ functions via custom module

* Python code can:

  * call framework APIs
  * trigger inference steps
  * interact with pipeline

* Designed minimal API surface:

  * ensures control
  * avoids misuse

---

### **4. Data and Control Flow**

* Device boot:

  * C++ framework initializes
  * Python runtime initialized

* Model registration:

  * Python modules loaded and mapped to pipeline hooks

* Runtime flow:

  * Sensor data enters C++ pipeline
  * C++ invokes Python preprocessing logic
  * Python may call back into C++ functions
  * Control returns to C++ for inference execution
  * Postprocessing executed via Python
  * Output returned to pipeline

---

### **5. Memory and Runtime Management**

* Dedicated Python heap managed separately from C++ memory

* Handled garbage collection:

  * ensured object references are visible to GC
  * avoided leaks across C++ ↔ Python boundary

* Optimizations:

  * reused runtime instance (no repeated initialization)
  * minimized object allocations during execution

---

### **6. Performance and Constraints**

* Defined constraint:

  * execution must stay within **<100 ms window** (sensor stream requirement)

* Validated:

  * Python execution latency acceptable for development workflows
  * ensured no blocking impact on pipeline

* Maintained separation:

  * Python for flexibility
  * C++ for performance-critical execution

---

### **7. Safety and Tradeoffs**

* Risks:

  * increased binary size
  * runtime overhead
  * debugging complexity (mixed runtime)

* Mitigations:

  * limited Python usage scope
  * controlled API exposure
  * retained C++ as production path

---

## Summary

* Converted framework from:

  * **platform-dependent workflow**
    → **self-serve developer platform**

* Achieved:

  * faster iteration
  * reduced friction
  * scalable developer experience across teams
