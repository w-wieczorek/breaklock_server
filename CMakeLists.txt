cmake_minimum_required(VERSION 3.16)
project(breaklock_server LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(asio CONFIG QUIET)

if(NOT asio_FOUND)
    find_path(ASIO_INCLUDE_DIR asio.hpp
        HINTS /usr/include /usr/local/include ${CMAKE_SOURCE_DIR}/third_party/asio/include)
    if(ASIO_INCLUDE_DIR)
        message(STATUS "ASIO: ${ASIO_INCLUDE_DIR}")
        add_library(asio_iface INTERFACE)
        target_include_directories(asio_iface INTERFACE ${ASIO_INCLUDE_DIR})
        target_compile_definitions(asio_iface INTERFACE ASIO_STANDALONE)
    else()
        message(FATAL_ERROR
            "Nie znaleziono naglowkow standalone ASIO.\n"
            "  apt install libasio-dev    (Debian/Ubuntu)\n"
            "  vcpkg install asio\n"
            "  lub third_party/asio/include/\n")
    endif()
endif()

add_executable(breaklock_server src/server.cpp)

if(asio_FOUND)
    target_link_libraries(breaklock_server PRIVATE asio::asio)
else()
    target_link_libraries(breaklock_server PRIVATE asio_iface)
endif()

if(UNIX)
    find_package(Threads REQUIRED)
    target_link_libraries(breaklock_server PRIVATE Threads::Threads)
endif()
if(WIN32)
    target_link_libraries(breaklock_server PRIVATE ws2_32 wsock32)
endif()

if(MSVC)
    target_compile_options(breaklock_server PRIVATE /W4 /WX-)
else()
    target_compile_options(breaklock_server PRIVATE -Wall -Wextra -O2)
endif()
