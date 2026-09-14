cmake_minimum_required(VERSION 3.26)

project(limboai LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(LIMBOAI_GDEXTENSION
    "Build LimboAI as a GDExtension"
    ON
)

option(TOOLS_ENABLED
    "Enable LimboAI tools"
    ON
)

set(GODOT_CPP_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../godot-cpp")

find_package(Python3 REQUIRED COMPONENTS Interpreter)

set(LIMBOAI_VERSION_HEADER
    "${CMAKE_CURRENT_SOURCE_DIR}/util/limboai_version.gen.h"
)

add_custom_command(
    OUTPUT "${LIMBOAI_VERSION_HEADER}"

    COMMAND
        "${Python3_EXECUTABLE}"
        -c
        "import limboai_version; limboai_version.generate_module_version_header()"

    WORKING_DIRECTORY
        "${CMAKE_CURRENT_SOURCE_DIR}"

    DEPENDS
        "${CMAKE_CURRENT_SOURCE_DIR}/limboai_version.py"
        "${CMAKE_CURRENT_SOURCE_DIR}/deps.env"

    VERBATIM
)

add_custom_target(limboai_version
    DEPENDS "${LIMBOAI_VERSION_HEADER}"
)

file(GLOB_RECURSE LIMBOAI_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/*.h"
)

set(CMAKE_POSITION_INDEPENDENT_CODE ON)

add_library(limboai STATIC
    ${LIMBOAI_SOURCES}
    "${LIMBOAI_VERSION_HEADER}"
)

add_dependencies(limboai
    limboai_version
)

target_include_directories(limboai
    PUBLIC
        "${CMAKE_CURRENT_SOURCE_DIR}"
)

if(LIMBOAI_GDEXTENSION)
    target_compile_definitions(limboai
        PUBLIC
            LIMBOAI_GDEXTENSION
            TOOLS_ENABLED
    )
endif()

target_link_libraries(limboai
    PUBLIC
        godot-cpp
)