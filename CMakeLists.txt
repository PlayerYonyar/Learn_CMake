#The minimum cmake program version required->需求的最低cmake程序版本
cmake_minimum_required(VERSION 3.12)

#Name of this project->本工程的名字
project(Learn_CMake)

#The C++ version supported by this project->本工程支持的C++版本
set(CMAKE_CXX_STANDARD 17)

#Search for all cpps and add them to the SRCS variables->搜索所有的cpp，加入SRCS变量中
aux_source_directory(. SRCS)

#All cpp files in this project compile links and output program names to generate an exe->本工程所有cpp文件编译链接及输出程序名称，生成exe
add_executable(CMake_Test ${SRCS})
