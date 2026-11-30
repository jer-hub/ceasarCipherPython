# Caesar Cipher (Python)

A short Python 3 script that applies a Caesar cipher to a string and prints the reversed ciphertext for every shift of the alphabet (0–25).

## Features

- Rotates uppercase and lowercase letters with `collections.deque`
- Leaves other characters unchanged
- Reverses each encoded string before printing
- Uses only the Python standard library

The input string is hardcoded in the script as `"This is string"`.

## Tech stack

- Python 3
- Standard library only (`string`, `collections`)

## How to run

```bash
python3 ceasarCipherReversed.py
```

Each line of output is the shift amount, a separator, and the reversed Caesar-encoded string.

## Project structure

```text
ceasarCipherReversed.py
```

## Author

Jerwin A. Carreon (https://github.com/jer-hub)
