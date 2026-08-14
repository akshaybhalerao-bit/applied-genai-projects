# Multimodal Financial Report Analysis with Google Gemini

A small hands-on project exploring Google Gemini's multimodal capabilities **through the API in Python**, rather than the standard chat interface — feeding it financial report images directly and prompting it to extract metrics, summarize a balance sheet, read trend charts, and tailor its output for different audiences.

## What it does

- Loads financial report images (a balance sheet + a panel of metric charts) using PIL
- Sends them directly to Gemini alongside a text prompt — no OCR, no manual data entry
- Extracts key financial metrics (net profit, EPS, ROE, CET1 ratio, etc.)
- Summarizes the balance sheet (assets, liabilities, equity)
- Reads and interprets trend charts across periods — genuinely parsing the bars, not just guessing
- Generates audience-specific summaries (investor / analyst / auditor) from the same input images
- Produces one consolidated, structured summary

## Note on the sample data

The images used here (`balance_sheet_demo.png`, `figures_at_a_glance_demo.png`) are **synthetic, generated for demo purposes** — not from a real company's report. The same prompts and code work unchanged on any real financial report image; just swap the files.

## Model

Uses `gemini-3.5-flash-lite` via the `google-genai` Python SDK.

## Setup
The Gemini SDK is version-pinned in requirements.txt to avoid breaking changes from upstream updates.
```bash
pip install -r requirements.txt
```

Run the notebook top to bottom. You'll be prompted for a Gemini API key via `getpass` — it is never stored, printed, or committed anywhere in this repo.

## A note on how this was built

This was built by working through the problem with an AI coding assistant — not by hand-writing every line from memory, and not by pasting in whatever came back either. Each step was reasoned through, questioned, and debugged before being accepted, including handling a real `503` model-overload error along the way. Increasingly, the skill that matters isn't memorizing exact syntax — it's knowing what to build, why, and being able to direct a coding assistant with real understanding of the result.
