# Lab 07: Code Coverage

## Course Information

| Item | Information |
| :--- | :--- |
| **Course** | 192-211 Automated Software Testing |
| **Student** | Thida Khaing |
| **Student ID** | 6705140024 |
| **Lab** | Lab 07 — Code Coverage |

---

## Overview

This lab uses `pytest-cov` to measure how much of the source code is executed by the tests. It covers two types of coverage:

- **Line coverage** — which statements were executed at least once.
- **Branch coverage** — whether each decision (such as an `if`) was executed for both its `True` and `False` outcomes.

The lab also shows that a high coverage percentage does not always mean the tests are strong.

## Directory Structure

```text
Lab_07_Code_Coverage/
├── Branch_Coverage/
│   ├── access.py
│   ├── test_access_weak.py
│   └── test_access_complete.py
├── Line_Coverage/
│   ├── shipping.py
│   └── test_shipping.py
└── README.md
```

*Note: Running coverage also generates `.coverage` and `htmlcov/`. These are ignored by Git because they can be regenerated.*

## Setup

```bash
pip install pytest pytest-cov
```

## Modules and Test Specifications

### 1. Line Coverage

**Files:** `Line_Coverage/shipping.py`, `Line_Coverage/test_shipping.py`

- **`calculate_shipping(weight, express=False)`**: Charges `weight * 2`, multiplies by 1.5 for express, adds 50 when the weight is over 100, and raises `ValueError` when the weight is zero or negative.
- **`free_shipping_eligible(order_total)`**: Returns `True` when the order total is at least 1000.
- **`test_shipping.py`**: Tests basic shipping (`10` → `20`) and express shipping (`10` → `30`).

Run from the `Line_Coverage` folder:

```bash
pytest -v --cov=shipping --cov-report=term-missing
```

**Result:** 2 passed

```text
Name          Stmts   Miss  Cover   Missing
-------------------------------------------
shipping.py      11      3    73%   3, 8, 13
```

The `Missing` column shows which lines were never executed:

| Line | Code not executed | Test needed to cover it |
| :--- | :--- | :--- |
| 3 | `raise ValueError(...)` | A weight of zero or less |
| 8 | `base = base + 50` | A weight over 100 |
| 13 | `return order_total >= 1000` | A call to `free_shipping_eligible()` |

To create an HTML report, run the command below and open `htmlcov/index.html` in a browser:

```bash
pytest --cov=shipping --cov-report=html
```

### 2. Branch Coverage

**Files:** `Branch_Coverage/access.py`, `Branch_Coverage/test_access_weak.py`, `Branch_Coverage/test_access_complete.py`

`check_access(user_role, is_active)` returns `"granted"` only when the user is an admin **and** is active. Otherwise, it returns `"denied"`.

Run from the `Branch_Coverage` folder:

```bash
pytest -v test_access_weak.py --cov=access --cov-branch --cov-report=term-missing
pytest -v test_access_complete.py --cov=access --cov-branch --cov-report=term-missing
```

**Input combinations tested:**

| Role | Active | Expected | Weak tests | Complete tests |
| :--- | :--- | :--- | :---: | :---: |
| admin | True | granted | Yes | Yes |
| admin | False | denied | No | Yes |
| user | True | denied | No | Yes |
| user | False | denied | Yes | Yes |

**Coverage results:**

| Test file | Passed | Line coverage | Line + branch coverage |
| :--- | :---: | :---: | :---: |
| `test_access_weak.py` | 2 | 100% | 100% |
| `test_access_complete.py` | 4 | 100% | 100% |

Both test files reach 100%, even with `--cov-branch`. Branch coverage only checks that the whole `if` condition was both `True` and `False`. It does not check each part of `user_role == "admin" and is_active` separately.

The difference appears when the code contains a bug. If `and is_active` is removed from the condition, an inactive admin would wrongly be granted access:

- `test_access_weak.py` still passes, so the bug is missed.
- `test_access_complete.py` fails, so the bug is found.

## Key Concepts

| Concept | Description |
| :--- | :--- |
| `--cov=<module>` | Selects the module to measure. |
| `--cov-report=term-missing` | Shows the line numbers that were not executed. |
| `--cov-report=html` | Creates a visual report in `htmlcov/`. |
| `--cov-branch` | Measures branch coverage as well as line coverage. |
| `Stmts` / `Miss` | Total statements / statements not executed. |
| `Branch` / `BrPart` | Total branches / branches only partially covered. |

## Learning Outcomes

- Measured line and branch coverage with `pytest-cov`.
- Used the `Missing` column to find code that was not tested.
- Generated an HTML coverage report.
- Compared a weak test suite with a complete one for a compound condition.
- Learned that 100% coverage shows the code was executed, not that every behavior was tested.
