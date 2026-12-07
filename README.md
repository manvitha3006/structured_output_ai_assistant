# Structured Output AI Assistant

A fictional student service desk message router built for the Week 1 mini-lab. It demonstrates prompt engineering, JSON output parsing, allow-list/schema validation, guardrails, error handling, and test evaluation.

## Categories
- `admissions`
- `financial_aid`
- `laboratory`
- `technical_support`

## Prompt engineering
Two prompt versions are included in `assistant.py`: `PROMPT_V1` (minimal routing/schema instruction) and `PROMPT_V2` (explicit JSON shape, non-empty constraints, no extra keys, primary-intent routing, and prompt-injection guardrails). Three few-shot examples are included in `FEW_SHOT_EXAMPLES`.

## Execution mode — important
**Offline deterministic simulation only.** `simulated_model_response()` uses keyword/rule matching and serializes a response as JSON. It does not call an LLM and does not produce actual model-generated responses. This makes the assignment reproducible without credentials, network access, or paid API usage.

## Requirements
- Python 3.10+ (standard library only; no third-party dependencies)

## Setup
```bash
python --version
```
Clone/download the project folder. There are no package installation steps.

## Run
```bash
python assistant.py
```
Run validations and inspect recorded test results:
```bash
python -c "from assistant import run_invalid_demos; import json; print(json.dumps(run_invalid_demos(), indent=2))"
```
The recorded evaluation is in `evaluation_report.json`. Test data:
- `data/train_test_messages.json`: 12 development/test examples (3 per category)
- `data/held_out_test.json`: separate held-out set (12 examples, 3 per category)
- `data/invalid_cases.json`: seven malformed/schema-invalid responses

## Validation behavior
The parser checks JSON syntax, object top-level type, exact key set (`category`, `response`), allowed category values, and non-empty response. Input blankness is checked separately. Errors are explicit and handled through `ValidationResult`, rather than crashing the demo.

## Evaluation
The report provides expected versus actual categories for every development and held-out message, per-case pass/fail, and invalid-output test outcomes. Results are simulator results, not model benchmark claims.

## Known limitations
- Keyword routing can misclassify messages with synonyms, multiple intents, negation, or unfamiliar phrasing.
- Ambiguous messages default to `technical_support`; a real service desk should preferably clarify.
- This is a small synthetic dataset, not a private or real student dataset.
- No real LLM, external API, authentication, ticket creation, or service-team integration.
- Prompt text is included for assignment demonstration; the offline simulator does not send these prompts to a model.
