# Mean, Variance, and Standard Deviation Calculator

Calculate descriptive statistics for a 3-by-3 matrix with Python and NumPy.

## Overview

The calculate function accepts a list of nine numbers, reshapes it into a matrix, and returns the mean, variance, standard deviation, maximum, minimum, and sum. Each statistic includes results by column, by row, and for the complete matrix.

## Example

    from mean_var_std import calculate

    results = calculate([0, 1, 2, 3, 4, 5, 6, 7, 8])
    print(results['mean'])
    # [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0]

Input values are arranged in row order:

    0  1  2
    3  4  5
    6  7  8

Each returned statistic follows this order:

1. Column results: NumPy axis 0.
2. Row results: NumPy axis 1.
3. The result across all nine values.

The returned dictionary has the keys mean, variance, standard deviation, max, min, and sum. Variance and standard deviation use NumPy's default population calculation (ddof=0).

## Input validation

A flat list must contain exactly nine numeric values. A different input length raises ValueError with the message "List must contain nine numbers." The current function does not provide a separate general-purpose numeric-type or nested-input validation layer.

## Run locally

    git clone https://github.com/kcin24/Mean_Variance_Calculator.git
    cd Mean_Variance_Calculator
    python -m venv .venv

Activate .venv\Scripts\activate on Windows Command Prompt or source .venv/bin/activate on macOS/Linux, then run:

    python -m pip install -r requirements.txt
    python main.py

The main.py entry point prints an example and invokes the supplied tests. The requirements retain the original NumPy pin; compatibility with a current Python release must be checked before creating a new environment.

## Tests

    python -m unittest test_module.py

The supplied suite contains two expected-result examples and a check for too few input values. Test success must be verified in the selected environment; no passing CI run is asserted here.

## Repository structure

| File | Purpose |
|---|---|
| mean_var_std.py | Matrix reshaping and statistical calculations |
| main.py | Example invocation and test entry point |
| test_module.py | Expected-result and invalid-length checks |
| requirements.txt | Original NumPy dependency pin |

## Project origin

Based on the [freeCodeCamp Mean-Variance-Standard Deviation Calculator project](https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/mean-variance-standard-deviation-calculator). The repository retains the exercise starter structure and supplied tests alongside the calculation implementation.
