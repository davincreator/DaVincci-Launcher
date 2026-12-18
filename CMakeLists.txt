
cmake_minimum_required(VERSION 3.20)

project(DaVincciLauncher LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(glfw3 CONFIG REQUIRED)
find_package(OpenGL REQUIRED)

add_executable(DaVincciLauncher
    src/main.cpp

    libraries/imgui/imgui.cpp
    libraries/imgui/imgui_draw.cpp
    libraries/imgui/imgui_tables.cpp
    libraries/imgui/imgui_widgets.cpp

    libraries/imgui/backends/imgui_impl_glfw.cpp
    libraries/imgui/backends/imgui_impl_opengl3.cpp
)

target_include_directories(DaVincciLauncher PRIVATE
    libraries/imgui
    libraries/imgui/backends
)

target_link_libraries(DaVincciLauncher PRIVATE
    glfw
    OpenGL::GL
    comdlg32
    shell32
)
