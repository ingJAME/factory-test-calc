# factory-test-calc

A tiny Python calculator library, used to test the software factory.
Python 3 standard library only; no dependencies.

## Layout

- `calc.py`: the calculator functions.
- `tests/`: `unittest` tests, one test class per function.

## Setup

A fresh checkout needs no setup: there are no dependencies to install.

## Validation

```bash
python3 -m unittest discover -s tests -t .
```

## Conventions

- One function per operation in `calc.py`, with a one-line docstring.
- Every function has tests in `tests/test_calc.py`.
