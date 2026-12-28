# libFLAC 1.5.0 для Audacity (Windows)

Неофициальная сборка `FLAC.dll` и `FLAC++.dll` из [исходников Xiph](https://github.com/xiph/flac), работающая со штатным модулем `mod-flac.dll` из Audacity 3.7.x. Проект не связан с Xiph.Org и командой Audacity.

## Зачем нужен патч

В FLAC 1.5.0 в классы `FLAC++` добавлены новые виртуальные методы. Из-за этого сдвигается таблица виртуальных методов, и модуль, собранный под 1.4.x, перестаёт работать (ошибка экспорта «Статус: 1»). Патч `flac-1.5.0-audacity.patch` убирает `virtual` у девяти новых методов.

`FLAC++.dll` из этой сборки не подходит программам, собранным под оригинальную 1.5.0.

## Проверено

| Архитектура | Состояние |
|---|---|
| x64 | экспорт (16 и 24 бита) и импорт работают |
| x86 | экспорт (16 и 24 бита) и импорт работают |
| ARM64 | собрано, в Audacity не проверено |

Поддержка Ogg FLAC отключена.

## Установка

1. Скачать из раздела Releases архив нужной разрядности (по разрядности Audacity).
2. Закрыть Audacity.
3. Сохранить копии `FLAC.dll` и `FLAC++.dll` из папки Audacity.
4. Заменить обе библиотеки.

Требуется Microsoft Visual C++ Redistributable той же архитектуры. После обновления Audacity библиотеки могут замениться на штатные.

## Подготовка среды

### 1. Visual Studio Build Tools

Скачать Build Tools со [страницы загрузки Visual Studio](https://visualstudio.microsoft.com/downloads/) (раздел инструментов для сборки). В установщике выбрать «Разработка классических приложений на C++» и проверить на вкладке «Отдельные компоненты», что отмечены:

- MSVC, средства сборки для x64/x86 (последняя версия);
- MSVC, средства сборки для ARM64/ARM64EC (последняя версия), если нужен ARM64;
- Windows 10 или Windows 11 SDK.

Если после обновления Visual Studio сборка ARM64 падает с ошибкой `LNK1104` (`LIBCMT.lib`), нужно заново проверить компонент ARM64.

### 2. Git и CMake

Вариант А, через [Git SDK](https://github.com/git-for-windows/build-extra/releases) (установка в `C:\git-sdk-64`). Git уже входит в комплект, CMake ставится из терминала Git SDK:

```bash
pacman -S mingw-w64-x86_64-cmake
```

Чтобы команда `cmake` находилась в окнах Visual Studio, в системную переменную `PATH` нужно добавить `C:\git-sdk-64\mingw64\bin`.

Вариант Б: обычные установщики [Git for Windows](https://git-scm.com/download/win) и [CMake](https://cmake.org/download/) (при установке добавить CMake в `PATH`).

По желанию можно установить и 32-битный CMake (для оболочки MINGW32):

```bash
pacman -S mingw-w64-i686-cmake
```

Для сборки x86 он не обязателен: архитектуру определяет компилятор `cl`, поэтому подходит и 64-битный CMake.

### 3. Проверка

Открыть в меню «Пуск» нужное окно из таблицы ниже и выполнить:

```bat
where cl
where git
cmake --version
```

Все три команды должны отработать без ошибок. Для x86 использовать именно Cross Tools, а не x86 Native Tools.

## Сборка из исходников

Окно командной строки (cmd, не bash):

| Архитектура | Окно | `ARCH` | `PROC` |
|---|---|---|---|
| x64 | x64 Native Tools | x64 | AMD64 |
| x86 | экспорт (16 и 24 бита) и импорт работают |
| ARM64 | x64_ARM64 Cross Tools | arm64 | ARM64 |

Получение исходников и патч (файл патча положить рядом с папкой `flac`):

```bat
git clone --branch 1.5.0 https://github.com/xiph/flac.git
cd flac
git apply --ignore-whitespace ..\flac-1.5.0-audacity.patch
```

Сборка (`ARCH` и `PROC` заменить значениями из таблицы):

```bat
cmake -S . -B build-ARCH -G "NMake Makefiles" -DCMAKE_SYSTEM_NAME=Windows -DCMAKE_SYSTEM_PROCESSOR=PROC -DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DWITH_OGG=OFF -DBUILD_PROGRAMS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_TESTING=OFF -DBUILD_DOCS=OFF -DINSTALL_MANPAGES=OFF
cmake --build build-ARCH
```

Готовые библиотеки находятся в `build-ARCH\objs`.

## Лицензия

libFLAC и libFLAC++ распространяются по лицензии BSD от Xiph.Org, текст в файле `COPYING.Xiph`.
