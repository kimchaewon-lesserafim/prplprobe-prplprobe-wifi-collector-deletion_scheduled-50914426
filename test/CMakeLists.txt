include(FetchContent)
FetchContent_Declare(
  googletest
  QUIET
  URL https://github.com/google/googletest/archive/release-1.12.1.tar.gz
)
# For Windows: Prevent overriding the parent project's compiler/linker settings
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
set(BUILD_GMOCK OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

enable_testing()
include (CTest)

# mock
add_subdirectory(mock)

add_executable(
  run_test
  test_wifi.cc
)
target_include_directories(run_test PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../include)
target_link_libraries(run_test
  PRIVATE
    wifi_obj
    mock_obj
    amxd
    amxo
    amxp
    GTest::gtest_main
)

include(GoogleTest)
gtest_discover_tests(run_test)

add_test(NAME run_test
  COMMAND run_test)

set(COVERAGE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../output/result/coverage/)
make_directory(${COVERAGE_DIR})

set(CTEST_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../output/result/test/)
make_directory(${CTEST_DIR})

find_program(GCOVR NAMES gcovr REQUIRED)
find_program(VALGRIND NAMES valgrind REQUIRED)
# Add suppression file to suppress memleak of PackFrom (protobuf bug)
set(MEM_TEST_CLI_OPTIONS '--leak-check=full --num-callers=100 --suppressions=${CMAKE_CURRENT_SOURCE_DIR}/PackFrom.supp --error-exitcode=1')

add_custom_target(test ALL
  COMMAND ${CMAKE_CTEST_COMMAND} -O ${COVERAGE_DIR} --overwrite MemoryCheckCommand=${VALGRIND} --overwrite MemoryCheckCommandOptions=${MEM_TEST_CLI_OPTIONS} -T MemCheck
  COMMAND ${GCOVR} -k -p -r .. -f ${SRCDIR} -s --html --html-details -o ${COVERAGE_DIR}/index.html
  COMMAND ${GCOVR} -k -p -r .. -f ${SRCDIR} -s | tee ${COVERAGE_DIR}/gcovr_summary.txt
  COMMAND cp -r ${CMAKE_CURRENT_BINARY_DIR}/Testing/* ${CTEST_DIR}
  DEPENDS run_test)