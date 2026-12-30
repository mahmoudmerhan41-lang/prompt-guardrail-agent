# Prompt Guardrail Agent

A safety layer for LLM apps: detects prompt injection, redacts PII, and decides allow / redact / block with an auditable reason for every call.

Built by **Merhan Mahmoud** — Agentic AI Engineer (Python, LangChain, RAG, n8n, OpenAI API), based in 6th of October, Egypt.

## Features
- Prompt-injection pattern detection (instruction override, role hijack, exfiltration)
- PII redaction for emails, phones, and card-like numbers
- Allow / redact / block decisions with reasons
- Audit log entries for every screened message
- Drop-in pre-filter before any LLM or agent tool call

## Run the demo
```bash
python3 app.py
```

## Run the tests
```bash
python3 -m pytest tests/ -q
```

## Design notes
- **Offline-first:** the demo runs with the Python standard library only, so anyone can clone and run it in seconds. Production swaps (LLM, APIs, databases) are isolated behind small functions.
- **Explainable:** outputs carry scores, reasons, or citations instead of opaque answers.
- **Human in the loop:** risky or low-confidence cases are flagged for a person rather than silently automated.

## Tech
Python 3.10+ · standard library · pytest-compatible tests
