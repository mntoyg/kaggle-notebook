# Physical-Engineering's Last Exam (PLE)

Competition: <https://www.kaggle.com/competitions/physical-engineerings-last-exam>

## ple-volund-writeup-figures.ipynb

Draws the three figures my Writeup needs, from data written in the notebook's second cell:

1. Architecture of Volund, my Rust agent harness.
2. Dev score against tokens used (and list-price cost) for four local runs.
3. Where the points were lost on the one graded task (36 constraint families per held-out scenario).

It needs only `matplotlib`, no internet and no data files. Run all cells; the figures are also saved as
`fig1_architecture.png`, `fig2_score_vs_cost.png` and `fig3_failure_breakdown.png`.

The harness it describes: <https://github.com/mntoyg/volund>, commit
`ff2addbbda48e3b985b39d4c6b98a26f12091651`, declared model `google-cloud/gemini-4-argon`.

## What the numbers are, and are not

- One dev task (`wind-diaphragm-shear`) and one run per configuration. The numbers show nothing about which
  configuration or model is better.
- 28 of the 29 dev tasks were never run.
- The dev artifacts in the entry come from a local run on `openai/gpt-6-luna` at ablation level A1, not from the
  declared model, which the competition's staff FAQ allows if the Writeup says so.
- Costs are token counts times vendor list prices (read 2026-12-22), without cache-write fees. They are estimates, not bills.
- Figure 3 shows counts only, read from the dev grader's output offline; nothing from it feeds back into the harness.
