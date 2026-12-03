---
name: notebook-quality-check
description: Validates notebook runs end-to-end and reports cell dependency issues
disable-model-invocation: true
---

# Notebook Quality Check

Ensures `eaui2026.ipynb` runs top-to-bottom without breaking dependencies.

## What It Does

1. Executes all notebook cells sequentially
2. Captures outputs and errors
3. Reports which cells failed and which datasets are missing
4. Identifies cells that depend on upstream outputs

## Usage

```bash
/notebook-quality-check
```

Or ask Claude:
```
Run the notebook quality check to validate dependencies
```

## Check Performed

- ✓ All cells execute without errors
- ✓ Key DataFrames exist: `df`, `df_clean`, model artifacts
- ✓ Expansion factors (`fe_personas`, `fe_hogar`) present
- ✓ `ORDEN_CATEGORIAS` imported and used
- ✓ No missing dependencies (pyreadstat, sklearn, shap, etc.)

## When to Run

- After editing notebook cells
- Before committing to git
- When debugging "name not defined" errors
- After environment changes (new package versions)

## Output

```
✓ Cell 1: Libraries & configuration ... OK
✓ Cell 2: Data loading ... OK
✗ Cell 3: Preprocessing ... ERROR: df not found
✗ Cell 4: Descriptive stats ... SKIPPED (upstream failed)
```

## Fix Instructions

1. Identify the failing cell
2. Check its inputs (does it reference variables from prior cells?)
3. Re-run from that cell onward in Jupyter
4. Verify `df` or `df_clean` is defined
