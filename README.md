# Computational Theory: Implementing SHA-256

Assessment for the Computational Theory module, Winter 26/27.

## About this project

This repository contains a from-scratch implementation of the SHA-256 hash function in Python, following the NIST Secure Hash Standard ([FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4)). The work is presented in a Jupyter notebook that explains each stage of the algorithm, implements it and tests it.

The final `sha256(msg)` function takes a `bytes` object and returns its digest as a 64-character hexadecimal string. It is checked against Python's `hashlib.sha256` using a range of inputs. The implementation is for learning purposes and is much slower than `hashlib`.

## What is in the repository

| Item | Purpose |
|---|---|
| `problems.ipynb` | The notebook containing Problems 1 to 6. |
| `requirements.txt` | The Python packages needed to run the notebook. |
| `img/` | Diagrams used in the notebook. |

## Getting started

You will need Python 3.11 or later. Then run:

```bash
git clone https://github.com/Niall-Concannon/computational-theory.git
cd computational-theory
pip install -r requirements.txt
jupyter notebook problems.ipynb
```

To run the whole notebook, select Kernel, then Restart Kernel and Run All Cells. It runs well within the three-minute limit in the brief. Each test uses `assert` statements, so any failure stops the notebook with an error.

## Notebook contents

| Problem | Topic |
|---|---|
| 0 | Tracking progress with [GitHub Issues](https://github.com/Niall-Concannon/computational-theory/issues) |
| 1 | Representing SHA-256 data in Python |
| 2 | The bitwise functions (`Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0`, `sigma1`) |
| 3 | Generating the 64 round constants |
| 4 | Padding and parsing messages into blocks |
| 5 | The compression function |
| 6 | The complete `sha256()` function and its tests |
