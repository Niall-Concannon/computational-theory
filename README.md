# Computational Theory

## Overview

This repository contains my work for the Computational Theory assessment (Winter 26/27).

The project implements the SHA-256 hashing algorithm from scratch in Python, following the NIST Secure Hash Standard (FIPS 180-4). It works through the algorithm in stages, covering data representation, bitwise operations, generating constants, message padding and parsing, and the compression function.

These components are combined into a single `sha256(msg)` function. The function is tested against Python's built-in `hashlib.sha256` using a range of inputs.

The implementation is intended to show how the algorithm works. It is not intended to replace `hashlib`, which is much faster and should be used in real applications.

## Repository Contents

| File | Description |
|---|---|
| `problems.ipynb` | Main assessment notebook containing explanations, implementations and tests for Problems 1 to 6. |
| `requirements.txt` | Python packages required to run the notebook. |
| `.gitignore` | Files and folders excluded from version control. |
| `README.md` | This file. |
| `img/` | Diagrams used in the notebook (padding layout and one compression round). |

## Topics Covered

The assessment is divided into six problems. Each one is a level 2 heading in the notebook.

| Problem | Title | Summary |
|---|---|---|
| 0 | GitHub Issues | Progress was tracked using GitHub Issues, one for each problem. |
| 1 | Representing SHA-256 Data | How words, blocks, messages and hash values can be represented in Python. |
| 2 | SHA-256 Bitwise Operations | `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1` using NumPy 32-bit unsigned integers. |
| 3 | Generating the SHA-256 Constants | The 64 round constants, generated from the cube roots of the first 64 primes. |
| 4 | Padding and Parsing Messages | The `block_parse(msg)` generator, which pads a message and yields 512-bit blocks. |
| 5 | The SHA-256 Compression Function | The message schedule, the 64 rounds and the update of the hash state. |
| 6 | Complete SHA-256 | The `sha256(msg)` function, tested against `hashlib.sha256`. |

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/Niall-Concannon/computational-theory.git
cd computational-theory
```

Optionally, create and activate a virtual environment:

```bash
python -m venv .venv

# macOS and Linux
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch the Jupyter notebook:

```bash
jupyter notebook problems.ipynb
```

To run everything from the start, select Kernel, then Restart & Run All. The notebook is designed to run from top to bottom in under three minutes. Each test prints `Test passed!` and uses `assert` statements, so any failure stops the notebook with an error.

## Using the sha256() Function

Once the cells in the notebook have been run, the function can be used directly. It accepts a `bytes` object and returns a 64-character lowercase hexadecimal string:

```python
sha256(b"abc")
# 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'
```

A normal string must be encoded first, for example `sha256("abc".encode("utf-8"))`.

## Approach

- **32-bit arithmetic:** values are stored as NumPy `uint32`, so additions wrap around modulo 2^32 as the standard requires.
- **Byte order:** message bytes are interpreted as big-endian integers, as specified in the standard.
- **Structure:** each problem builds on the previous one. `block_parse()` handles padding and parsing, `compress()` processes one block, and `sha256()` combines them.
- **Testing:** every function is tested in the notebook. The final function is compared with `hashlib.sha256` for the empty message, short ASCII strings, non-ASCII characters, lengths close to the padding boundaries and a longer message.

## Requirements

- Python 3.11 or later (developed using Python 3.14)
- NumPy
- Jupyter Notebook

The exact packages are listed in `requirements.txt`. The standard library module `hashlib` is also used and needs no installation.

## References

- [NIST – Secure Hash Standard (FIPS 180-4)](https://doi.org/10.6028/NIST.FIPS.180-4). The specification that the implementation follows.
- [NumPy Documentation](https://numpy.org/doc/stable/). Used for 32-bit unsigned integer arithmetic.
- [Python – hashlib](https://docs.python.org/3/library/hashlib.html). Used to check the results of `sha256()`.
