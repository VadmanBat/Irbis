[English](README.md) | [Русский](README.ru.md)

# Irbis

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat&logo=c%2B%2B)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/CMake-3.28+-064F8C?style=flat&logo=cmake)](https://cmake.org/)

Настольное приложение и UI-библиотека на Qt 6 для классической теории автоматического управления: идентификация передаточной функции по данным, разбор откликов, синтез регулятора и сравнение релейно-импульсного регулятора (РИМ) с идеальным.

Математика живёт в отдельной закрытой библиотеке на C++23 — **numina** (символьное преобразование Лапласа, многочлены, передаточные функции). Irbis — это интерфейс на Qt: можно запустить окно `irbis` или подключить репозиторий через `add_subdirectory` и вставить те же вкладки (`AnalysisTab`, `IdTab`, `SynthesisTab`, `RimTab`) как обычные `QWidget`.

## Вкладки

1. **Идентификация** (`IdTab`) — h(t) или (t, u, y) в передаточную функцию: Симою для статического объекта или k/p для астатического
2. **Анализ** (`AnalysisTab`) — W(p), временные и частотные отклики, показатели качества
3. **Синтез** (`SynthesisTab`) — регулятор и замкнутый контур
4. **Настройка РИМ** (`RimTab`) — W(p), `PidSettings`, уставка; y(t) реального РИМ и идеального W_reg; продолжение прогона

Эскизы интерфейса: [docs/sketches/index.html](docs/sketches/index.html). Архитектура, карта файлов и соглашения: [docs/architecture.md](docs/architecture.md). Заметки по UX: [docs/ux-ui-recommendations.md](docs/ux-ui-recommendations.md).

## Сборка

Нужны CMake 3.28+, C++23, Qt 6 (Widgets, Charts, Svg) и локальная копия numina.

Сборка по умолчанию рассчитана на **MSYS2 UCRT64** (`C:/msys64/ucrt64`). В CLion укажите этот набор (`g++.exe` из UCRT64, `CMAKE_PREFIX_PATH=C:/msys64/ucrt64`). Путь к исходникам numina задаётся `NUMINA_ROOT` (по умолчанию `C:/cpp/projects/static-libs/numina`), если родительский проект ещё не предоставляет цель `numina::numina`.

```bash
cmake -S . -B cmake-build-release -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH=C:/msys64/ucrt64 \
  -DQt6_DIR=C:/msys64/ucrt64/lib/cmake/Qt6 \
  -DNUMINA_ROOT=path/to/numina
cmake --build cmake-build-release
```

Цель приложения — `irbis` (`irbis.exe`). CMake ставит обёртки для `moc`/`uic`, чтобы находились DLL UCRT64 (`cmake/msys-qt-env.cmake`). Шрифты и QSS вшиты в библиотеку (`:/irbis/...`); каталог `data/` рядом с исполняемым файлом, если он есть, перекрывает ресурс.

### Подключение как библиотеки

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

Родительское приложение само настраивает Qt (`find_package`, PATH для `moc` на MSYS2).

## Лицензия

[Apache License 2.0](LICENSE).
