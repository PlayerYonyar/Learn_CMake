#The minimum required version of the cmake program->需求的最低cmake程序版本
cmake_minimum_required(VERSION 3.12)

#The name of this project->本工程的名字
project(Learn_CMake)

#The C++ version supported by this project->本工程支持的C++版本
set(CMAKE_CXX_STANDARD 17)

#Main program file and output program name of this project->本工程主程序文件及输出程序名称
add_executable(CMake_Test "main.cpp")