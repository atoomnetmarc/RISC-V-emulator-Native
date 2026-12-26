# PlatformIO

This builds the emulator as a native executable with the [PlatformIO Native platform](https://docs.platformio.org/en/latest/platforms/native.html).

## Build

```
pio run -e RV32I
```

The binary is `binaries/gcc/<env>` and the listing is `.pio/build/<env>/program.lss`.

## ISA extension combination matrix

[generate-isa-extension-combination.py](generate-isa-extension-combination.py) generates [platformio_isa-extension-combination_env.ini](platformio_isa-extension-combination_env.ini). By default the file contains each extension on its own, plus a strength-4 covering array: a small set of builds in which every combination of four extensions occurs. To generate it again:

```
python3 generate-isa-extension-combination.py --ini platformio_isa-extension-combination_env.ini
```

PlatformIO uses the default compiler of the system (`cc`). For other compilers, use [CMake](cmake/README-cmake.md).

After every source change, run the full compiler matrix: `python3 cmake/run-matrix.py --all`
