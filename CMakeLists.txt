cmake_minimum_required(VERSION 3.14)
project(prplprobe-wifi-collector VERSION 0.1)

set(CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")
set(CMAKE_CXX_STANDARD 14)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -ggdb3 -Wall -Wextra -Werror")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -DSAHTRACES_ENABLED")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -DSAHTRACES_LEVEL=500")

if(STAGINGDIR)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -I${STAGINGDIR}/include -L${STAGINGDIR}/lib -I${STAGINGDIR}/usr/include -L${STAGINGDIR}/usr/lib")
endif()

# hardening
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wformat -Werror=format-security -fstack-protector-strong -fPIE")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -Wl,-z,relro -fPIE -pie -lz")

if(COVERAGE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-arcs -ftest-coverage")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -fprofile-arcs -ftest-coverage")
endif()

# src

add_subdirectory(src)

# executable

add_executable(prplprobe-wifi-collector src/main.cc)
target_include_directories(prplprobe-wifi-collector PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
set_target_properties(prplprobe-wifi-collector PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(prplprobe-wifi-collector PRIVATE wifi_obj)

install(TARGETS prplprobe-wifi-collector RUNTIME DESTINATION "usr/lib/prplprobe/collectors")

# test
if(COVERAGE)
    set(SRCDIR ${CMAKE_CURRENT_SOURCE_DIR}/src)
    add_subdirectory(test)
endif()

# doc
if(GEN_DOC)
    add_subdirectory(doc)
endif()
