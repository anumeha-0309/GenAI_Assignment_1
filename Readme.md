# Assignment 1: Detecting Disagreements Across Scientific Paper Pairs

This repository contains the Jupyter Notebook, gold-label annotations, source PDFs, and report materials for evaluating automated disagreement detection and classification across three conflicting scientific paper pairs using two prompting strategies.

## Paper Pairs

- **`chen-liu-pair1` (Computer Science — Code Generation Benchmarks):** Compares HumanEval ([Chen et al., 2021](https://doi.org/10.48550/arXiv.2107.03374)) with EvalPlus ([Liu et al., 2023](https://doi.org/10.48550/arXiv.2305.01210)) on benchmark test rigor and code-generation evaluation.
  - **Paper A (`pair_1_a.pdf`):** [https://doi.org/10.48550/arXiv.2107.03374](https://doi.org/10.48550/arXiv.2107.03374)
  - **Paper B (`pair_1_b.pdf`):** [https://doi.org/10.48550/arXiv.2305.01210](https://doi.org/10.48550/arXiv.2305.01210)
- **`pour-hasan-pair2` (Chemical Engineering / Physical Chemistry — Adsorption Kinetics):** Compares the interface reaction approach (IRA) for liquid-phase Langmuir adsorption kinetics ([Islam et al., 2021](https://doi.org/10.1021/acsomega.1c01449)) with Hasan & Revellame's ([2026](https://doi.org/10.1021/acsomega.6c00921)) Comment on formulation and dimensional consistency.
  - **Paper A (`pair_2_a.pdf`):** [https://doi.org/10.1021/acsomega.1c01449](https://doi.org/10.1021/acsomega.1c01449)
  - **Paper B (`pair_2_b.pdf`):** [https://doi.org/10.1021/acsomega.6c00921](https://doi.org/10.1021/acsomega.6c00921)
- **`brito-cavalcante-pair3` (Pharmacology / Biomedical Sciences — Proton Pump Inhibitors and Clinical Claims):** Compares a rat study on prolonged oral omeprazole administration ([de Brito et al., 2025](https://doi.org/10.1021/acsomega.5c07700); `acsomega.5c07700`) with Cavalcante & Souza's ([2026](https://doi.org/10.1021/acsomega.6c04754)) Comment (`acsomega.6c04754`) addressing dosing, unmeasured endpoints, and clinical extrapolation.
  - **Paper A (`pair_3_a.pdf`):** [https://doi.org/10.1021/acsomega.5c07700](https://doi.org/10.1021/acsomega.5c07700)
  - **Paper B (`pair_3_b.pdf`):** [https://doi.org/10.1021/acsomega.6c04754](https://doi.org/10.1021/acsomega.6c04754)

## Setup & Execution

1. Clone this repository and navigate to the project directory:
   ```bash
   git clone [https://github.com/anumeha-0309/GenAI_Assignment_1.git](https://github.com/anumeha-0309/GenAI_Assignment_1.git)
   cd GenAI_Assignment_1
   ```
2. Install the required Python dependencies:
   ```bash
   pip install google-genai pypdf jupyter
   ```
3. Set your API key in the environment before running the notebook (or enter it when prompted):
   ```bash
   export GEMINI_API_KEY="your_api_key_here"
   ```
4. Launch Jupyter from `GenAI_Assignment_1` and run all cells in `part2_prompting.ipynb` in order. Predictions are generated using `gemini-3.5-flash-lite` (with `temperature=0.0` and fallback support to `gemini-3.8-flash`) on text extracted from the first two pages of each PDF under `PAPER_A` and `PAPER_B` delimiters, saving outputs to `outputs/`.

## Summary of Evaluation Results

| Pair | Strategy | Gold Type | Predicted Type | Match | Claim Check | Explanation Score (1–5) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `chen-liu-pair1` | `strategy1_zero_shot` | `methodological_disagreement` | `methodological_disagreement` | Yes | Yes | 4/5 |
| `chen-liu-pair1` | `strategy2_structured_few_shot` | `methodological_disagreement` | `methodological_disagreement` | Yes | Yes | 4/5 |
| `pour-hasan-pair2` | `strategy1_zero_shot` | `methodological_disagreement` | `methodological_disagreement` | Yes | Yes | 4/5 |
| `pour-hasan-pair2` | `strategy2_structured_few_shot` | `methodological_disagreement` | `methodological_disagreement` | Yes | Yes | 4/5 |
| `brito-cavalcante-pair3` | `strategy1_zero_shot` | `definition_scope_mismatch` | `methodological_disagreement` | No | Partial | 3/5 |
| `brito-cavalcante-pair3` | `strategy2_structured_few_shot` | `definition_scope_mismatch` | `definition_scope_mismatch` | Yes | Yes | 5/5 |

- **`strategy2_structured_few_shot`:** 3/3 (100.0%) conflict-type accuracy and 4.33/5 mean explanation score.
- **`strategy1_zero_shot`:** 2/3 (66.7%) conflict-type accuracy and 3.67/5 mean explanation score.

## Repository Contents

- `pair_1_a.pdf` – `pair_3_b.pdf` — Source PDFs for all three paper pairs (6 files).
- `gold_label_pair1.json`, `gold_label_pair2.json`, `gold_label_pair3.json` — Gold-label JSON files for each paper pair.
- `outputs/` — Generated JSON outputs (`<pair_id>__<strategy>.json`, `all_part2_outputs.json`, and `evaluation_scores.json`).
- `part2_prompting.ipynb` — Jupyter Notebook with PDF text extraction, prompting strategies, structured JSON schema output, gold-label comparison, and evaluation scoring.
- `GenAI_Assignment_1_Report.pdf` — Finalized report (≤2 pages) covering paper pair selection, prompting strategies and results, failure analysis on `brito-cavalcante-pair3`, early-page limitations, and AI tool usage.
