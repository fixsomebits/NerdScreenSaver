# SPDX-License-Identifier: GPL-3.0-or-later
# NerdScreenSaver - Copyright (c) 2026 Markus Debus

cmake_minimum_required(VERSION 3.16)
project(NerdScreenSaver VERSION 1.7.2 LANGUAGES CXX RC)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(NerdScreenSaver WIN32
    src/main.cpp
    src/util.cpp
    src/lang.cpp
    src/settings.cpp
    src/terms.cpp
    src/nerd_view.cpp
    src/saver.cpp
    src/config_dialog.cpp
    src/NerdScreenSaver.rc
)

# The term list and the language files are embedded into the resources: rebuild them when they change.
file(GLOB LANG_FILES "${CMAKE_SOURCE_DIR}/lang/*.txt")
set_source_files_properties(src/NerdScreenSaver.rc PROPERTIES
    OBJECT_DEPENDS "${CMAKE_SOURCE_DIR}/data/terms.txt;${LANG_FILES};${CMAKE_SOURCE_DIR}/src/NerdScreenSaver.manifest")
target_include_directories(NerdScreenSaver PRIVATE src)

target_compile_definitions(NerdScreenSaver PRIVATE UNICODE _UNICODE WIN32_LEAN_AND_MEAN NOMINMAX)
target_link_libraries(NerdScreenSaver PRIVATE d2d1 dwrite comctl32 comdlg32 winmm ole32 shell32)

# A screen saver is an .exe with the extension .scr
set_target_properties(NerdScreenSaver PROPERTIES SUFFIX ".scr")

if(MSVC)
    target_compile_options(NerdScreenSaver PRIVATE /W4 /utf-8)
    target_link_options(NerdScreenSaver PRIVATE /MANIFEST:NO)   # manifest comes from the .rc file
    set_property(TARGET NerdScreenSaver PROPERTY MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
else()
    target_compile_options(NerdScreenSaver PRIVATE -Wall -Wextra -Wno-missing-field-initializers)
    target_link_options(NerdScreenSaver PRIVATE -municode -static -static-libgcc -static-libstdc++)
endif()
