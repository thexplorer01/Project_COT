# Prompting experiments with Groq

The notebook explores how worked examples affect responses to puzzles. It includes Python prompt helpers, API calls and an ipywidgets interface with a **Solve Puzzle** button.

## Try the examples without an API key

The key defaults to an empty string. Leave it blank to browse the examples without contacting Groq. The interactive demo shows the saved examples and skips the live answer. Existing notebook outputs are from earlier runs.

```bash
python -m pip install notebook numpy matplotlib ipywidgets
python -m notebook Project_COT.ipynb
```

## Optional live answers

Install the SDK with `python -m pip install groq` and set `GROQ_API_KEY` outside the notebook before starting the kernel. Keep the empty fallback unchanged. Check model availability before running the example cells, which can consume API quota.

## Status

This is an experiment with interactive examples. It has no scored benchmark. A useful next step is to compare final answers against a fixed set of expected answers and record errors separately from service failures.
