set(AMX_LDFLAGS
    amxb
    amxc
    amxrt
    )

set(SOURCES
    dummy_be.cc
    mock_bus.cc
    )

source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR} FILES ${SOURCES})

add_library(mock_obj OBJECT ${SOURCES})
target_include_directories(mock_obj PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(mock_obj PUBLIC ${AMX_LDFLAGS})
