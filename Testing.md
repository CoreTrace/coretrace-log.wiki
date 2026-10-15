# Testing

## Run the tests

```bash
cmake -S . -B build -G Ninja
cmake --build build
ctest --test-dir build --output-on-failure
```

On Linux and macOS, CTest runs 28 tests. The pseudo-terminal color tests, the fork tests and the `scripts/build.sh` tests are POSIX only.

## Layout

Every test is a small program, so each one runs in a fresh process.

| Test | Checks |
|---|---|
| `tests/check.hpp` | Shared helpers: `CHECK(expr)` prints `file:line` and the expression; `result()` gives the exit code and prints captured output on failure; `capture_sink()`, `logged()`, `set_env()` |
| `test_unit` | The public API through a capture sink: exact line format, the 16 level combinations, enable and disable, module table, error paths, `write_*()`, `pid()`, `thread_id()`, colors when off |
| `test_env.<scenario>` | Startup environment: `CT_LOG_LEVEL` values and case, invalid values, API precedence, getters before the first log, `CT_DEBUG` lists, spaces and limits. CTest sets the variables with the `ENVIRONMENT` property |
| `test_module_filter`, `test_module_limits` | Module filter semantics and table limits |
| `test_sink_reentrancy`, `test_sink_switch`, `test_sink_swap_waits` | A sink that logs, a sink that switches sinks, `set_sink()` waiting for a line in flight |
| `test_format_error_serialized`, `test_concurrent_lines`, `test_concurrency_smoke` | Serialized fallback line; exactly N×M well-formed lines from several threads; concurrent configuration changes, most useful under ThreadSanitizer |
| `test_stderr_sink` | Default stderr output and `set_sink(nullptr)`, checked with CTest `PASS_REGULAR_EXPRESSION` and `FAIL_REGULAR_EXPRESSION` |
| `test_colors_tty`, `test_colors_tty.no_color`, `test_colors_tty.empty_no_color` | ANSI sequences with a pseudo-terminal on stderr, `NO_COLOR=1`, and an empty `NO_COLOR` that keeps the colors (POSIX) |
| `test_fork`, `test_fork_color` | A child of `fork()` can log while threads of the parent initialize the logger, write a line or decide the colors; from a sink, from other fork handlers, and while the program exits; with its own PID. `test_fork_color` redefines `isatty()` to hold the color decision during the fork (POSIX) |
| `example` | Runs `example/main.cpp`; fails if a `should NOT appear` line is printed |
| `readme_snippets.cpp` | Compile-only copy of the README examples; the build fails if one stops compiling |
| `test_build_clean_guard`, `test_build_without_llvm` | `scripts/build.sh` (POSIX) |
| `tests/consumer/` | Project that consumes the library through `find_package()` and `add_subdirectory()`, built by the Package workflow |

## Writing a test

```cpp
#include "check.hpp"

#include <coretrace/logger.hpp>

int main() {
  coretrace::set_sink(ct_test::capture_sink);
  coretrace::enable_logging();
  coretrace::log(coretrace::Level::Info, "hello\n");
  coretrace::reset_sink();

  CHECK(ct_test::logged("[INFO] hello"));
  return ct_test::result();
}
```

Register it in `tests/CMakeLists.txt` with `add_executable()`, `target_link_libraries(... coretrace_logger)` and `add_test()`. For a startup environment scenario, add a branch to `test_env.cpp` and one line:

```cmake
coretrace_logger_add_env_test(my_scenario "CT_DEBUG=alloc,trace")
```

For a bug fix, commit the failing test first and check that it fails for the right reason.

## Sanitizers

```bash
cmake -S . -B build-tsan -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_FLAGS="-fsanitize=thread -fno-omit-frame-pointer" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=thread"
cmake --build build-tsan && ctest --test-dir build-tsan --output-on-failure
```

Use `-fsanitize=address,undefined` for AddressSanitizer and UBSan. CI runs both configurations with `-fno-sanitize-recover=all`.

## Coverage

```bash
cmake -S . -B build-cov -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_FLAGS="--coverage -fprofile-update=atomic" \
  -DCMAKE_EXE_LINKER_FLAGS="--coverage"
cmake --build build-cov && ctest --test-dir build-cov
gcovr --root . --filter src/ --filter include/ --print-summary \
  build-cov/CMakeFiles/coretrace_logger.dir \
  build-cov/CMakeFiles/coretrace_logger_example.dir build-cov/tests
```

On macOS, add `--gcov-executable "xcrun llvm-cov gcov"`. Two points matter:

- `-fprofile-update=atomic` is required: without it, the multithreaded tests corrupt the counters and gcovr rejects negative hit counts.
- The explicit search paths keep gcovr away from the coverage data that CMake's compiler detection leaves under `CMakeFiles/<version>`.

The Coverage workflow fails below **88% of lines**, the value measured with GCC 13 when the floor was introduced (88.7%). Raise the floor in `.github/workflows/coverage.yml` when coverage grows.
