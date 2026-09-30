# coretrace-log

A small, thread-safe C++20 logging library with colored terminal output. The CMake package is `coretrace-logger` and the target is `coretrace::logger`.

- `std::format` messages, level and module filtering, timestamps, source locations
- Custom sinks: one call per line, callbacks may log themselves
- Linux, macOS and Windows; no dependency besides the standard library and threads

```cpp
#include <coretrace/logger.hpp>

int main() {
  coretrace::enable_logging();
  coretrace::log(coretrace::Level::Info, "Hello {}\n", "world");
}
```

```
|12345| ==ct== [INFO] Hello world
```

## Pages

| Page | Contents |
|---|---|
| [Getting Started](Getting-Started) | Requirements, CMake integration, build options |
| [Configuration](Configuration) | Levels, modules, prefix, timestamps, source locations, colors, environment variables |
| [Sinks and Threading](Sinks-and-Threading) | Custom sinks, thread-safe mode, lifetime and reentrancy guarantees |
| [Output Format](Output-Format) | Anatomy of a log line |
| [API Reference](API-Reference) | Every public type and function |
| [Architecture](Architecture) | Source layout, initialization, output path, platform backends |
| [Testing](Testing) | Test suite, sanitizers, coverage |
| [Contributing](Contributing) | Development setup, conventions, CI workflows |
| [Releasing](Releasing) | Versioning and release steps |

Releases and their notes are on the [releases page](https://github.com/CoreTrace/coretrace-log/releases).
