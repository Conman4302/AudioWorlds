cmake_minimum_required(VERSION 3.22.1)
project(AudioWorlds VERSION 0.1.0)

cmake_policy(SET CMP0072 NEW)

find_package(OpenGL REQUIRED)

add_executable(AudioWorlds
    src/main.cpp
    src/glad.c
    src/glad.h
    src/khrplatform.h
    )

target_link_libraries(AudioWorlds
    glfw
    OpenGL::GL
    )
