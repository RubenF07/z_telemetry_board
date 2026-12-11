# SPDX-License-Identifier: Apache-2.0
cmake_minimum_required(VERSION 3.20.0)

#generates compile_commands.json for clangd to LSP correctly. 
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set_source_files_properties(src/*.cpp PROPERTIES LANGUAGE CXX)

set(BOARD_ROOT ${CMAKE_CURRENT_SOURCE_DIR})

# Apply the app devicetree overlay (USB CDC ACM console) on every build.
# CACHE+FORCE: Zephyr's configuration_files.cmake re-reads DTC_OVERLAY_FILE from
# the cache, so a plain set() would be ignored in a build dir configured before
# the overlay existed.
set(DTC_OVERLAY_FILE ${CMAKE_CURRENT_SOURCE_DIR}/overlay.dts CACHE STRING
    "App devicetree overlay (USB CDC-ACM console)" FORCE)


find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(z_telemetry_board)

# Add include/ directory to include paths
target_include_directories(app PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

# Gather all C and C++ source files under src/
file(GLOB_RECURSE APP_SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/src/*.c
    ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp
)

# Add sources to app target
target_sources(app PRIVATE ${APP_SOURCES})

