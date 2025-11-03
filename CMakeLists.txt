cmake_minimum_required(VERSION 4.0)
project(Algos_homework)

set(CMAKE_CXX_STANDARD 20)

add_executable(Algos_homework main.cpp
        student.h
        student.cpp
        node.h
        node.cpp
        BST.h
        BST.cpp)
