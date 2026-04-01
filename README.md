# BreakLock — serwer gry

Serwer TCP dla gry BreakLock. Obsługuje wielu klientów jednocześnie
(asynchroniczny model ASIO, jeden wątek, pętla zdarzeń).

## Wywołanie

    breaklock_server <port> [board_size=4]

Przykład:

    ./build/breaklock_server 9000 4
    ./build/breaklock_server 9000 6

## Kompilacja

### Linux (apt + CMake)

    sudo apt install cmake libasio-dev
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build

### vcpkg (Windows / Linux)

    vcpkg install asio
    cmake -B build -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake
    cmake --build build --config Release

### Bez menedżera pakietów

Pobierz nagłówki standalone ASIO (https://think-async.com/Asio/)
i umieść je w third_party/asio/include/, następnie:

    cmake -B build && cmake --build build

## Protokół (skrót)

    S→C  HELLO BREAKLOCK 1 / BOARD n n / LENGTH n / NUMBERS 1 n² / DISTINCT YES / ENDHELLO
    C→S  TRY a b c …   |  QUIT
    S→C  RESULT hits exact  |  SOLVED attempts  |  ERROR code MSG

Kody błędów: 100 BAD_FORMAT, 101 DUPLICATE_DOTS, 102 OUT_OF_RANGE, 103 WRONG_LENGTH.
Błędna wiadomość nie zużywa próby.
