# CMake

This builds the emulator without PlatformIO, with a compiler of your choice. You need CMake 3.25 or newer and a compiler that supports C2x. CMake uses ccache when it is available. All paths and commands below are relative to the root of the repository.

## Build one combination

```
cmake -B build/gcc/RV32I -S cmake -DCMAKE_C_COMPILER=gcc-13 -DRVE_EXTRA_DEFINES=-DRVE_E_M=1
cmake --build build/gcc/RV32I
```

The binary is `binaries/<compiler-tag>/<name>`. The listing is in the build directory. You can set these cache variables:

| Variable | Meaning |
| :-- | :-- |
| `RVE_EMULATOR_DIR` | Location of the emulator library, default `../RISC-V-emulator` |
| `RVE_EXTRA_DEFINES` | Extra `-D` flags, separated by `;` |
| `RVE_COMPILER_TAG` | Name of the compiler directory in `binaries/` |
| `RVE_BINARY_NAME` | Name of the binary |

## Full matrix

[run-matrix.py](run-matrix.py) builds every combination in `isa-combinations.cmake`, a generated file (see below). It builds in parallel, with one build directory per combination, and ends with a summary. The exit code is non-zero when a build fails.

```
cmake/run-matrix.py gcc-13            # whole matrix with one compiler
cmake/run-matrix.py --all             # every compiler in COMPILERS (gcc, clang, tcc, icx)
cmake/run-matrix.py gcc --only RV32IM RV32IB
cmake/run-matrix.py gcc --jobs 8
```

Run this and `pio run` after every source change. The matrix catches compiler-specific warnings that gcc alone misses.

## Regenerate combinations

```
python3 generate-isa-extension-combination.py --cmake cmake/isa-combinations.cmake
```

`run-matrix.py` does this automatically when the file is missing or out of date. CMake skips GCC-only flags (`-fno-reorder-blocks`, `-Wno-packed-bitfield-compat`) for compilers that do not support them.

You can also use Intel oneAPI `icx`. When `icx` is not on the PATH, [run-matrix.py](run-matrix.py) loads `/opt/intel/oneapi/setvars.sh` for you.
