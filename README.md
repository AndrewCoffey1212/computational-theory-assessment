# Computational Theory Assessment

## Contents

| Problem | Topic | FIPS 180-4 section |
|---|---|---|
| 1 | Representing SHA-256 data in Python (words, blocks, big-endian) | 3.1, 3.2 |
| 2 | Bitwise functions `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0`, `sigma1` (NumPy `uint32`) | 4.1.2 |
| 3 | Generating the round constants from the first 64 primes | 4.2.2 |
| 4 | Padding and parsing messages with the `block_parse` generator | 5.1.1, 5.2.1 |
| 5 | The compression function and message schedule | 6.2.2 |
| 6 | Complete `sha256(msg)`, tested against `hashlib` | 6.2 |

## Setup and usage

1. Clone the repository:

   ```bash
   git clone https://github.com/<username>/<repository>.git
   cd <repository>
   ```

2. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

5. To reproduce the results, choose **Kernel > Restart & Run All**. The notebook runs top to bottom in under three minutes on a standard machine.

## References

- NIST, *Secure Hash Standard (SHS)*, FIPS PUB 180-4, August 2015. https://doi.org/10.6028/NIST.FIPS.180-4
- NumPy documentation: https://numpy.org/doc/
- Python `hashlib` documentation: https://docs.python.org/3/library/hashlib.html


## Author

Andrew Coffey, ATU. Computational Theory, Winter 26/27.
