<!-- SPDX-License-Identifier: MIT -->

# llama.cpp for NORA-dev

The library part of llama.cpp (https://github.com/ggml-org/llama.cpp) at
upstream commit 0da2b846c5ab3a009f8ee022e065c95a3c4f4ac4 (2026-12-14): what
libllama and ggml's CPU backend compile, 322 files, and LICENSE. The set is
the one CMake's dependency records list for the ggml-base, ggml, ggml-cpu
and llama targets of a static aarch64 build. The tools, examples, `common`
library, other backends, tests and Python are left out. Each file carries an
SPDX line (MIT, llama.cpp's licence); nothing else in them is changed.

## Local changes

* `BUILD.gn` builds the static libraries ggml-base, ggml, ggml-cpu and llama
  with GN, the way llama.cpp's CMake build makes them for the CPU backend
  alone and a generic armv8-a CPU (`GGML_NATIVE=OFF`,
  `GGML_CPU_ARM_ARCH=armv8-a`, no OpenMP): the same sources and preprocessor
  definitions, C11/C++17 with GNU extensions, exceptions and RTTI, `-O3`.
  With the same C library, a model it trains is byte-identical to one the
  CMake build trains. `ggml.cpp` and `ggml-cpu.cpp` are source sets of their
  own, as GN cannot put them in one target with `ggml.c` and `ggml-cpu.c`.
* `otg/include/` holds `ggml-version.h` and `llama-version.h` as CMake
  writes them for this commit; GN has no configure step.
* `otg/models/stories260K.gguf` is a test model; see
  `otg/models/README.md`.

It is built in the guest-linux toolchain with a modern compiler,
`//build/toolchain:linux_arm64_modern`, for `//garnet/bin/key_manager/fl_llama`,
the llama.cpp step of the federated-learning test's `llama` model.
