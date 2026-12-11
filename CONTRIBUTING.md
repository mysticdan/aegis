# Contributing to Aegis

Use one branch and PR per backlog item. Start with [AGENTS.md](AGENTS.md)
and the [production backlog](docs/production-backlog.md). In the PR, record
the base and head revisions, the commands and results, and any checks still
pending. Each of the four CI jobs must pass and the PR needs independent
review before merge.

## Build and test

CI runs on GitHub-hosted Ubuntu 24.04 with GCC 14 and Clang 19. Each
compiler runs a Release build and a Debug build with ASan and UBSan.
The workflow logs compiler and package versions for each run. On
Ubuntu 24.04 with the standard updates and universe repositories enabled,
install the same dependencies with:

```bash
sudo apt-get update
sudo apt-get install --no-install-recommends gcc-14 clang-19 libclang-rt-19-dev \
  make cmake pkg-config libcjson-dev libcurl4-openssl-dev libsqlite3-dev python3
```

From the repository root, run the matrix in Bash. Each configuration
gets a fresh build directory.

```bash
set -e
export LC_ALL=C.UTF-8 PYTHONOPTIMIZE=0
for compiler in gcc-14 clang-19; do
  for mode in Release Debug; do
    build_dir=$(mktemp -d "build-${compiler}-${mode}.XXXXXX")
    sanitizers=OFF
    if [[ "$mode" == Debug ]]; then
      sanitizers=ON
    fi

    CC="$compiler" cmake -S . -B "$build_dir" -DCMAKE_BUILD_TYPE="$mode" \
      -DBUILD_TESTING=ON -DAEGIS_BUILD_APP=ON -DAEGIS_ENABLE_HARDENING=ON \
      -DAEGIS_ENABLE_SANITIZERS="$sanitizers"
    cmake --build "$build_dir" --parallel 2
    ASAN_OPTIONS=detect_leaks=1:halt_on_error=1 \
      UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1 \
      ctest --test-dir "$build_dir" --output-on-failure --no-tests=error --timeout 120
  done
done
```

Expect five CTest suites per configuration: three C test executables,
the Python CLI suite, and the Python tool catalog check. Provider
coverage uses mocks and local fixtures and requires no provider credentials.
The Debug sanitizer builds retain the CLI hardening flags, including
PIE. The libc fortify checks require optimization and are exercised in
Release. Leak detection is enabled and sanitizer findings fail the test
through a nonzero exit status.
