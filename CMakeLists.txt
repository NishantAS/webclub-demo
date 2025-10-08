cmake_minimum_required(VERSION 3.6...3.31)

project(OpejnGLExample LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 11)

set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(GLFW_LIBRARY_TYPE "STATIC")
set(GLFW_BUILD_EXAMPLES OFF)
set(GLFW_BUILD_TESTS OFF)
set(GLFW_BUILD_DOCS OFF)
set(GLFW_INSTALL OFF)

add_subdirectory(vendors/glm)
add_subdirectory(vendors/glfw)

file(GLOB SOURCE_FILES src/*.cpp src/*.c)
file(GLOB HEADER_FILES src/*.h src/*.hpp)
file(GLOB VENDOR_SOURCE_FILES vendors/glad/src/glad.c)

add_executable(Application ${SOURCE_FILES} ${HEADER_FILES} ${VENDOR_SOURCE_FILES})

target_include_directories(Application PRIVATE vendors/glm)
target_include_directories(Application PRIVATE vendors/glfw/include)
target_include_directories(Application PRIVATE vendors/glad/include)

target_link_libraries(Application glm::glm)
target_link_libraries(Application glfw)