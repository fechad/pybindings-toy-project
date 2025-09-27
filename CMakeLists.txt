cmake_minimum_required(VERSION 3.4...3.18)
project(binding_example)

add_subdirectory(pybind11)
pybind11_add_module(testing main.cpp)

add_library(worker1 STATIC src/calculations.cpp)
set_target_properties(worker1 PROPERTIES POSITION_INDEPENDENT_CODE ON)

# EXAMPLE_VERSION_INFO is defined by setup.py and passed into the C++ code as a
# define (VERSION_INFO) here.
target_compile_definitions(testing
                           PRIVATE VERSION_INFO=${EXAMPLE_VERSION_INFO})


target_link_libraries(testing PRIVATE worker1)