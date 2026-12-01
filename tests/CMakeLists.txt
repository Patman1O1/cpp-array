# ── Google Test ──────────────────────────────────────────────────────────────
include(GoogleTest)
enable_testing()

# ───────────────────────────────────────────────────────────────────────────── 
# Target: cpp_array_test
# Alias: collections::cpp_array_test
# Type: Executable
# Dependencies: GTest::gtest_main,
#               GTest::gmock_main,
#               collections::cpp_array_headers
# ─────────────────────────────────────────────────────────────────────────────
# Target definition
add_executable(cpp_array_test)

# Target alias
add_executable(collections::cpp_array_test
    ALIAS cpp_array_test
)

# Target sources
target_sources(cpp_array_test
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/cpp_array_test.cpp
)

# Target dependencies
target_link_libraries(cpp_array_test
    PRIVATE
        collections::cpp_array_headers
        GTest::gtest_main
        GTest::gmock_main
)

# Test discovery
gtest_discover_tests(cpp_array_test)
