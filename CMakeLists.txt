cmake_minimum_required(VERSION 3.12)
project(vgmlib-js)

if(NOT EMSCRIPTEN)
  message(FATAL_ERROR "This project requires the Emscripten toolchain")
else()
  add_compile_options("-s" "USE_ZLIB=1")
  add_link_options("-s" "USE_ZLIB=1")
  set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_MODULE_PATH})
endif()

message(STATUS "Applying libvgm patch...")
execute_process(
    COMMAND /bin/bash ${CMAKE_CURRENT_SOURCE_DIR}/apply_patches.sh
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
    RESULT_VARIABLE PATCH_RESULT
)
if(NOT PATCH_RESULT EQUAL 0)
    message(FATAL_ERROR "Failed to apply libvgm patch")
endif()

# Libvgm-only build (default ON)
option(BUILD_LIBVGM_ONLY "Build only libvgm components (VGM/VGZ support only)" ON)
if(NOT BUILD_LIBVGM_ONLY)
    message(FATAL_ERROR "This library build supports only libvgm-only mode")
endif()

add_definitions(-DVGMPLAY_LIBVGM_ONLY)
set(BUILD_LIBAUDIO OFF CACHE BOOL "build audio output library" FORCE)
set(BUILD_TESTS OFF CACHE BOOL "build test programs" FORCE)
set(BUILD_PLAYER OFF CACHE BOOL "build player application" FORCE)
set(BUILD_VGM2WAV OFF CACHE BOOL "build sample vgm2wav application" FORCE)
set(USE_SANITIZERS OFF CACHE BOOL "use sanitizers" FORCE)
add_subdirectory(modules/libvgm)

add_executable(vgmplay-js src/vgmplay_minimal_glue.cpp)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -msimd128 -msse -msse2")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -msimd128 -msse -msse2")

target_link_libraries(vgmplay-js vgm-player vgm-emu vgm-utils)

target_link_options(vgmplay-js PRIVATE "SHELL:-Wl,--allow-multiple-definition")

target_include_directories(vgmplay-js PRIVATE 
    modules/libvgm/player
    modules/libvgm/utils
    modules/libvgm/emu
)

set(VGMPLAY_EXPORTS 
    "'_OpenVGMFile'"
    "'_CloseVGMFile'"
    "'_PlayVGM'"
    "'_StopVGM'"
    "'_SetSampleRate'"
    "'_Seek'"
    "'_SetLoopCount'"
    "'_VGMEnded'"
    "'_GetTrackLength'"
    "'_GetTrackLengthDirect'"
    "'_GetVGMTagDirect'"
    "'_GetLoopPoint'"
    "'_FillBuffer2'"
    "'_ShowTitle'"
    "'_GetChipInfoString'"
    "'_GetDeviceCount'"
    "'_GetDeviceName'"
    "'_GetDeviceVolume'"
    "'_SetDeviceVolume'"
    "'_main'"
    "'_malloc'"
    "'_free'"
)
string(REPLACE ";" "," EXPORT_STR "${VGMPLAY_EXPORTS}")

set(LINK_FLAGS "\
    -s USE_ZLIB=1 \
    -s FORCE_FILESYSTEM=1 \
    -s INITIAL_MEMORY=268435456 \
    -s MAXIMUM_MEMORY=2147483648 \
    -s RESERVED_FUNCTION_POINTERS=100 \
    -O2 \
    -s EXPORTED_RUNTIME_METHODS=\"['cwrap','ccall','FS','HEAPU8','HEAP16']\" \
    -s WASM=1 \
    -s ALLOW_MEMORY_GROWTH=1 \
    -s EXPORTED_FUNCTIONS=\"[${EXPORT_STR}]\" \
    --preload-file ${CMAKE_CURRENT_SOURCE_DIR}/files@/ \
")
set_target_properties(vgmplay-js PROPERTIES LINK_FLAGS ${LINK_FLAGS})

if(BUILD_LIBVGM_ONLY)
    add_custom_command(TARGET vgmplay-js POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
                $<TARGET_FILE:vgmplay-js>
                ${CMAKE_CURRENT_SOURCE_DIR}/vgmplay-js.js
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
                ${CMAKE_CURRENT_BINARY_DIR}/vgmplay-js.wasm
                ${CMAKE_CURRENT_SOURCE_DIR}/vgmplay-js.wasm
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
                ${CMAKE_CURRENT_BINARY_DIR}/vgmplay-js.data
                ${CMAKE_CURRENT_SOURCE_DIR}/vgmplay-js.data
        COMMENT "Copying build artifacts to project root"
    )
endif()
