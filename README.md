# 🏥 Zero-Shot Prompt Engineering for Hospital Operations

**Course:** Prompt Engineering, AI & ML | MBA Healthcare Management, Chitkara Business School  
**Competency:** CHO: L3–4, CLO02 — Structured Zero-Shot Prompt Design  
**Author:** Angan Sarmah  
**Repository:** `zero-shot-prompts-hospital-ops`  
**Overall Score Lift:** `2.00 / 5.00` (Weak Baseline) → `4.60 / 5.00` (Strong R-T-C-F-C) | **+2.60 Avg Gain (23/25 Pts)**

---

## 📋 Overview

This repository benchmarks **weak (one-line)** versus **strong (R-T-C-F-C)** zero-shot prompts across five core Indian hospital administration workflows: front-desk admissions, NABH quality reporting, patient complaint triage, bilingual pre-surgery instructions (Hindi & Punjabi), and TPA cashless claim escalation.

---

## 🎯 The R-T-C-F-C Framework Used

* **R — Role:** Assigns an operational hospital persona (e.g., *Hospital Operations Manager*, *Medical Interpreter*, *TPA Desk Executive*).
* **T — Task:** States the exact clinical, administrative, or communication action required.
* **C — Context:** Grounds the output in Indian hospital workflows (150-bed setup, NABH briefings, pre-anesthesia checkups, TPA discharge delays).
* **F — Format:** Enforces strict structure (word caps, Markdown tables, bullet counts, email layout).
* **C — Constraints:** Prevents hallucinations, jargon, conversational filler, and unsafe clinical/billing claims.

---

## 📊 Updated Prompt Evaluation Scorecard (1–5 Rubric)

| CHO Hospital Task | Weak Score | Strong Score | Net Gain | Status |
| :--- | :---: | :---: | :---: | :--- |
| **1. Explain 'Bed Occupancy Rate' to a new front-desk staff member** | 2 / 5 | **5 / 5** | +3.0 | Production-Ready |
| **2. Summarise a public news paragraph about NABH** | 2 / 5 | **4 / 5** | +2.0 | Strong (Minor Edit) |
| **3. Classify a patient complaint (billing, waiting time, staff behaviour, cleanliness)** | 1 / 5 | **5 / 5** | +4.0 | Production-Ready |
| **4. Translate pre-surgery fasting instruction into Hindi or Punjabi** | 3 / 5 | **4 / 5** | +1.0 | Strong (Spot-Check) |
| **5. Write an email to a TPA about a delayed cashless claim** | 2 / 5 | **5 / 5** | +3.0 | Production-Ready |
| **Overall Average (5 Tasks)** | **2.00 / 5** | **4.60 / 5** | **+2.60** | **23 / 25 Pts (92%)** |

---

## 📁 Repository Files

* 📊 `zero-shot-prompts-hospital-ops-log-v3.xlsx` — Formula-driven Excel workbook with the full Prompt Log, updated 1–5 grading rubric, and comparison bar chart
* 📄 `zero-shot-prompts-hospital-ops-guide-v3.docx` — Word evaluation guide with step-by-step methodology, scoring rationale, and copy-ready prompts
* 📝 `prompts.md` — Clean Markdown library of all five strong R-T-C-F-C hospital prompts
* 📘 `README.md` — Repository documentation and benchmark results

---

## ⚖️ AI Use & Data Privacy

* 🤖 **Tools Used:** ChatGPT / Claude for zero-shot execution; Google Sheets & Excel for scoring and benchmarking.
* 🔒 **Privacy:** All patient names, policy IDs, and hospital scenarios are synthetic placeholders; no real PHI was used.
