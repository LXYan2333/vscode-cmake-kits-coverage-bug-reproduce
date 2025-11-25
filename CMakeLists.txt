cmake_minimum_required(VERSION 3.10.0)

project(coverage-bug-reproduce VERSION 0.1.0 LANGUAGES CXX)

find_package(GTest REQUIRED) # Debian's libgtest-dev package, version 1.16.0-1

# copied from https://google.github.io/googletest/quickstart-cmake.html

enable_testing()

add_executable(
    hello_test
    hello_test.cc
)
target_link_libraries(
    hello_test
    PUBLIC
    GTest::gtest_main
)

include(GoogleTest)
gtest_discover_tests(hello_test)

# based on https://stackoverflow.com/questions/13116488/detailed-guide-on-using-gcov-with-cmake-cdash?noredirect=1&lq=1
# and https://github.com/bilke/cmake-modules/blob/master/CodeCoverage.cmake

set(CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/cmake)
include(CodeCoverage)
append_coverage_compiler_flags_to_target(hello_test)
setup_target_for_coverage_lcov(
    NAME hello_test_coverage
    EXECUTABLE hello_test
    DEPENDENCIES hello_test
)