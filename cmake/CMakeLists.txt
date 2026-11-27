# Copyright Marc Ketel
# SPDX-License-Identifier: Apache-2.0
#
# Native build of the RISC-V emulator host program.
#
# Usage (see run-matrix.py for the full ISA-combination matrix):
#   cmake -B build/RV32I -S cmake -DCMAKE_C_COMPILER=gcc-13
#   cmake --build build/RV32I
#
# The emulator library is header-only and expected next to this repository;
# override with -DRVE_EMULATOR_DIR=/path/to/RISC-V-emulator.
cmake_minimum_required(VERSION 3.25)
project(RiscvEmulatorNative C)

# Repository root (this file lives in cmake/).
set(RVE_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/..")

set(RVE_EMULATOR_DIR "${RVE_ROOT}/../RISC-V-emulator"
    CACHE PATH "Path to the RISC-V-emulator repository")

set(RVE_DEVICES_DIR "${RVE_ROOT}/../RISC-V-emulator-Devices"
    CACHE PATH "Path to the RISC-V-emulator-Devices repository")

add_executable(program
  "${RVE_ROOT}/src/main.c"
)

target_include_directories(program PRIVATE
  "${RVE_ROOT}/include"
  "${RVE_ROOT}/src"
  "${RVE_EMULATOR_DIR}/include"
  "${RVE_EMULATOR_DIR}"
  "${RVE_DEVICES_DIR}/include"
)

# C2x standard (CMake knows this as c_std_23; fall back to the raw flag).
include(CheckCCompilerFlag)
check_c_compiler_flag(-std=c2x RVE_HAS_C2X)
if(RVE_HAS_C2X)
  target_compile_options(program PRIVATE -std=c2x)
endif()

set(RVE_EXTRA_DEFINES ""
    CACHE STRING "Additional emulator defines, e.g. -DRVE_E_M=1;-DRVE_E_Zba=1")
separate_arguments(RVE_EXTRA_DEFINES)
target_compile_definitions(program PRIVATE
  RVE_FEATURE_HOOK=1
  RVE_FEATURE_DISASM=1
  RVE_E_Zicclsm=1
  ${RVE_EXTRA_DEFINES}
)

# Flags replicated from the PlatformIO [common] build_flags. GCC-only flags
# are filtered out automatically for other compilers (e.g. clang).
include(CheckCCompilerFlag)

target_compile_options(program PRIVATE
  -Og
  -g3
  -Wall
  -Wextra
  -Werror
  -Wpedantic
)

# Stricter warnings, applied when the compiler supports them (both GCC and
# clang do, but older versions may lack individual flags).
set(RVE_STRICT_WARNINGS
  -Wshadow
  -Wcast-qual
  -Wcast-align
  -Wstrict-prototypes
  -Wmissing-prototypes
  -Wdouble-promotion
  -Wformat=2
  -Wundef
  -Wpointer-arith
  -Wwrite-strings
  -Wconversion
  -Wsign-conversion
)
foreach(flag IN LISTS RVE_STRICT_WARNINGS)
  string(MAKE_C_IDENTIFIER "RVE_HAS${flag}" rve_flag_var)
  check_c_compiler_flag(${flag} ${rve_flag_var})
  if(${rve_flag_var})
    target_compile_options(program PRIVATE ${flag})
  endif()
endforeach()

# GCC-only warnings. These are NOT put through check_c_compiler_flag(): gcc
# silently accepts unknown -W flags with a mere warning, which would make that
# check a false positive. Gating on the compiler ID instead.
if(CMAKE_C_COMPILER_ID STREQUAL "GNU")
  set(RVE_GCC_WARNINGS
    -Wlogical-op
    -Wduplicated-cond
    -Wduplicated-branches
    -Wjump-misses-init
    -Wnull-dereference
    -Wrestrict
    -Walloc-zero
    -Wtrampolines
    -Wcast-function-type
  )
  target_compile_options(program PRIVATE ${RVE_GCC_WARNINGS})
endif()

# Clang-only warnings (icx is clang-based, so IntelLLVM gets them too). These
# are NOT put through check_c_compiler_flag(): gcc silently accepts unknown
# -W flags with a mere warning, which would make that check a false positive.
if(CMAKE_C_COMPILER_ID MATCHES "Clang|IntelLLVM")
  set(RVE_CLANG_WARNINGS
    -Wconditional-uninitialized
    -Wfloat-equal
    -Wvla
    -Wshadow-all
    -Wbad-function-cast
    -Wenum-conversion
    -Wassign-enum
    -Wcovered-switch-default
    -Wextra-semi-stmt
    -Wcomma
    -Wcast-function-type
  )
  target_compile_options(program PRIVATE ${RVE_CLANG_WARNINGS})
endif()

# -fno-reorder-blocks: GCC-only.
check_c_compiler_flag(-fno-reorder-blocks RVE_HAS_NO_REORDER_BLOCKS)
if(RVE_HAS_NO_REORDER_BLOCKS)
  target_compile_options(program PRIVATE -fno-reorder-blocks)
endif()

# -mno-ms-bitfields: GCC-only (struct layout; clang accepts it, other
# compilers may not).
check_c_compiler_flag(-mno-ms-bitfields RVE_HAS_NO_MS_BITFIELDS)
if(RVE_HAS_NO_MS_BITFIELDS)
  target_compile_options(program PRIVATE -mno-ms-bitfields)
endif()

# -Wno-packed-bitfield-compat: GCC-only; clang uses -Wno-padded-bitfield.
check_c_compiler_flag(-Wno-packed-bitfield-compat RVE_HAS_NO_PACKED_BITFIELD_COMPAT)
if(RVE_HAS_NO_PACKED_BITFIELD_COMPAT)
  target_compile_options(program PRIVATE -Wno-packed-bitfield-compat)
else()
  check_c_compiler_flag(-Wno-padded-bitfield RVE_HAS_NO_PADDED_BITFIELD)
  if(RVE_HAS_NO_PADDED_BITFIELD)
    target_compile_options(program PRIVATE -Wno-padded-bitfield)
  endif()
endif()

# Listing, same output as the PlatformIO lss.py extra script.
add_custom_command(TARGET program POST_BUILD
  COMMAND objdump -h -S "$<TARGET_FILE:program>" > "$<TARGET_FILE:program>.lss"
  VERBATIM
)

# Copy the binary to binaries/<compiler-tag>/<name> with a temporary name +
# rename, same contract (and atomicity) as the PlatformIO copy_binaries.py
# extra script. run-matrix.py sets the tag via -DRVE_COMPILER_TAG=<compiler>
# and the name via -DRVE_BINARY_NAME=<isa>.
set(RVE_COMPILER_TAG "gcc" CACHE STRING "Compiler tag used in binaries/<tag>/")
set(RVE_BINARY_NAME "program" CACHE STRING "Name used for binaries/<tag>/ output")
set(RVE_BINARIES_DIR "${RVE_ROOT}/binaries/${RVE_COMPILER_TAG}")
add_custom_command(TARGET program POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E make_directory "${RVE_BINARIES_DIR}"
  COMMAND ${CMAKE_COMMAND} -E copy "$<TARGET_FILE:program>"
          "${RVE_BINARIES_DIR}/${RVE_BINARY_NAME}.tmp"
  COMMAND ${CMAKE_COMMAND} -E rename
          "${RVE_BINARIES_DIR}/${RVE_BINARY_NAME}.tmp"
          "${RVE_BINARIES_DIR}/${RVE_BINARY_NAME}"
  VERBATIM
)
