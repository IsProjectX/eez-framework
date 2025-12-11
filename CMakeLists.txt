# Build as static library for ESP-IDF (as subdirectory, not component)
cmake_minimum_required(VERSION 3.12)

include_directories(
    ./src
    ./src/eez/libs/agg
)

file(GLOB_RECURSE SOURCES
    ./src/eez/*.cpp
    ./src/eez/*.c
)

add_library(eez-framework STATIC ${SOURCES})

target_include_directories(eez-framework PUBLIC 
    ./src 
    ./src/eez/libs/agg
)

target_compile_definitions(eez-framework PUBLIC EEZ_FOR_LVGL)
