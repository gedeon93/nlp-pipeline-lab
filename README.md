# Purpose
Build a reusable text-only dataset pipeline and engineering workflow with, including tests, CI, hygiene, logging, docs & demo, that can support small/medium Natural Language Processing tasks without being dependent on any single model or dataset.

# Scope
- Text-only data processing with classification & regression modeling
- Data pipeline: ingestion, schema validation, dataset processing & management
- Workflow hygiene: ruff, mypy, pytest, pre-commit hoots, GitHub Actions CI, logging
- One-shot CLI pipeline commands
- Performance reporting & pipeline outputs
- Demo via CLI 

# Non-Scope
- This repo is not focused toward SOTA or large-scale training.
- No data ingestion & modeling for computer vision, time-series, full LLM pipeline, etc.
- Notebooks not used as primary workflow interfaces (may exist for exploration).