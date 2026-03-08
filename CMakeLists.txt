cmake_minimum_required(VERSION 3.10)

project(hello LANGUAGES CXX)

add_executable(app)

target_sources(app PRIVATE
    main.cpp
)