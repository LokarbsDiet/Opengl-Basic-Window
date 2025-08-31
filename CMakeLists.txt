cmake_minimum_required(VERSION 3.5.0)
project(Opengl_Project VERSION 0.1.0)
cmake_policy(SET CMP0072 NEW) 

find_package(OpenGL REQUIRED) # Check if OpenGL library is legacy

add_executable(Opengl_Project 
    src/main.cpp 
    src/glad.h 
    src/glad.c
) 

target_link_libraries(Opengl_Project 
    glfw
    OpenGL::GL    
)

##