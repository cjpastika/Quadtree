include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG        v1.14.0
)
# For Windows: Prevent overriding the parent project's compiler/linker settings
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

add_executable(tests tests.cpp)
target_link_libraries(tests PRIVATE quadtree gtest_main)
setWarnings(tests)
setStandard(tests)

add_executable(obstacle_map_tests obstacle_map_tests.cpp)
target_link_libraries(obstacle_map_tests PRIVATE quadtree gtest_main)
setWarnings(obstacle_map_tests)
setStandard(obstacle_map_tests)

include(GoogleTest)
gtest_discover_tests(tests)
gtest_discover_tests(obstacle_map_tests)