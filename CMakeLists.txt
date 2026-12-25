cmake_minimum_required(VERSION 3.21)
project(PlatformerRaylib LANGUAGES C CXX)

# building an optimised game unless told otherwise
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# the boss sprites are not in the repo as their licence forbids sharing them
set(BOSS_SPRITES "resources/enemies/Bringer-Of-Death/SpriteSheet")
set(BOSS_SHEET "${BOSS_SPRITES}/Bringer-of-Death-SpritSheet.png")
if(NOT EXISTS "${CMAKE_SOURCE_DIR}/${BOSS_SHEET}")
    message(FATAL_ERROR
        "The boss sprites are missing. Download them from "
        "https://clembod.itch.io/bringer-of-death-free and extract them "
        "so that this file exists: ${BOSS_SHEET}")
endif()

# raylib is compiled from source, once per platform
set(RAYLIB_DIR "C:/raylib/raylib" CACHE PATH "Folder with the raylib source")

if(EMSCRIPTEN)
    set(PLATFORM Web CACHE STRING "" FORCE)
endif()

if(EXISTS "${RAYLIB_DIR}/CMakeLists.txt")
    add_subdirectory("${RAYLIB_DIR}" raylib EXCLUDE_FROM_ALL)
else()
    # downloading raylib when it is not on this computer
    include(FetchContent)
    FetchContent_Declare(raylib
        GIT_REPOSITORY https://github.com/raysan5/raylib.git
        GIT_TAG "6.2"
        GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(raylib)
endif()

add_executable(game
    src/main.cpp
    src/animation.cpp
    src/platform.cpp
    src/fighter.cpp
    src/slime.cpp
    src/mushroom.cpp
    src/huntress.cpp
    src/bringerofdeath.cpp)
target_link_libraries(game PRIVATE raylib)

if(EMSCRIPTEN)
    set(WEB_SHELL "${CMAKE_SOURCE_DIR}/web/shell.html")

    # creating index.html, index.js, index.wasm and index.data
    set_target_properties(game PROPERTIES
        OUTPUT_NAME index
        SUFFIX .html
        LINK_DEPENDS "${WEB_SHELL}")
    target_compile_definitions(game PRIVATE PLATFORM_WEB)

    # ASYNCIFY lets the normal while loop in main() run in a browser
    target_link_options(game PRIVATE
        -sASYNCIFY
        -sASYNCIFY_STACK_SIZE=65536
        -sSTACK_SIZE=1048576
        -sALLOW_MEMORY_GROWTH=1
        "SHELL:--shell-file \"${WEB_SHELL}\""
        "SHELL:--preload-file \"${CMAKE_SOURCE_DIR}/resources@/resources\"")

    # the start screen uses the game's own art while the game downloads
    set(START_DIR "$<TARGET_FILE_DIR:game>/start")
    set(RES "${CMAKE_SOURCE_DIR}/resources")
    add_custom_command(TARGET game POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "${START_DIR}"
        COMMAND ${CMAKE_COMMAND} -E copy
            "${RES}/background/background_layer_1.png"
            "${START_DIR}/background.png"
        COMMAND ${CMAKE_COMMAND} -E copy
            "${RES}/logo1a.png" "${START_DIR}/logo.png"
        COMMAND ${CMAKE_COMMAND} -E copy
            "${RES}/char_red_1.png" "${START_DIR}/corey.png"
        COMMAND ${CMAKE_COMMAND} -E copy
            "${RES}/oak_woods_tileset.png" "${START_DIR}/tileset.png"
        COMMAND ${CMAKE_COMMAND} -E copy
            "${RES}/fonts/Chewy-Regular.ttf"
            "${CMAKE_SOURCE_DIR}/web/pixel.ttf" "${START_DIR}")
else()
    # putting the MinGW runtime inside the exe so no dlls are needed
    if(MINGW)
        target_link_options(game PRIVATE -static)
    endif()

    # the game looks for resources/ in the folder it is started from
    add_custom_command(TARGET game POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_directory
            "${CMAKE_SOURCE_DIR}/resources"
            "$<TARGET_FILE_DIR:game>/resources")
endif()
