---
name: data-doc-sync
description: Extracts variable metadata from notebook and syncs CLAUDE.md documentation
user-invocable: false
---

# Data Documentation Sync

Keeps CLAUDE.md synchronized with notebook changes by extracting variable names, preprocessing steps, and assumptions.

## What It Does

1. Scans `eaui2026.ipynb` for key variables and their definitions
2. Extracts preprocessing logic and expansion factor usage
3. Identifies newly added columns and their transformations
4. Updates CLAUDE.md with current variable catalog
5. Flags outdated documentation

## Triggers

- After notebook cells are edited (Claude automatically checks)
- After running `/notebook-quality-check` (if outputs changed)
- On request: `/data-doc-sync`

## Documentation Updated

- **Variable catalog**: Lists all `df` and `df_clean` columns
- **Preprocessing steps**: Updated to match current notebook
- **Expansion factors**: Verified `fe_personas`, `fe_hogar` usage
- **GSE derivation**: Confirms A10 + A11 method still applied
- **ORDEN_CATEGORIAS usage**: Which variables use category ordering

## Output

```markdown
## Variables in df_clean (as of last run)

- `sexo`: Gender (0/1 → "Mujer"/"Hombre")
- `tramo_edad`: Age bracket (recoded from A1)
- `gse`: Socioeconomic group (derived A10 + A11)
- `fe_personas`: Expansion factor for individuals
- `nivel_habilidades`: Digital skills level (0-3)
  └─ Derived from Q8_1 to Q8_18 binary responses
  └─ Used in: MCA clustering, classification models

[Updated: 2026-08-25]
```

## Example Usage

After editing the preprocessing cell, Claude runs this automatically:
- Detects new `gse_recoded` column
- Updates CLAUDE.md with its definition
- Flags if `fe_personas` is missing from a groupby
