# Edax FM Reversi

Edax FM Reversi is an extension of Edax that adds **Factorization Machine (FM)** second-order interaction terms to the evaluation function, enabling the engine to capture pairwise feature interactions that the original linear evaluation cannot express.

Its main features are:
- fast bitboard based & multithreaded engine.
- accurate midgame-evaluation function augmented with FM second-order interactions.
- SIMD-accelerated FM computation (AVX-512, AVX2).
- opening book learning capability.
- text based rich interface.
- multi-protocol support to connect to graphical interfaces or play on Internet (GGS).
- multi-OS support to run under MS-Windows, Linux and Mac OS X.

## Evaluation function

Edax FM Reversi keeps the patterns and the search of Edax 4.6 and replaces its evaluation function.

Edax scores a position $s$ with a linear function of its pattern features:

```math
v(s; \boldsymbol{\theta}) = \boldsymbol{\theta}^\top \boldsymbol{\phi}(s)
```

The binary vector $\boldsymbol{\phi}(s)$ marks the features present in $s$, and $\boldsymbol{\theta}$ holds a weight for each feature. A feature therefore adds the same amount to the score whatever the other features are.

Edax FM Reversi uses a Factorization Machine [Rendle, 2010], which adds a term for every pair of features:

```math
v(s; \boldsymbol{\theta}, V) = \boldsymbol{\theta}^\top \boldsymbol{\phi}(s) + \sum_{i=1}^{n} \sum_{j=i+1}^{n} \boldsymbol{v}_i^\top \boldsymbol{v}_j \, \phi_i(s) \phi_j(s)
```

Each of the $n$ features has a latent vector $\boldsymbol{v}_i \in \mathbb{R}^k$, and $V$ is the set of these vectors. The inner product $\boldsymbol{v}_i^\top \boldsymbol{v}_j$ is the score of the pair, so the model needs no separate weight for each pair.

The linear weights are not those of Edax: they are trained together with the latent vectors. The engine holds the weights as int16 and the latent vectors as int8. The default model also uses the latent-vector reduction, in which symmetric features derive their latent vectors from one representative vector.

[Rendle, 2010] https://ieeexplore.ieee.org/document/5694074

## Installation
Download the package from [the releases page](https://github.com/Yoka0014/edax-fm-reversi/releases) and unzip it. It holds the Windows executables and the evaluation weights (`data/eval.dat`). Run an executable from the directory that contains `data/`.
Only 64 bit executables are provided.

The latent dimension and the latent-vector reduction of a build must match `eval.dat`. The default is 128 dimensions with the reduction. For another model, pass `LATENT_DIM=` and `LATENT_VECTOR_REDUCTION=0` or `1` to `make`. An `eval.dat` from the v4.6 release uses an older format that this version rejects.

## Run

### Build

The executable goes to `bin/`. Its name carries the OS and `ARCH`, for example `wEdax-x86-64-v3.exe`, `lEdax-x86-64-v3` or `mEdax-armv8.5-a`. `make help` lists the targets and `ARCH` values.

```sh
mkdir -p bin
cd src

# Windows with Clang (x86-64-v4: AVX-512)
make -f Makefile-clang-windows.mk build ARCH=x86-64-v4

# Windows with Clang (x86-64-v3: AVX2, for CPUs without AVX-512)
make -f Makefile-clang-windows.mk build ARCH=x86-64-v3

# Linux
make build ARCH=x86-64-v3 CC=clang OS=linux

# macOS (Apple Silicon)
make build ARCH=armv8.5-a CC=clang OS=osx
```

The `pgo-build` target runs a benchmark with the built executable, so place `eval.dat` in `bin/data/` before you use it.

Run the executable from `bin/`, where it finds `data/eval.dat`:

```sh
cd ../bin
./lEdax-x86-64-v3
```

> **Note:** `ARCH=x86-64-v4` enables the AVX-512 path of the interaction term, which needs a latent dimension that is a multiple of 32. The AVX2 path of `ARCH=x86-64-v3` needs a multiple of 16, and an AVX-512 build uses it for a dimension such as 48. Other builds and dimensions use the scalar fallback.

## Document

```sh
cd src
doxygen
open ../doc/html/index.html
```
