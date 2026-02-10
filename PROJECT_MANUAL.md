# Perfect Circle V2: The Epistemic Engineering Manual

> *"We do not build products to see if they work. We verify hypotheses scientifically, and only if they resist falsification, we industrialize them."*

---

## 1. Introduction & Philosophy

**Perfect Circle** is not a standard software development process. It is an **Epistemic Governance Engine** designed for high-stakes engineering environments where failure is expensive and "hope" is not a strategy.

Traditional Agile/Scrum methodologies often devolve into "Feature Factories"—churning out code without rigorous validation of the underlying value hypothesis. Perfect Circle inverts this model. It prioritizes the **Discovery of Truth** over the **Production of Code**.

### The Core Mandate
1.  **Truth > Optimization**: A verified failure is more valuable than an optimized feature nobody wants.
2.  **Epistemic Integrity**: Every phase must produce a specific type of truth (Business, Scientific, Engineering, Systemic).
3.  **Two-Speed execution**:
    *   **LIGHT MODE (Discovery)**: Cheap, fast, ruthless. Goal: Falsify the idea.
    *   **FULL MODE (Execution)**: Rigorous, scalable, safe. Goal: Industrialize the validated truth.

---

## 2. The Objective

The primary objective of this system is to **eliminate "Wishful Thinking"** and replace it with **Certified Residual Risk**.

In many organizations, projects survive because "we've already spent so much time on it" (Sunk Cost Fallacy). In Perfect Circle, projects survive only if they pass strict, empirical gates.

*   **For the CEO**: It provides a guarantee that capital is only deployed on rigorous, data-backed initiatives.
*   **For Engineering**: It prevents burnout on useless features and ensures that when we build, we build for scale.
*   **For Product**: It forces intellectual honesty and precise definition of value claims.

---

## 3. System Architecture

The workflow is architected around four "Layers of Truth", with rigorous gates controlling both vertical promotion (Light → Full) and final release.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                              STRATEGIC LAYER                                 │
│                        (Truth: Business Intention)                           │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │
                                       ▼
                          ╔══════════════════════════╗
                          ║         FASE 0           ║
                          ║       CEO INPUT          ║
                          ║  Intenzione · Vincoli    ║
                          ║  Budget · Rischio        ║
                          ╚════════════╤═════════════╝
                                       │
                                       │ (CEO ESCE DAL CICLO OPERATIVO)
                                       ▼
┌──────────────────────────────────────┴───────────────────────────────────────┐
│                              DISCOVERY LAYER                                 │
│                         (Truth: Scientific Validity)                         │
└──────────────────────────────────────┬───────────────────────────────────────┘
     ┌─────────────────────────<───────┼─────────────────────────────────┐
     │                                 │                                 │
     │                    ┌────────────▼─────────────┐                   │
     │                    │         FASE 1           │                   │
     │                    │  PM · VALUE HYPOTHESIS   │                   │
     │                    │  PRD Falsificabile       │                   │
     │                    └────────────┬─────────────┘                   │
     │                                 │                                 │
     │                                 ▼                                 │
     │                    ┌────────────┴─────────────┐                   │
     │                    │         FASE 2           │                   │
     │                    │  SCIENTISTS (RS + AS)    │                   │
     │                    │  Signal · Confidence     │                   │
     │                    └────────────┬─────────────┘                   │
     │                                 │                                 │
     │                                 ▼                                 │
     │              ╔══════════════════╧══════════════════╗              │
     │              ║        VP LIGHT GATEKEEPER          ║              │
     │              ║        Epistemic Decision           ║              │
     │              ╚════════╤═════════╤═════════╤════════╝              │
     │                       │         │         │                       │
     │            ┌──────────▼─┐   ┌───▼───┐   ┌─▼──────────────────┐    │
     │            │    KILL    │   │ITERATE│   │  ESCALATE TO FULL  │    │
     │            │ Hard Stop  │   │ Pivot │   │ (NO CEO VISIBILITY)│    │
     │            └────────────┘   └───┬───┘   └─┬──────────────────┘    │
     │                                 │         │                       │
     │                   ⚠ TWO-CYCLE RULE        │                       │
     │                   (Failure count >= 2     │                       │
     │                    -> AUTO KILL)          │                       │
     │                                 │         │                       │
     └─────────────────────────────────┘         │                       │
                                                 │                       │
┌────────────────────────────────────────────────│───────────────────────│─────┐
│                              EXECUTION LAYER   │                       │     │
│                        (Truth: Engineering Reality)                    │     │
└────────────────────────────────────────────────│───────────────────────│─────┘
                                                 │                       │
                                      ┌──────────┘                       │
                                      ▼                                  │
                          ┌───────────┴──────────────┐                   │
                          │         FASE 3           │                   │
                          │     DATA ENGINEER        │                   │
                          │     Data Reality Check   │                   │
                          └───────────┬──────────────┘                   │
                                      │                                  │
                                      ▼                                  │
                          ┌───────────┴──────────────┐                   │
                          │         FASE 4           │                   │
                          │         BUILD            │                   │
                          │   System · Model · Prod  │                   │
                          └───────────┬──────────────┘                   │
                                      │                                  │
                                      ▼                                  │
┌─────────────────────────────────────┴──────────────────────────────────│─────┐
│                            VERIFICATION LAYER                          │     │
│                         (Truth: Systemic Survivability)                │     │
└─────────────────────────────────────┬──────────────────────────────────│─────┘
                                      │                                  │
                                      ▼                                  │
                          ┌───────────┴──────────────┐                   │
                          │         FASE 5           │                   │
                          │      RISK GAUNTLET       │                   │
                          │    Test · SRE · RAI      │                   │
                          │      VETO POWER          │                   │
                          └───────────┬──────────────┘                   │
                                      │                                  │
                                      ▼                                  │
              ╔═══════════════════════╧════════════════════╗             │
              ║           VP FINAL GATEKEEPER              ║             │
              ║           Technical Certification          ║             │
              ╚═══════════╤═══════════╤═══════════╤════════╝             │
                          │           │           │                      │
                          ▼           ▼           ▼                      │
             ┌────────────┴─┐   ┌─────┴─────┐   ┌─┴──────────────────┐   │
             │     KILL     │   │  ITERATE  │   │      PRESENT       │   │
             │   Hard Stop  │   │    Fix    │   │   Certificate      │   │
             └──────────────┘   └─────┬─────┘   └─┬──────────────────┘   │
                                      │           │                      │
                                      │           ▼                      │
                                      │ ╔═════════╧══════════╗           │
                                      │ ║      FASE 7        ║           │
                                      │ ║    CEO DECISION    ║           │
                                      │ ║    GO / NO-GO      ║           │
                                      │ ╚════╤════╤══════╤═══╝           │
                                      │      │    │      │               │
                                      │      │    │      ▼               │
                         (VP Autonomy Loop)  │    │    ITERATE           │
                                      │      │    │   (Strategic FB)     │
                                      │      │    │      │               │
                                      └──────┼────┼──────┘               │
                                             │    │                      │
                                             ▼    ▼                      │
                                           KILL  GO LIVE                 │
                                                  │                      │
                                                  ▼                      │
                                             PRODUCTION                  │
                                                                         │
                                    ┌───────────────────────┐            │
                                    │    NEW CYCLE (FASE 1) │ <──────────┘
                                    │ Continuous Improvement│
                                    └───────────────────────┘
```

---

## 4. Operational Mechanics

### The Two-Cycle Rule
The "Law of Gravity" in this system. A hypothesis is allowed **one pivot** (Iteration) if the initial signal is weak. If the refined hypothesis also fails to produce strong signal, the project is **Auto-Killed**. This prevents "Zombie Projects".

### The Double Gatekeeper
The VP of Engineering acts as the guardian of two distinct realms:
1.  **Light Gate**: Guards the *Resources*. Ensures we don't build what we haven't proven.
2.  **Final Gate**: Guards the *Production*. Ensures we don't ship what might break the system (or the law).

### CEO Protection Protocol
The CEO is the "Nuclear Option". They define the start (Input) and sign the end (Decision). They are **specifically excluded** from the operational noise in the middle.
- The CEO never sees a "Prototype".
- The CEO only sees a **Certified Asset** ready for deployment (or rejection).
