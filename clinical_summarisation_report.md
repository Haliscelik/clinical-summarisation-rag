# Research Question
Do large language models (LLMs) produce one‑liner clinical summaries in the emergency department (ED) that are more accurate, complete, and clinically useful than those written by physicians?

---

## Key Findings
| Study | Setting | Summary Type | Accuracy | Completeness | Clinical Utility | Other Notes |
|-------|---------|--------------|----------|--------------|------------------|-------------|
| **PLOS Digital Health** (Study 1) | 99 ED encounters | One‑liners | **0.78‑point higher** for LLMs (95 % CI 0.497–1.059; *p* = 1.98 × 10⁻⁷) | Higher than physician‑written summaries | Higher than physician‑written summaries | 5‑point Likert scale; blinded reviewers |
| **medRxiv preprint** (Study 2) | 99 ED encounters | One‑liners | Same 0.78‑point advantage (95 % CI 0.497–1.059; *p* = 1.98 × 10⁻⁷) | Same advantage as Study 1 | Same advantage as Study 1 | LLM preferred in 50.5 % of encounters; overall composite score β = 0.626 (*p* = 3.82 × 10⁻⁶) |
| **npj Digital Medicine** (Study 3) | Multi‑document LLM summaries (not ED one‑liners) | LLM‑as‑Judge | LLM judge’s ICC = 0.818 (comparable to human experts) | Judge did **not** meaningfully alter reliability for completeness | Judge did **not** meaningfully alter reliability for utility | Effects < 0.25 point on the 5‑point scale; no direct accuracy scores of LLM‑generated summaries reported |

**General Observations**

* Both the PLOS Digital Health and medRxiv preprint studies evaluated *ED one‑liners*; no discharge summaries were assessed.  
* LLM‑generated one‑liners consistently outperformed physician‑written ones in accuracy, completeness, and clinical utility.  
* The study in npj Digital Medicine validates an automated “LLM‑as‑Judge” that performs comparably to human experts but does not provide direct summary quality metrics.

---

## Limitations
1. **Potential duplication** – The PLOS Digital Health and medRxiv preprint studies have identical designs, sample size (99 encounters), and identical statistical results. They are flagged as *possible versions of the same study*; no confirmation exists that they are independent.
2. **Sample size** – Both blinded comparisons involved only 99 ED encounters, limiting generalizability.
3. **Scope of evaluation** – Only one‑liner ED summaries were assessed; no data exist for longer discharge summaries or other clinical settings.
4. **LLM‑as‑Judge study scope** – The npj Digital Medicine work validates the judge’s reliability but does **not** provide accuracy scores for the LLM‑generated summaries themselves.
5. **Lack of external validation** – None of the studies reported external or real‑world validation beyond the study settings.

---

## Sources
1. PLOS Digital Health, “Large language model‑generated clinical summaries in emergency departments: A blinded comparison study” – <https://journals.plos.org/digitalhealth/article?id=10.1371%2Fjournal.pdig.0001491>  
2. medRxiv preprint, “Physician‑versus Large Language Model‑Generated Clinical Summaries in the Emergency Department” – <http://medrxiv.org/cgi/content/full/2025.08.13.25333609v3>  
3. npj Digital Medicine, “Evaluating clinical AI summaries with large language models as judges” – <https://www.nature.com/articles/s41746-025-02005-2>