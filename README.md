# Prompting experiments with Groq

The notebook explores how worked examples affect responses to puzzles. It includes Python prompt helpers, API calls and an ipywidgets interface with a **Solve Puzzle** button.

## Before running

Use a private copy of the cleaned notebook. Revoke any key previously embedded in a notebook. Removing a value from the latest file leaves earlier commits intact.

1. Create a Python environment and install the notebook dependencies.
2. Supply `GROQ_API_KEY` through the kernel environment or your notebook host's secret manager. Keep it out of cells, outputs and commits.
3. Check that the model identifier in both helpers is available to your account before sending a request.

```bash
python -m pip install notebook numpy matplotlib ipywidgets groq
python -m notebook Project_COT.ipynb
```

Review the cells before running them. Some examples call the external service directly and can consume API quota. Use fictional puzzles without personal data.

## Status

This is an experiment with interactive examples. It has no scored benchmark. A useful next step is to compare final answers against a fixed set of expected answers and record errors separately from service failures.
