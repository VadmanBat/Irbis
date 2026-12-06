[English](README.md) | [Русский](README.ru.md)

# Irbis

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat&logo=c%2B%2B)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/CMake-3.28+-064F8C?style=flat&logo=cmake)](https://cmake.org/)

A Qt 6 desktop application and UI library for classical control engineering: identify a transfer function from data, inspect its responses, design a regulator, and compare a relay-pulse (RIM) controller with an ideal one.

The mathematics live in a separate private C++23 library, **numina** (symbolic Laplace transforms, polynomials, transfer functions). Irbis is the Qt interface: you can run the `irbis` window, or `add_subdirectory` this repository and embed the same tabs (`AnalysisTab`, `IdTab`, `SynthesisTab`, `RimTab`) as ordinary `QWidget`s.

## Tabs

1. **Identification** (`IdTab`) — h(t) or (t, u, y) to a transfer function: Simoyu for a static plant, or k/p for an astatic one
2. **Analysis** (`AnalysisTab`) — W(p), time and frequency responses, quality metrics
3. **Synthesis** (`SynthesisTab`) — regulator and closed loop
4. **RIM tuning** (`RimTab`) — W(p), `PidSettings`, setpoint; y(t) of a real RIM and of the ideal W_reg; continue a run

UI mockups: [docs/sketches/index.html](docs/sketches/index.html). Architecture, file map and conventions: [docs/architecture.md](docs/architecture.md). UX notes: [docs/ux-ui-recommendations.md](docs/ux-ui-recommendations.md).

## Build

Requirements: CMake 3.28+, C++23, Qt 6 (Widgets, Charts, Svg), and a local copy of numina.

The default toolchain is **MSYS2 UCRT64** (`C:/msys64/ucrt64`). In CLion use that kit (`g++.exe` from UCRT64, `CMAKE_PREFIX_PATH=C:/msys64/ucrt64`). Point `NUMINA_ROOT` at the numina sources (the default is `C:/cpp/projects/static-libs/numina`), unless the parent project already provides `numina::numina`.

```bash
cmake -S . -B cmake-build-release -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH=C:/msys64/ucrt64 \
  -DQt6_DIR=C:/msys64/ucrt64/lib/cmake/Qt6 \
  -DNUMINA_ROOT=path/to/numina
cmake --build cmake-build-release
```

The application target is `irbis` (`irbis.exe`). CMake wraps `moc`/`uic` so UCRT64 DLLs are found (`cmake/msys-qt-env.cmake`). Fonts and QSS are embedded (`:/irbis/...`); a `data/` directory next to the executable, if present, overrides the resource.

### Use as a library

```cmake
add_subdirectory(path/to/Irbis)
target_link_libraries(app2 PRIVATE irbis::irbis)
```

```cpp
#include "irbis/irbis.h"
#include <QApplication>

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    irbis::applyStyleSheet();
    auto* tab = new AnalysisTab;
    tab->show();
    return QApplication::exec();
}
```

The parent application owns the Qt setup (`find_package`, PATH for `moc` on MSYS2).

## License

[Apache License 2.0](LICENSE).
