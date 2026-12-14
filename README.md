# Javanese Village Services QA — Adaption Dataset Challenge

Solo entry by Endra Teguh Setyawan (Indonesia). Cash prize status: speculative until judging.

## Problem and users
Village residents in East Java ask about civil-administration services (KTP/ID card,
family card KK, birth/death certificates, SKTM poverty certificate, business letter,
event permits, BPJS health, PKH social assistance) in Javanese mixed with Indonesian.
This low-resource language mix is poorly served by existing instruction-tuning datasets.
The dataset trains an assistant to answer in the same language mix and to name the exact
required documents plus the next step.

## Original dataset
- `seed.jsonl` — 80 original instruction/response pairs (CC0), written for this challenge.
- Validation (`validasi.py`): 80/80 unique instructions, average response 25.0 words,
  every response names required documents and a next step.
- `holdout.jsonl` — 10 held-out questions (lost KTP, domicile move SKPWNI, death
  certificate, SKTM for scholarship, business letter SKU, event permit, marriage
  dispensation, BPJS PBI, PKH assistance, unmarried-status letter), 0 overlap with seed.

## Adaptive Data result (Adaption platform, 14 Dec 2026)
Dataset `javanese_village_qa` on Adaption:
https://adaptionlabs.ai/app/dataset/51ecc045-2b4e-4993-96ed-d85ad5b22af6
- Rows: 80 original → 240 adapted rows
- Quality/Gain: +18.0%
- Score: Original 5.0 → Adaptive 5.9
- Grade: D → C
- Completion email from Adaption Team received 14 Dec 2026 10:43 WIB;
  data insights ready 10:48 WIB.

## Before / after evaluation
Platform-measured before/after is above (5.0 → 5.9, +18.0%, D → C, 80 → 240 rows).
Local holdout rubric: document-requirement completeness (0–2) + correct Javanese
register (0–2) per question; the 10 holdout questions are published in `holdout.jsonl`
for reproduction. No model was fine-tuned for this entry (model optional per FAQ).

## Decisions and limits
- Scope kept to village-office services where exact document lists matter most;
  answers always direct residents to confirm at their village office.
- Seed is small (80 pairs) by design: quality and exact requirements over volume;
  Adaptive Data expanded it to 240 rows.
- Regional Javanese variation beyond East Java usage is a known limit.
- License: CC0 for the original seed and holdout.
