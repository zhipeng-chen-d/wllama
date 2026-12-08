cmake_minimum_required(VERSION 3.14)
project("wllama")

set(CMAKE_THREAD_LIBS_INIT "-lpthread")
set(CMAKE_HAVE_THREADS_LIBRARY 1)
set(CMAKE_USE_WIN32_THREADS_INIT 0)
set(CMAKE_USE_PTHREADS_INIT 1)
set(THREADS_PREFER_PTHREAD_FLAG ON)

set(WLLAMA_COMPILE_OPTIONS
    -O3 -msimd128 -DNDEBUG
    # -flto=full # note: this breaks things, better to disable
    -frtti
    -pthread
    -gsource-map
)
set(WLLAMA_LINK_OPTIONS
    # -flto=full # note: this breaks things, better to disable
    --no-entry
    -sEXPORT_ES6=0
    -sMODULARIZE=0
    -sINITIAL_MEMORY=128MB
    -sMAXIMUM_MEMORY=4096MB
    # The default stack here is 64 KiB, which llama.cpp outgrew: building the
    # graph for a hybrid model (Gated Delta Net) blows past it, and a wasm stack
    # overflow surfaces as "memory access out of bounds" with no useful stack.
    # Upstream settled on 5 MB for the same reason.
    -sSTACK_SIZE=5MB
    -sALLOW_MEMORY_GROWTH=1
    -sFORCE_FILESYSTEM=1
    -sEXPORTED_FUNCTIONS=_main,_wllama_malloc,_wllama_start,_wllama_action,_wllama_exit,_wllama_debug
    -sEXPORTED_RUNTIME_METHODS=ccall,cwrap,HEAPU8,MEMFS,FS,mmapAlloc,ENV,wasmMemory
    -sNO_EXIT_RUNTIME=1
    -sIMPORTED_MEMORY=1
    -sPTHREAD_POOL_SIZE=Module[\"pthreadPoolSize\"]
    -sUSE_PTHREADS=1
    -pthread
    -gsource-map
    --emit-symbol-map
    -Wl,--wrap,fopen
    -Wl,--wrap,fclose
    -Wl,--wrap,fread
    -Wl,--wrap,fseek
    -Wl,--wrap,ftell
    -Wl,--wrap,abort
)

if (WLLAMA_COMPAT)
    # no wasm exception (not compatible with asyncify - asyncify is needed for firefox and safari)
    # no mem64 (not compatible with safari)
    list(APPEND WLLAMA_COMPILE_OPTIONS
        -fexceptions
        -pthread
    )
    list(APPEND WLLAMA_LINK_OPTIONS
        -fexceptions
        -sASYNCIFY=1
        -sASYNCIFY_ADD=['wllama_start','wllama_action']
    )
else()
    list(APPEND WLLAMA_COMPILE_OPTIONS
        -sMEMORY64=1
        -fwasm-exceptions
    )
    list(APPEND WLLAMA_LINK_OPTIONS
        -sMEMORY64=1
        -fwasm-exceptions
        -sJSPI
        -sJSPI_EXPORTS=['wllama_start','wllama_action']
    )
endif()

add_compile_options(${WLLAMA_COMPILE_OPTIONS})
add_link_options(${WLLAMA_LINK_OPTIONS})

add_subdirectory(llama.cpp)

# omni's tools/mtmd/CMakeLists.txt declares its CLI executables unconditionally and
# links them against llama-common, a target wllama never creates (common is globbed
# below instead). Adding the subdirectory would therefore fail at generate time, so
# mtmd is compiled into the same executable like common/ and tools/server/ are.
file(GLOB MTMD_SRC
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/mtmd/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/mtmd/models/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/mtmd/clip_qnn/*.cpp
)
list(REMOVE_ITEM MTMD_SRC
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/mtmd/mtmd-cli.cpp
)

file(GLOB_RECURSE LLAMA_COMMON_SRC
    CONFIGURE_DEPENDS
    llama.cpp/common/*.cpp
    llama.cpp/common/*.h
    llama.cpp/common/*.hpp
    llama.cpp/common/jinja/*.cpp
    llama.cpp/common/jinja/*.h
)

list(REMOVE_ITEM LLAMA_COMMON_SRC
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/arg.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/console.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/debug.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/fit.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/hf-cache.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/log.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/preset.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/download.cpp
    # Left behind in omni's tree but absent from its own common/CMakeLists.txt:
    # chat-parser.cpp wants common_chat_syntax, which omni's chat.h no longer
    # defines, so it has not compiled in a while.
    ${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common/chat-parser.cpp
)

set(LLAMA_SERVER_SRC llama.cpp/tools/server/server-context.cpp
    llama.cpp/tools/server/server-task.cpp
    llama.cpp/tools/server/server-chat.cpp
    llama.cpp/tools/server/server-common.cpp
    llama.cpp/tools/server/server-tools.cpp
)

set(WLLAMA_SRC ${LLAMA_COMMON_SRC} ${LLAMA_SERVER_SRC} ${MTMD_SRC}
    cpp/wllama.cpp
    cpp/glue.hpp
    llama.cpp/include/llama.h)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/cpp)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/include)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/vendor)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/server)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/mtmd)
# omni keeps its C++ extension surface (llama-ext.h) in src/
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/src)

add_executable(wllama ${WLLAMA_SRC})
target_link_libraries(wllama PRIVATE ggml llama ${CMAKE_THREAD_LIBS_INIT})
if (NOT MSVC)
    # omni's mtmd sources need this (stb_image.h / miniaudio.h)
    target_compile_options(wllama PRIVATE -Wno-cast-qual)
endif()
