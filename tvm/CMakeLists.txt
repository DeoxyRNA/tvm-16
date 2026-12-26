add_executable(tvm)
target_sources(tvm
PRIVATE
    src/main.cpp
)

target_include_directories(tvm
PUBLIC
    ${CMAKE_SOURCE_DIR}/include
PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)