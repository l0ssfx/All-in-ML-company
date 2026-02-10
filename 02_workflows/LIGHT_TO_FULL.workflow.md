---
trigger:
  - vp_decision == ESCALATE_TO_FULL

preconditions:
  - confidence_score >= threshold
  - iteration_number == 1

actions:
  - create: 03_cycles/cycle_XXX/
  - copy:
      from: 03_cycles_light/cycle_LXXX/
      files:
        - 00_cycle_context.md
        - 01_ceo_input.md
        - 02_prd.md
        - 03_research_validation.md
        - 04_empirical_results.md
  - initialize:
      00_cycle_context.md:
        cycle_mode: FULL
        iteration_number: 1
---

# LIGHT TO FULL Workflow
Dettaglia i passaggi tecnici e decisionali necessari per promuovere un ciclo dalla modalità LIGHT (Discovery) alla modalità FULL (Execution).
