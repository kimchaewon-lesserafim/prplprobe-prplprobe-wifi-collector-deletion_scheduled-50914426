find_package(Protobuf CONFIG)
if (NOT Protobuf_FOUND)
  find_package(Protobuf REQUIRED)
endif()

set(AMX_LDFLAGS
    amxb
    amxc
    amxrt
    )

set(SOURCES
    wifi.cc
    )

source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR} FILES ${SOURCES})

# For test target we need to link wifi-module objects extect main function because it would be run.
# To avoid that undesired behaviour, we create an object lib (wifi_obj) which is linked with both wifi-module and test_wifi-module executables.
# wifi-module will add main.cc in addition to SOURCES files to add main function.
add_library(wifi_obj OBJECT ${SOURCES})
target_include_directories(wifi_obj PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../include)
target_link_libraries(wifi_obj PUBLIC protobuf::libprotobuf sahtrace prplprobe ${AMX_LDFLAGS})
