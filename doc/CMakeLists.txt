find_package(Doxygen REQUIRED dot)

if (DOXYGEN_FOUND)
    set(DOXYGEN_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../../output/staging/doc/wifi-module/doxy/)
    make_directory(${DOXYGEN_DIR})
    # note the option ALL which allows to build the docs together with the application
    add_custom_target( doc ALL
        COMMAND ${DOXYGEN_EXECUTABLE} ${CMAKE_CURRENT_BINARY_DIR}/Doxyfile
        WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/..
        COMMENT "Generating API documentation with Doxygen"
        COMMAND cp -r ${CMAKE_CURRENT_SOURCE_DIR}/output/ ${DOXYGEN_DIR}
        COMMAND cp -r ${CMAKE_CURRENT_SOURCE_DIR}/extra/ ${DOXYGEN_DIR}
        VERBATIM )
else (DOXYGEN_FOUND)
  message("Doxygen need to be installed to generate the doxygen documentation")
endif (DOXYGEN_FOUND)