# Codemap: spacebudget

← [README](README.md)

> Generated from commit `dfde456` by `scripts/codemap.py`. Regenerate it from the workspace root with `python3 scripts/codemap.py spacebudget`; don't edit it by hand.

## Files

Each box is a source file and its function count; an arrow means calls into that file.

```mermaid
flowchart LR
    n_spacebudget_py["spacebudget.py · 4"]
```

## Hubs

The most connected functions: where a change reaches furthest.

| Function | Where | Called by | Calls |
|---|---|---|---|
| `main()` | `spacebudget.py:578` | 0 | 2 |
| `tx_logger()` | `spacebudget.py:95` | 1 | 1 |
| `format_money()` | `spacebudget.py:5` | 1 | 0 |
| `load_or_create()` | `spacebudget.py:8` | 1 | 0 |

```mermaid
flowchart LR
    n_spacebudget_main["main()"]
    n_spacebudget_tx_logger["tx_logger()"]
    n_spacebudget_format_money["format_money()"]
    n_spacebudget_load_or_create["load_or_create()"]
    n_spacebudget_main --> n_spacebudget_load_or_create
    n_spacebudget_main --> n_spacebudget_tx_logger
    n_spacebudget_tx_logger --> n_spacebudget_format_money
```

## Functions

### `spacebudget.py`

- `format_money()` L5
- `load_or_create()` L8
- `tx_logger()` L95 → `format_money()`
- `main()` L578 → `load_or_create()`, `tx_logger()`
