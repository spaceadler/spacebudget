# spacebudget

> A bucket-based income and expense tracker for the terminal: Python, standard library only, autosaved to JSON.

![Language](https://img.shields.io/badge/Language-Python-blue)
![Interface](https://img.shields.io/badge/Interface-CLI-lightgrey)
![Storage](https://img.shields.io/badge/Storage-JSON-orange)

## Overview

My first end-to-end program. Money lives in named **buckets** (Rent, Groceries, Savings…). Every transaction moves money in or out of one, and every change is written straight to `spacebudget.json`.

## Flow

```mermaid
flowchart TD
    start([launch]) --> load{"spacebudget.json<br/>here?"}
    load -->|"yes"| menu
    load -->|"no"| setup["setup: total pool,<br/>bucket names + amounts"] --> menu
    menu{main menu} --> add["1 · add transaction / log"]
    menu --> view["2 · view history"]
    menu --> manage["3 · manage buckets"]
    menu --> ts["4 · edit timestamp"]
    menu --> help["5 · help"]
    menu --> quit(["6 · quit"])
    add & manage & ts --> save[("autosave<br/>spacebudget.json")]
```

## Records

```mermaid
flowchart LR
    tx{type} --> inc["income<br/>+ to bucket"]
    tx --> exp["expense<br/>− from bucket"]
    tx --> log["log<br/>note only, no money"]
```

| Bucket menu | |
|---|---|
| 1 · Create · 2 · Rename · 3 · Show balances | 4 · Move money · 5 · Delete · 6 · Back |

Every record carries a `YYYY-MM-DD` timestamp you can edit later. A negative total balance triggers a warning on the main menu.

## Run

```bash
python spacebudget.py   # creates or loads ./spacebudget.json
```

**Codemap:** [CODEMAP.md](CODEMAP.md), the files, hub functions and call graph, generated from the code.

---
*powered by logic, coffee, and many sleepless nights*
