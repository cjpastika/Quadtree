add_executable(physics physics.cpp)
target_link_libraries(physics PRIVATE quadtree)
setWarnings(physics)
setStandard(physics)
# Profiling
target_compile_options(physics PRIVATE -pg -O1)
target_link_libraries(physics PRIVATE -pg)

add_executable(obstacle_map_example obstacle_map_example.cpp)
target_link_libraries(obstacle_map_example PRIVATE quadtree)
setWarnings(obstacle_map_example)
setStandard(obstacle_map_example)

add_executable(simple_test simple_test.cpp)
target_link_libraries(simple_test PRIVATE quadtree)
setWarnings(simple_test)
setStandard(simple_test)