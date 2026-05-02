cmake_minimum_required(VERSION 3.16)
project(MNKyEngine LANGUAGES CXX)

# 1. Configuración del compilador para tu Victus (C++20)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 2. Listado de archivos fuente (Agrupados por módulos para que sea legible)
set(SOURCES
    # Punto de entrada
    source/runtime/main.cpp

    # Módulo Core (Memoria)
    source/runtime/core/memory.h
    # source/runtime/core/memory.cpp # Descomenta cuando crees el .cpp

    # Aquí irás añadiendo los archivos de las carpetas que creaste:
    # source/runtime/renderer/renderer.cpp
    # source/runtime/physics/physics_engine.cpp
)

# 3. Definir el ejecutable final
add_executable(Mnky_Engine ${SOURCES})

# 4. Inclusión de directorios (VITAL para no usar rutas largas)
# Esto te permite hacer #include "memory.h" en lugar de #include "core/memory.h"
target_include_directories(Mnky_Engine PRIVATE
    source/runtime/core
    source/runtime/renderer
    source/runtime/physics
    source/runtime/platform
    source/runtime/ecs
)

# 5. Configuración para que el IDE muestre la estructura de carpetas real
set_property(GLOBAL PROPERTY USE_FOLDERS ON)
source_group(TREE "${CMAKE_CURRENT_SOURCE_DIR}/source" PREFIX "Source Files" FILES ${SOURCES})