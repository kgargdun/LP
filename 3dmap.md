# 3D Smart Home Visualization – Leadership Principles Story

## Overview

This document captures an end-to-end STAR story based on building a 3D interaction layer for SmartThings Home Care, focusing on system design, experimentation, failure, and pivot.

---

## Situation

* SmartThings app had **low post-onboarding engagement (<25% active usage)**.
* Existing UX was a **flat dashboard** (floors → devices → toggle), optimized for quick actions but lacking engagement and exploration.
* Internal push to **experiment with new interaction models** to improve retention and differentiate from competitors.

---

## Task

* Own and deliver a **new interaction paradigm** to improve engagement.
* Responsibilities:

  * Design and build a **3D spatial representation** of the user’s home.
  * Integrate with existing SmartThings ecosystem (device/service plugins).
  * Validate impact through internal experimentation.

---

## Action

### 1. 3D Interaction System

* Built a 3D visualization layer using Angular + WebGL (Three.js).
* Enabled:

  * zoom, rotate, and navigation of home layout
  * direct interaction with devices via spatial interface

---

### 2. Map Construction Pipeline

* Designed a flexible pipeline to generate home layouts from multiple sources:

  * structured inputs (e.g., RVC)
  * manual user-defined layouts
  * image → AI → coordinate extraction

* Normalized inputs into:

  * a **common coordinate system**
  * a **scene graph abstraction**

* Constructed:

  * meshes for rooms and walls
  * device anchor points
  * mapping between devices and spatial nodes

---

### 3. Real-Time Synchronization

* Integrated with SmartThings device/service plugins via cloud APIs.

* Implemented **event-driven state synchronization**:

  * subscribed to device updates
  * reflected changes in real time in the 3D scene

* Supported bidirectional flow:

  * user action → API → device → event → UI update

---

### 4. Performance Optimization

* Encountered performance and thermal issues on devices.
* Optimizations:

  * reused meshes instead of recreating objects
  * applied dynamic recoloring
  * reduced object churn during updates
  * fixed memory leaks causing device heating

---

### 5. Insight Layer Extension

* Extended system to support **spatial analytics overlays**:

  * air quality
  * power consumption
* Enabled contextual visualization instead of raw metric display

---

## Result

### Internal Validation

* Evaluated via internal demos and surveys.
* Outcome:

  * no improvement in engagement
  * users found it slower and more complex than existing UI
  * increased cognitive load for simple actions

---

### Key Learnings

* Initial assumption was incorrect:

  * system optimized for **exploration**
  * users prioritized **speed and simplicity**
* Insight:

  * 3D visualization is more effective for **passive insights** than active control

---

### Outcome

* Repositioned solution:

  * from control interface → **analytics/insight layer**
* Selected for **commercialization on Tizen hub devices**

  * better suited for large-screen, passive interaction
* Planned future mobile rollout with revised interaction model

---

## Reflection

* Early internal validation enabled a **low-risk pivot** before production rollout.
* Reinforced importance of aligning system design with **actual user behavior**, not assumptions.
