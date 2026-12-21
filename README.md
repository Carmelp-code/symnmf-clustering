# SymNMF Clustering

Clustering with Symmetric Non-negative Matrix Factorization (SymNMF), written in C and callable from Python through a C extension.

Final project for the Software Project course at Tel Aviv University, by **Carmel Philosoph** and **Adi Barak Orevi**.

## How it works

1. Build a similarity matrix from the data points, using a Gaussian of the squared distances.
2. Normalize it by the degree of each point.
3. Factor the result into `H · Hᵀ`, updating `H` until it converges or reaches 300 iterations.
4. Assign each point to the cluster with the largest value in its row of `H`.

## Files

| File | What it does |
|---|---|
| `symnmf.c`, `symnmf.h` | The algorithm and matrix memory management in C, plus a command-line program |
| `symnmfmodule.c` | Python C API wrapper |
| `symnmf.py` | Python command-line interface |
| `analysis.py` | Compares SymNMF with K-means using silhouette score and adjusted Rand index |
| `setup.py`, `Makefile` | Build the Python extension and the C program |

## Run it

Needs Python 3, a C compiler, and `pip install numpy scikit-learn setuptools`.

```bash
python3 setup.py build_ext --inplace
python3 symnmf.py 2 symnmf points.txt
python3 analysis.py 2 points.txt
```

`2` is the number of clusters. `points.txt` holds one point per line, with comma-separated values:

```
1.0,2.0
1.1,2.1
8.0,9.0
8.2,9.1
0.9,1.9
```

Besides `symnmf`, the goal can be `sym` (similarity matrix), `ddg` (degree matrix) or `norm` (normalized similarity matrix). Those three also work in the C program:

```bash
make
./symnmf norm points.txt
```
