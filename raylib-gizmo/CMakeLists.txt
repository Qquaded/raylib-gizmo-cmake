cmake_minimum_required(VERSION 3.15)
project(raylib-gizmo VERSION 1.0.0 LANGUAGES C)

# Options
option(BUILD_EXAMPLES "Build example programs" OFF)
option(RAYLIB_DOWNLOAD "Download raylib if not found" ON)

# Set C standards
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Export compile commands for IDEs
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Try to find raylib first
find_package(raylib 5.0 QUIET)

# Check if we have raylib (either via find_package or via FetchContent target)
if(NOT raylib_FOUND AND NOT TARGET raylib)
    if(RAYLIB_DOWNLOAD)
        include(FetchContent)
        
        message(STATUS "Downloading raylib...")
        FetchContent_Declare(
            raylib
            GIT_REPOSITORY https://github.com/raysan5/raylib.git
            GIT_TAG 5.0
            GIT_SHALLOW TRUE
        )
        
        # Set raylib options for shared library build
        set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
        set(BUILD_GAMES OFF CACHE BOOL "" FORCE)
        set(raylib_build_tests OFF CACHE BOOL "" FORCE)
        
        # IMPORTANT: Use BUILD_SHARED_LIBS to build raylib as DLL
        set(BUILD_SHARED_LIBS ON CACHE BOOL "" FORCE)
        
        # Set CMake policy to allow older CMake versions to configure newer projects
        set(CMAKE_POLICY_VERSION_MINIMUM 3.5 CACHE STRING "" FORCE)
        
        FetchContent_MakeAvailable(raylib)
    endif()
endif()

# Check again if raylib is available
if(NOT raylib_FOUND AND NOT TARGET raylib)
    message(FATAL_ERROR "raylib not found. Set RAYLIB_DOWNLOAD=OFF to build without auto-download.")
endif()

# Build shared library
add_library(raylib-gizmo SHARED
    src/raygizmo.h
    src/raygizmo.c
)

# Include directories
target_include_directories(raylib-gizmo PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)

# Link against raylib
target_link_libraries(raylib-gizmo PUBLIC raylib)

# Set output directory
set_target_properties(raylib-gizmo PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}"
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}"
)

# Platform-specific settings for shared library
if(WIN32)
    target_compile_definitions(raylib-gizmo PRIVATE
        RAYGIZMO_EXPORTS
    )
endif()

# Version information
set_target_properties(raylib-gizmo PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
)

# Copy raylib DLL to output directory on Windows
if(WIN32 AND TARGET raylib)
    # Get the raylib DLL location
    add_custom_command(TARGET raylib-gizmo POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            $<TARGET_FILE:raylib>
            $<TARGET_FILE_DIR:raylib-gizmo>
        COMMENT "Copying raylib.dll to output directory"
    )
endif()

# Create import script for downstream projects
configure_file(cmake/raylib-gizmo-config.cmake.in ${CMAKE_BINARY_DIR}/raylib-gizmo-config.cmake @ONLY)
install(FILES ${CMAKE_BINARY_DIR}/raylib-gizmo-config.cmake DESTINATION cmake)

# Generate pkg-config file
configure_file(raylib-gizmo.pc.in ${CMAKE_BINARY_DIR}/raylib-gizmo.pc @ONLY)
install(FILES ${CMAKE_BINARY_DIR}/raylib-gizmo.pc DESTINATION pkgconfig)

# Installation rules
install(TARGETS raylib-gizmo
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)

install(FILES src/raygizmo.h DESTINATION include)

# Build examples if requested
if(BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()
